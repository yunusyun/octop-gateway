---
kind: workflow
scope: WF-01
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/models.py, src/octop_gateway/utils.py]
symbols: [handle_inbound, _prepare_inbound, _process_inbound, _deliver_event, _rate_limited_send, _worker_loop, close_event_stream, InboundReceipt]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/wf-group-admission.md, contracts/error-codes.md]
---

# WF-01 · 平台原生入站消息 → 统一回复闭环

`WF-01` 是贯穿全仓的主链路：平台 SDK 回调把原生事件投入每通道队列，worker 按会话加锁、准入、批处理，再经 `BaseChannel.handle_inbound` 共享模板产出 `MessageEvent` 流并投递到平台。群策略分支见 [`business/wf-group-admission.md`](wf-group-admission.md)，错误字面量见 [`contracts/error-codes.md`](../contracts/error-codes.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: 平台 SDK 回调线程 -> manager.enqueue(channel_id, native)  src/octop_gateway/manager.py:275-295
  ├─ [bridge: loop.call_soon_threadsafe] _put_to_queue  src/octop_gateway/manager.py:297-322
  │    └─ [if interrupt_message_predicate] _run_interrupt -> handle_inbound  src/octop_gateway/manager.py:324-337
  └─ [else] asyncio.Queue(maxsize=1000)
       └─ _worker_loop  src/octop_gateway/manager.py:772-833
            ├─ [guard] group_context_manager.accepts(message) 否 -> continue  :792-793
            ├─ [guard] _admit(...) 宿主认领 -> continue  :795-796
            ├─ [batch] _drain_same_session + merge_inbound  :800-807
            ├─ [pre-lock] _on_pre_lock(channel_id, merged)  :811-816
            └─ [lock] _session_lock -> channel.handle_inbound(merged)  :822-825
                 └─ handle_inbound  src/octop_gateway/channel.py:843-862
                      ├─ [Step 1 准备] _prepare_inbound  src/octop_gateway/channel.py:898-941
                      │    ├─ parse_inbound(raw) -> InboundMessage
                      │    ├─ _preprocess_inbound(msg) 平台富化
                      │    ├─ [guard] group_context.accepts -> None
                      │    ├─ [if force_activation] policy.visibility=="all" 否则 None  :911-914
                      │    ├─ _track_subject(msg) 更新 _known_subjects  :919
                      │    ├─ [if media_backend and should_persist_media] _persist_media  :923-924
                      │    ├─ group_context.prepare(msg) -> 注入 GroupContext  :926-929
                      │    └─ [guard] _accept_filtered_inbound(msg)  :930-931
                      ├─ [Step 2 处理] _process_inbound  src/octop_gateway/channel.py:948-1091
                      │    ├─ [if reply_timeout>0] ReplyTimeoutGuard.start  :978-982
                      │    ├─ [if typing_keepalive_interval>0] TypingKeepalive.start  :985-990
                      │    ├─ async for event in _processor(msg)
                      │    │    ├─ DELTA/THINKING_DELTA -> buffer 累积
                      │    │    ├─ FLUSH -> 冲刷 thinking + delta
                      │    │    ├─ MESSAGE -> 冲刷缓冲 + _deliver_event  :1040-1056
                      │    │    ├─ COMPLETED -> 冲刷 + succeeded=True + break  :1023-1039
                      │    │    └─ ERROR -> 冲刷 + 投递错误 + break  :1057-1062
                      │    └─ [except] 发送 "An error occurred while processing your message."  :1066-1082
                      ├─ [Step 3 尾包] _finish_outbound_text_filter(clean=True) -> reply_text  :857-861
                      └─ [Step 4 收尾] _finalize_inbound：成功才 mark_replied  :862、:943-946
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 队列背压 | `_put_to_queue`（`src/octop_gateway/manager.py:319-322`） | `queue.put_nowait` 抛 `asyncio.QueueFull` | 记 `logger.error` 并**丢弃**该 payload，不重试 | 消息丢失，无落盘 |
| 群命令准入 | `_worker_loop`（`:792-793`） | `group_context_manager.accepts(message)` 为假 | `continue` 跳过该消息 | 无写入 |
| 宿主准入 | `_admit`（`:752-764`） | handler 返回非 `bool` 抛 `TypeError`；handler 异常时 `claimed = handles(msg) and not bot_mentioned and not text.startswith("/")` | 普通群消息 fail-closed 认领丢弃；原生命令/私聊/提及保留路由 | 认领成功调 `on_inbound_claimed` |
| 批处理 | `_worker_loop`（`:800-807`） | `not is_control and channel.should_batch_inbound(message)` | 同会话多条 `merge_inbound` 合并；控制消息不合并 | `allowed_tools` 取交集（`src/octop_gateway/utils.py:103-124`） |
| 强制激活 | `_prepare_inbound`（`src/octop_gateway/channel.py:911-914`） | `force_activation and (not policy.enabled or policy.visibility != "all")` | 返回 `None`，不进入处理器 | 无写入 |
| 媒体持久化 | `_prepare_inbound`（`:923-924`） | `self._media_backend and should_persist_media(message)` | 命中才 `_persist_media`；mention_only/history_none 群跳过下载 | `ContentPart.local_path` 写入存储键 |
| 事件分派 | `_process_inbound`（`:996-1065`） | `event.type` 11 种枚举分支 | `COMPLETED` 才置 `processing_succeeded=True`；`ERROR`/异常提前 break | `delta_buffer`/`thinking_buffer` 冲刷 |
| 文本过滤 | `_filter_outbound_text`（`:1116-1137`） | `text_filter` 抛异常或返回非 `str` | 返回 `None` 抑制原文（fail-closed） | 不消耗限流槽（`_rate_limited_send` `:1166-1169`） |
| 流闭合 | `close_event_stream`（`src/octop_gateway/utils.py:25-42`） | `asyncio.timeout(STREAM_CLOSE_TIMEOUT=5.0)` | 超时记 warning 取消 `aclose()` | 生产者 finalizer 得以执行 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> queued : enqueue 投递
    queued --> dropped : 队列满或准入拒绝
    queued --> batched : 同会话合并
    batched --> locked : 取得会话锁
    locked --> processing : handle_inbound
    processing --> streaming : DELTA 累积
    streaming --> processing : COMPLETED 冲刷
    processing --> replied : MESSAGE 投递
    processing --> failed : ERROR 或处理器异常
    replied --> finalized : mark_replied 清空群上下文
    failed --> finalized : 不清空群上下文
    finalized --> [*]
```

- **不可违反的业务不变量**：`_finalize_inbound` 仅在 `processing_succeeded=True` 时调用 `mark_replied`（`src/octop_gateway/channel.py:943-946`）；失败回合的一次性群上下文保留，避免下回合丢失被动历史。`ERROR` 是终止事件，消费者立即停止读流并显式 `aclose()`（`src/octop_gateway/utils.py:25-32`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 同一会话并发两条消息 | `_session_lock(channel_id, session_key)`（`src/octop_gateway/manager.py:822`、`:835-838`） | `asyncio.Lock` 串行化，键含 `channel_id` 前缀防跨平台碰撞 |
| 通道在 dispatch 中途被移除/替换 | `_admit` 的 `dispatch` 二次校验 `self._channels.get(channel_id) is channel`（`:745-750`） | 返回 `None`，拒绝延迟投递 |
| manager 已停止 | `not self._running`（`:745-750`） | 拒绝 dispatch；`stop()` 取消 worker 并清空队列（`:212-243`） |
| 处理器抛异常 | `_process_inbound` 的 `except Exception`（`src/octop_gateway/channel.py:1066-1082`） | 冲刷缓冲并发送统一错误文案，单条坏消息不终止 worker（`src/octop_gateway/manager.py:829-831`） |
| 事件生产者 finalizer 卡死 | `asyncio.timeout(5.0)`（`src/octop_gateway/utils.py:37-40`） | 取消 `aclose()`，记 warning，不阻塞 worker |
| 出站文本过滤器异常 | `_filter_outbound_text`（`:1130-1136`） | 返回 `None` 抑制原文，避免泄漏未过滤内容 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改事件枚举或分派**：`src/octop_gateway/models.py:127-139` → `_process_inbound` 主循环（`src/octop_gateway/channel.py:996-1065`）→ `_deliver_event`（`:1236-1287`）→ `MessageEvent` 构造方法（`:212-305`）。
- **改共享模板生命周期**：核对 7 个 `_process_inbound` 覆写（`src/octop_gateway/channels/wecom.py:366`、`src/octop_gateway/channels/slack.py:969`、`qq/channel.py:643`、`telegram/channel.py:936`、`xiaoyi/channel.py:423`、`src/octop_gateway/channels/whatsapp.py:1613` 等）与 `_finalize_inbound` 清理时机。
- **改准入/批处理**：`_admit`（`src/octop_gateway/manager.py:737-770`）→ `_drain_same_session`（`:840-884`）→ `get_debounce_key`/`should_batch_inbound`/`merge_inbound`（`src/octop_gateway/channel.py:1327-1360`）→ `docs/inbound-admission.md`。
- **改错误文案**：`src/octop_gateway/channel.py:1079-1082` 与 `MessageEvent.error_event`（`src/octop_gateway/models.py:303-305`），需同步 `tests/channels/test_error_delivery.py`。
- **必跑流程闭环回归**：`pytest tests/test_channel.py tests/test_manager.py tests/channels/test_error_delivery.py tests/test_utils.py`。

全流程总表见 [`index.md`](index.md)，主干链路拓扑见 [`../overview/callchain-panorama.md`](../overview/callchain-panorama.md)。
