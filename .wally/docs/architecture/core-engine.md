---
kind: component
scope: core-engine
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/models.py, src/octop_gateway/utils.py, src/octop_gateway/format_tables.py]
symbols: [BaseChannel, ChannelConfig, InboundReceipt, handle_inbound, _prepare_inbound, _process_inbound, _deliver_event, MessageProcessor, Debouncer, convert_markdown_tables]
upstream: [architecture/index.md, overview/system-architecture.md]
downstream: [architecture/channel-adapters.md, business/wf-inbound-processing.md]
---

# 核心引擎：BaseChannel 共享入站模板与统一消息模型

`BaseChannel`（`src/octop_gateway/channel.py:248`）是全仓唯一的核心引擎，它把 12 个平台适配器的差异收敛为同一套「解析 → 预处理 → 群策略 → 媒体持久化 → 处理器事件流 → 投递 → 收尾」模板；`models.py` 提供平台无关的判别联合与事件枚举，`utils.py` 与 `format_tables.py` 提供内容检查、消息合并、防抖与表格降级。分层红线见 [`architecture/module-dep-matrix.md`](module-dep-matrix.md)，事件业务语义见 [`business/wf-inbound-processing.md`](../business/wf-inbound-processing.md)。

## 1. 引擎核心不变量（Hard Invariants）

1. **共享模板不可替换不变量**：`handle_inbound`（`src/octop_gateway/channel.py:843-862`）固定五步生命周期，适配器只覆写 `_preprocess_inbound`、`_process_inbound`、`parse_inbound`、`_send_*`；注释明确「adapters should not replace the shared handle_inbound template」（`src/octop_gateway/channel.py:878-885`）。流式适配器可覆写 `_process_inbound`，但必须保留 preparation/finalization 生命周期。
2. **单一限流槽不变量**：`_acquire_rate_slot`（`src/octop_gateway/channel.py:435-443`）只在公共 `reply_*` / `push_*` 入口各取一次；`_send_*` 抽象契约禁止回调 `reply_text`/`push_text`（`src/octop_gateway/channel.py:544-567`），否则一条可见消息会重复消耗令牌。
3. **事件流闭合不变量**：`ERROR` 是终止事件，`finally` 必经 `close_event_stream(events)` 且带 5 秒超时（`src/octop_gateway/utils.py:22-42`）；宿主清理逻辑必须放在生产者的 `finally`，持久失败历史须在产出 `ERROR` 之前落盘。
4. **判别联合不变量**：`ContentPart` 由 `Field(discriminator="type")` 判别（`src/octop_gateway/models.py:116-119`），新增内容类型必须同时扩展 5 个 Pydantic 模型与 `ContentType` 枚举，否则反序列化直接报错。

## 2. 核心类型层次与职责表

| 核心符号（类 / 函数） | 源码锚点（`路径:行号`） | 持有的关键状态 | 职责与生命周期 |
|---|---|---|---|
| `BaseChannel`（ABC） | `src/octop_gateway/channel.py:248-308` | `_known_subjects`、`_constraints`、`_group_context`、`_media_backend`、`_processor` | 每通道实例；`start`/`stop` 由子类实现，模板方法全在此类 |
| `ChannelConfig`（dataclass） | `src/octop_gateway/channel.py:97-200` | `channel_id`、`tenant_id`、`show_thinking`、`group_context`、`plugin_group_settings` | 所有平台 Config 基类；`from_dict` 容错未知键、`field_aliases` 兼容旧键 |
| `InboundReceipt`（dataclass） | `src/octop_gateway/channel.py:69-79` | `attempted`、`delivered`、`text_filter`、`input_filter`、`suppress_thinking` | 经 `ContextVar` 贯穿单次 dispatch，见 `current_inbound_receipt`（`:86-88`） |
| `MessageProcessor`（类型别名） | `src/octop_gateway/channel.py:65-66` | — | `Callable[[InboundMessage], AsyncIterator[MessageEvent]]`，由宿主注入 |
| `InboundMessage` / `MessageEvent` | `src/octop_gateway/models.py:168-201` / `:204-305` | `content`、`metadata`、`allowed_tools` | Pydantic v2 模型；`text`/`has_media` 为派生 property |
| `Debouncer` | `src/octop_gateway/utils.py:132-188` | `_buffers`、`_timers` | 按 key 累积、到期 `flush`，回调异常按 key 隔离（`:166-178`） |
| `convert_markdown_tables` | `src/octop_gateway/format_tables.py:80-119` | 代码围栏状态机 `fence` | 无 GFM 表格能力的平台把管道表转为对齐代码块或键值列表 |

## 3. 核心处理管线与关键阈值（Pipeline & Thresholds）

```text
handle_inbound(raw)  src/octop_gateway/channel.py:843
  ├─ [Stage 1 解析与准入] _prepare_inbound (src/octop_gateway/channel.py:898-941)
  │    ├─ parse_inbound(raw) -> InboundMessage
  │    ├─ _preprocess_inbound(msg) 平台特有解密/富化
  │    ├─ [guard] _group_context.accepts(msg) 非群主命令直接丢弃 -> None
  │    ├─ [if force_activation] policy.enabled 且 visibility=="all" 才放行
  │    ├─ _track_subject(msg) 更新 _known_subjects
  │    ├─ [if media_backend and should_persist_media] _persist_media(msg)
  │    ├─ _group_context.prepare(msg) -> 注入 GroupContext 或返回 None
  │    └─ [guard] _accept_filtered_inbound(msg) input_filter 异常即吞掉
  ├─ [Stage 2 处理器事件流] _process_inbound (src/octop_gateway/channel.py:948-1091)
  │    ├─ [if reply_timeout>0] ReplyTimeoutGuard.start() 0.8*timeout 触发占位符
  │    ├─ [if typing_keepalive_interval>0] TypingKeepalive.start()
  │    ├─ async for event in _processor(msg)
  │    │    ├─ DELTA/THINKING_DELTA -> 累积 buffer
  │    │    ├─ FLUSH -> 冲刷 thinking+delta 为两条消息
  │    │    ├─ MESSAGE -> 冲刷缓冲后 _deliver_event 立即投递
  │    │    ├─ COMPLETED -> 冲刷缓冲、processing_succeeded=True、break
  │    │    └─ ERROR -> 冲刷缓冲、投递错误文案、break
  │    └─ [except] 冲刷缓冲并发送 "An error occurred..."（src/octop_gateway/channel.py:1066-1082）
  ├─ [Stage 3 尾包与收尾] _finish_outbound_text_filter（src/octop_gateway/channel.py:857-861）
  └─ [finally] _finalize_inbound：成功才 mark_replied 清空一次性群上下文
```

| 关键常量 / 算法阈值 | 代码值 | 源码位置 | 业务/性能作用（修改影响） |
|---|---|---|---|
| `STREAM_CLOSE_TIMEOUT` | `5.0` 秒 | `src/octop_gateway/utils.py:22` | `aclose()` 超时即取消，防 `ERROR` 后生产者 finalizer 卡死 worker |
| `ReplyTimeoutGuard` 触发点 | `timeout * 0.8` | `src/octop_gateway/constraints.py:229` | 提前 20% 发占位符保连接，见 [`architecture/media-and-transport.md`](media-and-transport.md) |
| `Debouncer` 延迟 | 构造参数 `delay` | `src/octop_gateway/utils.py:140-164` | 同 key 新消息取消旧 timer 重启，实现「最后一条后静默 delay 才合并」 |
| 表格降级列数门槛 | `>=3` 行、首行 `>=2` 列、分隔行全匹配 | `src/octop_gateway/format_tables.py:109-115` | 不满足则原样保留，避免静默丢数据 |
| `merge_messages` 工具交集 | `allowed_tools` 取 `set` 交集 | `src/octop_gateway/utils.py:103-124` | 合并多条消息时工具天花板只收紧不放宽 |

## 4. 出站投递分派与回执记账

`_deliver_event`（`src/octop_gateway/channel.py:1236-1287`）只处理 `MESSAGE`、`ERROR`、`TOOL_START`、`TOOL_END`；`COMPLETED`/`DELTA`/`THINKING_DELTA`/`FLUSH`/`THINKING` 直接返回，因它们已在主循环被缓冲逻辑消费。`MESSAGE` 分支用 `extract_text`/`extract_media`（`src/octop_gateway/utils.py:63-74`）拆出文本与媒体，分别走 `_rate_limited_send` 与 `reply_media`。`reply_text` 在 `_send_text` 前后写 `receipt.attempted` 与 `receipt.delivered`（`src/octop_gateway/channel.py:447-459`），因此「发送后失败」不会把 `delivered` 置真，宿主不得据此盲目重发（`docs/inbound-admission.md:28-34`）。文本出站前统一经 `_filter_outbound_text`（`src/octop_gateway/channel.py:1116-1137`），过滤器抛异常返回 `None` 抑制原文，属 fail-closed。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增 `MessageEventType` 枚举值**：改 `src/octop_gateway/models.py:127-139` → 在 `_process_inbound` 主循环加分支（`src/octop_gateway/channel.py:996-1065`）→ 在 `_deliver_event` 添加或显式忽略（`src/octop_gateway/channel.py:1236-1287`）→ 补 `MessageEvent` 构造类方法（`src/octop_gateway/models.py:212-305`）→ 跑 `pytest tests/test_channel.py tests/test_models.py`。
- **修改 `handle_inbound` 生命周期**：必须同步检查所有覆写 `_process_inbound` 的适配器（`src/octop_gateway/channels/wecom.py:366`、`src/octop_gateway/channels/slack.py:969`、`src/octop_gateway/channels/qq/channel.py:643`、`src/octop_gateway/channels/telegram/channel.py:936`、`src/octop_gateway/channels/xiaoyi/channel.py:423`），以及 `_finalize_inbound` 的群上下文清理时机。
- **调整限流/超时阈值**：改 `src/octop_gateway/constraints.py:28-95` 默认值 → 核对 `BaseChannel._default_constraints`（`src/octop_gateway/channel.py:343-355`）与各通道覆写 → 回归 `tests/test_constraints.py` 与 `tests/channels/test_typing_indicator.py`。
- **改 `ContentPart` 字段**：同步 `load_media_bytes`（`src/octop_gateway/channel.py:607-669`）、`_persist_media_part`（`:694-726`）、`extract_media`（`src/octop_gateway/utils.py:72-74`）与全部适配器 `_send_media`，见 [`architecture/channel-adapters.md`](channel-adapters.md)。
- **必跑回归**：`pytest tests/test_channel.py tests/test_utils.py tests/test_format_tables.py tests/test_models.py`。

引擎边界之外的调度与会话锁见 [`architecture/manager-workers.md`](manager-workers.md)，平台字典契约见 [`integrations/index.md`](../integrations/index.md)。
