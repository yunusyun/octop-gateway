---
kind: api-contract
scope: channel-api
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/media.py, src/octop_gateway/constraints.py, docs/inbound-admission.md]
symbols: [BaseChannel, ChannelConfig, handle_inbound, dispatch_inbound, reply_text, reply_content, reply_media, push_text, push_message, resolve_push_subject, parse_inbound, _send_text, _send_content, _send_media, _preprocess_inbound, _process_inbound, get_debounce_key, should_batch_inbound, merge_inbound]
upstream: [contracts/api-reference.md, architecture/core-engine.md]
downstream: [contracts/error-codes.md, integrations/index.md]
---

# 入向接口契约：`BaseChannel` 模板、抽象方法与覆写钩子（Group 2/3）

本页逐接口展开 `src/octop_gateway/channel.py` 的共享模板、回复/推送入口、6 个抽象方法与 6 个覆写钩子；这是 12 个平台适配器必须遵守的契约。其余分组见 [`../api-reference.md`](../api-reference.md)：管理器方法 [`manager-api.md`](manager-api.md)、模型与注册扩展点 [`models-and-registration.md`](models-and-registration.md)。

## 1. 公共协议约定

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 协议形态 | `BaseChannel(ABC)`，子类实现 6 个抽象方法 | `src/octop_gateway/channel.py:248`、`:401`、`:405`、`:538-567`、`:575` |
| 共享模板 | `handle_inbound` 五步生命周期不可替换，适配器只覆写约定钩子 | `:843-862`、`:878-885` |
| 限流契约 | `_acquire_rate_slot` 只在公共 `reply_*`/`push_*` 各取一次；`_send_*` 禁止回调公共入口 | `:435-443`、`:544-567` |
| 回执 | `InboundReceipt` 经 `ContextVar` 贯穿单次 dispatch | `:69-88`、`docs/inbound-admission.md:28-34` |
| 配置 | `ChannelConfig` 为所有平台 Config 基类 | `:97-200` |
| 媒体 | `set_media_backend` 注入 `MediaBackend`，`load_media_bytes` 三源优先级 | `:391-399`、`:607-669` |
| 媒体底座 | `MediaBackend` ABC（`src/octop_gateway/media.py:19-47`）、`FileSystemMediaBackend`（`src/octop_gateway/media.py:50-75`） | 平台无关二进制存储，`save`/`read`/`exists`/`get_local_path` 四方法 |
| 约束默认值 | `ChannelConstraints`（`src/octop_gateway/constraints.py:28-95`）、`RateLimiter`（`:128-177`） | 限流/超时/打字保活默认值，由 `apply_config_display_flags` 从 Config 覆盖 |

## 2. 共享模板与分发接口

| 方法 | 精确签名（`路径:行号`） | 入参 | 出参 | 关键行为与错误分支 |
|---|---|---|---|---|
| `handle_inbound` | `handle_inbound(raw_payload)`（`src/octop_gateway/channel.py:843-862`） | `object` | `None` | `_prepare_inbound` 返回 `None` 直接结束；`_process_inbound` 成功后冲刷 `text_filter_finish` 尾包并 `_finalize_inbound` |
| `dispatch_inbound` | `dispatch_inbound(raw, *, force_activation=False, receipt=None)`（`:864-876`） | `object`、`bool`、`InboundReceipt \| None` | `InboundReceipt` | `ContextVar.set/reset` 包裹，异常也 reset |
| `reply_text` | `reply_text(subject, text)`（`:447-457`） | `ChannelSubject`、`str` | `None` | 取限流槽 → 置 `attempted` → `_send_text` → 置 `delivered` |
| `reply_content` | `reply_content(subject, parts)`（`:461-469`） | `list[ContentPart]` | `None` | 同上走 `_send_content` |
| `reply_media` | `reply_media(subject, media)`（`:471-479`） | `ContentPart` | `None` | 同上走 `_send_media` |
| `push_message` | `push_message(subject, parts)`（`:508-524`） | `list[ContentPart]` | `None` | `_acquire_rate_slot` → `resolve_push_subject` → `_send_content` |
| `push_text` | `push_text(subject, text)`（`:526-534`） | `str` | `None` | 同上走 `_send_text` |
| `resolve_push_subject` | `resolve_push_subject(subject)`（`:483-502`） | `ChannelSubject` | `ChannelSubject` | 合并 `_known_subjects` → `_enrich_push_metadata` → `strip_ephemeral_push_meta` → 重建 |

## 3. 六个抽象方法（适配器必须实现）

| 方法 | 精确签名（`路径:行号`） | 入参 | 出参 | 契约约束 |
|---|---|---|---|---|
| `start` | `async start()`（`:401-403`） | 无 | `None` | 建立平台连接；`ChannelManager.start()` 逐个调用 |
| `stop` | `async stop()`（`:405-406`） | 无 | `None` | 断开连接并 `_close_http`（`:414-433`） |
| `parse_inbound` | `parse_inbound(raw_payload)`（`:574-590`） | `Any` | `InboundMessage` | 平台原生事件 → 统一模型；主入口 |
| `_send_content` | `async _send_content(subject, parts)`（`:538-542`） | `ChannelSubject`、`list[ContentPart]` | `None` | 不得调用 `reply_content`/`push_message`，改调兄弟 `_send_*` |
| `_send_text` | `async _send_text(subject, text)`（`:544-553`） | `ChannelSubject`、`str` | `None` | 路由目标为 `subject.subject_id` + `metadata`；不得回调 `reply_text`/`push_text` |
| `_send_media` | `async _send_media(subject, media)`（`:555-567`） | `ChannelSubject`、`ContentPart` | `None` | 先 `load_media_bytes` → 上传平台 CDN → 投递引用；无原生媒体可降级 `_send_text` |

## 4. 覆写钩子与可观察接口

| 方法 | 精确签名（`路径:行号`） | 入参 | 出参 | 覆写约定 |
|---|---|---|---|---|
| `_preprocess_inbound` | `async _preprocess_inbound(message)`（`:878-885`） | `InboundMessage` | `None` | 平台特有解密/富化；**输出投递属于 `_process_inbound`**，不得替换 `handle_inbound` |
| `_process_inbound` | `async _process_inbound(message, subject)`（`:948-1091`） | `InboundMessage`、`ChannelSubject` | `bool` | 流式/协议专用适配器可覆写，但须保留 preparation/finalization 生命周期；返回是否处理成功 |
| `_enrich_push_metadata` | `_enrich_push_metadata(subject, meta)`（`:504-506`） | `ChannelSubject`、`dict` | `dict` | 基类空实现；平台覆写用 `alias_subject_fields`（`src/octop_gateway/push_routing.py:31-41`）回填稀疏路由键 |
| `fetch_remote_media` | `async fetch_remote_media(url)`（`:592-605`） | `str` | `tuple[bytes, str]` | 平台鉴权 GET 覆写点 |
| `get_debounce_key` / `should_batch_inbound` / `merge_inbound` | `:1327-1360` | `InboundMessage` / `list` | `str` / `bool` / `InboundMessage` | 会话键、是否批处理、合并语义（`utils.merge_messages` 取 `allowed_tools` 交集） |
| `set_media_backend` / `media_backend` / `health_metrics` / `list_subjects` / `get_subject` / `set_on_new_subject` | `:391-399`、`:322-332`、`:792-802` | 各异 | 各异 | 可观察性与注入点，`health_metrics` 返回入站/出站/重连计数 |
| `on_inbound_claimed` | `:380-389` | `InboundMessage` | `None` | 宿主认领后由 `_admit` 调用（`src/octop_gateway/manager.py:765-769`），持久适配器可释放 intake slot |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 改抽象方法签名：同步 `tests/test_manager.py:19-60` 的 `MockChannel`、`tests/test_channel_registration.py:14-27` 的 `_StubChannel` 与 12 个适配器实现，并跑 `make typecheck`（`pyproject.toml:116-121` 对 `src` 启用 mypy strict）。
- 改 `handle_inbound` 生命周期：核对 7 个 `_process_inbound` 覆写（`src/octop_gateway/channels/wecom.py:366`、`src/octop_gateway/channels/slack.py:969`、`qq/channel.py:643`、`telegram/channel.py:936`、`xiaoyi/channel.py:423`、`src/octop_gateway/channels/whatsapp.py:1613` 等）与 `_finalize_inbound`（`:943-946`）。
- 改限流契约：`:435-443`、`:447-479`、`:508-534`、`:544-567` 四处成对修改，避免一条可见消息重复取令牌。
- 改 `resolve_push_subject`：与 `src/octop_gateway/push_routing.py:8-54` 及各平台 `_enrich_push_metadata` 联动，见 [`../../business/wf-proactive-push.md`](../../business/wf-proactive-push.md)。
- 新增 `MessageEventType`：同步 `_process_inbound` 分派（`:996-1065`）与 `_deliver_event`（`:1236-1287`），见 [`../../architecture/core-engine.md`](../../architecture/core-engine.md)。
- 必跑：`pytest tests/test_channel.py tests/test_manager.py tests/test_channel_config.py`。

分组总表见 [`../api-reference.md`](../api-reference.md)，模型构造与注册扩展点见 [`models-and-registration.md`](models-and-registration.md)。
