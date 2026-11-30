---
kind: domain-model
scope: message-models
status: draft
origin: generated
source_paths: [src/octop_gateway/models.py, src/octop_gateway/utils.py, src/octop_gateway/channel.py]
symbols: [ContentType, TextContent, ImageContent, VideoContent, AudioContent, FileContent, ContentPart, MessageEventType, InboundMessage, MessageEvent, ChannelSubject, merge_messages]
upstream: [business/domain-models/index.md, overview/glossary.md]
downstream: [architecture/core-engine.md, contracts/error-codes.md]
---

# 聚合实体：统一消息与事件模型（message-models）

`models.py` 定义全库唯一的平台无关消息模型，`utils.py` 定义其内容检查与合并语义，`channel.py` 定义读写路径。本页给出逐字段字典与 Writer/Reader 归属；判别联合与事件分派行为见 [`../../architecture/core-engine.md`](../../architecture/core-engine.md)。

## 1. 实体关系图

```mermaid
classDiagram
    class InboundMessage {
        +str channel_id
        +str channel_type
        +str tenant_id
        +ChannelSubject channel_subject
        +str channel_session_id
        +list~ContentPart~ content
        +GroupContext group_context
        +list~str~ allowed_tools
        +dict metadata
        +float timestamp
        +text() str
        +has_media() bool
    }
    class MessageEvent {
        +MessageEventType type
        +list~ContentPart~ content
        +dict metadata
        +str error
    }
    class ContentPart {
        <<Union>>
    }
    class ChannelSubject {
        +str subject_id
        +str chat_type
        +dict metadata
    }
    InboundMessage --> ContentPart : content
    InboundMessage --> ChannelSubject : channel_subject
    MessageEvent --> ContentPart : content
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `ContentType` | `StrEnum` | — | `text`/`image`/`video`/`audio`/`file` 共 5 值 | `src/octop_gateway/models.py:21-28` |
| `TextContent.type` / `.text` | `Literal[TEXT]` / `str` | type 默认 `TEXT`；text 必填 | 判别器用 `Field(discriminator="type")`（`:116-119`） | `:31-35` |
| `ImageContent` | 11 字段 | `url=""`、`alt_text=""`、`width/height/size/mime_type=None`、`local_path=None`、`data=None` | 三源优先级 `data`（base64）> `local_path`（MediaBackend key）> `url`；须经 `load_media_bytes` 读取 | `:38-63` |
| `VideoContent` | 10 字段 | `url=""`、`duration`（毫秒）、`thumbnail_url`、`size`、`mime_type`、`local_path`、`data` | 同上三源优先级 | `:66-80` |
| `AudioContent` | 8 字段 | `url=""`、`duration`、`size`、`mime_type`、`local_path`、`data` | 同上三源优先级 | `:83-96` |
| `FileContent` | 8 字段 | `url=""`、`filename=""`、`size`、`mime_type`、`local_path`、`data` | 同上三源优先级 | `:99-112` |
| `MessageEventType` | `StrEnum` | — | 11 值：`message`/`delta`/`thinking`/`thinking_delta`/`flush`/`typing`/`tool_start`/`tool_end`/`error`/`completed` | `:127-139` |
| `GroupContextMessage` | 6 字段 | `message_id=""`、`sender_id` 必填、`sender_name=""`、`text` 必填、`content=[]`、`timestamp=time.time` | 被动群聊缓冲元素 | `:147-155` |
| `GroupContext` | 5 字段 | `conversation_id`/`visibility`/`activation` 必填，`messages=[]`、`capability_degraded=False` | 短生命周期、附加到当前消息 | `:158-165` |
| `InboundMessage.channel_id` | `str` | 必填 | 注册通道标识 | `:177` |
| `InboundMessage.channel_type` | `str` | `""` | 平台 kind | `:178` |
| `InboundMessage.tenant_id` | `str \| None` | `None` | 多租户隔离 | `:179` |
| `InboundMessage.channel_subject` | `ChannelSubject \| None` | `None` | 回复/会话目标 | `:180` |
| `InboundMessage.channel_session_id` | `str \| None` | `None` | 会话键来源，见 `AGENTS.md:310-320` | `:181` |
| `InboundMessage.content` | `list[ContentPart]` | 必填 | 判别联合数组 | `:182` |
| `InboundMessage.group_context` | `GroupContext \| None` | `None` | 由 `GroupContextManager.prepare` 注入 | `:183` |
| `InboundMessage.allowed_tools` | `list[str] \| None` | `None` | `None` 继承、`[]` 拒全部工具（`:184-185`） | `:184-185` |
| `InboundMessage.metadata` | `dict[str, Any]` | `{}` | `sender_id`/`chat_type`/`bot_mentioned`/平台路由 extras | `:186` |
| `InboundMessage.timestamp` | `float` | `time.time` | 合并时取最早值（`src/octop_gateway/utils.py:111`） | `:187` |
| `InboundMessage.text` / `has_media` | property | 派生 | `text` 用 `\n` 连接所有 `TextContent`；`has_media` 判非 `TextContent` | `:189-201` |
| `MessageEvent.type` | `MessageEventType` | `MESSAGE` | 默认 `message` | `:207` |
| `MessageEvent.content` / `metadata` / `error` | `list` / `dict` / `str \| None` | `[]` / `{}` / `None` | `error` 仅 `error_event` 写入 | `:208-210` |
| `ChannelSubject.subject_id` | `str` | 必填 | 出站路由主键 | `:329` |
| `ChannelSubject.chat_type` | `str` | `""` | `"direct"`/`"group"` 等 | `:333` |
| `ChannelSubject.metadata` | `dict` | `{}` | `msg_id`/`webhook_url`/`to_handle` 等平台 extras | `:334` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| `InboundMessage` 实例 | 内存 Pydantic 对象 | 各适配器 `parse_inbound`（如 `src/octop_gateway/channels/mqtt.py:259-286`）、`_prepare_inbound`（`src/octop_gateway/channel.py:898-941`） | `MessageProcessor`（`:995`）、`GroupContextManager.prepare`（`:926`） | 单事件循环内逐条处理，`_session_lock` 串行同会话 |
| `MessageEvent` 实例 | 内存 Pydantic 对象 | 宿主处理器 + 10 个构造类方法（`src/octop_gateway/models.py:212-305`） | `_process_inbound` 主循环（`:996-1065`）、`_deliver_event`（`:1236-1287`） | 异步生成器逐事件消费 |
| `ContentPart.local_path` | MediaBackend key 字符串 | `_persist_media_part`（`src/octop_gateway/channel.py:694-726`） | `load_media_bytes`（`:607-669`）、`FileSystemMediaBackend.read`（`src/octop_gateway/media.py:65-69`） | 后端 `save`/`read` 全量字节 |
| `ChannelSubject` | `_known_subjects` 内存字典 | `_track_subject`（`:804-841`） | `resolve_push_subject`（`:483-502`）、`list_subjects`（`:792-795`） | 每入站刷新 `to_handle`/`metadata`（`:325-326` 契约注释） |
| `InboundReceipt` | `ContextVar` | `reply_*`（`:447-479`）、`_mark_receipt_*`（`:1094-1103`） | `_filter_outbound_text`（`:1116-1137`）、`current_inbound_receipt`（`:86-88`） | `set`/`reset` 包裹每次 dispatch（`src/octop_gateway/manager.py:788`、`:833`） |

## 4. `MessageEvent` 构造类方法契约表

| 类方法 | 产出的 `type` | 写入的字段 | 定义锚点 |
|---|---|---|---|
| `text(text, **kwargs)` | `MESSAGE` | `content=[TextContent(text=text)]` | `src/octop_gateway/models.py:213-219` |
| `delta(text, **kwargs)` | `DELTA` | 同上，累积到 `COMPLETED` | `:222-233` |
| `typing()` | `TYPING` | 无 content | `:236-238` |
| `flush()` | `FLUSH` | 冲刷累积缓冲为一条消息 | `:241-253` |
| `thinking(text)` / `thinking_delta(text)` | `THINKING` / `THINKING_DELTA` | 受 `show_thinking` 约束 | `:256-279` |
| `tool_start(tool_name)` / `tool_end(tool_name)` | `TOOL_START` / `TOOL_END` | `metadata={"tool_name": ..., **kwargs}` | `:282-295` |
| `completed()` | `COMPLETED` | 结束流 | `:298-300` |
| `error_event(message)` | `ERROR` | `error=message` | `:303-305` |

## 5. 字段增删改共变清单（Schema Change Playbook）

- 新增内容类型：同步 `src/octop_gateway/models.py:21-119`（枚举 + 模型 + 判别联合）→ `utils._MEDIA_TYPES`/`extract_media`（`src/octop_gateway/utils.py:45-74`）→ `load_media_bytes`（`src/octop_gateway/channel.py:607-669`）→ 12 个 `_send_media` → 单测 Fixture。
- 新增事件类型：同步 `MessageEventType`（`:127-139`）→ `_process_inbound` 分派（`:996-1065`）→ `_deliver_event`（`:1236-1287`）→ 构造类方法（`:212-305`）。
- 改 `merge_messages`：`src/octop_gateway/utils.py:89-124` 目前以首条 `metadata` 为基、后续只补缺失键（`:113-115`）、`timestamp` 取最早、`allowed_tools` 取交集；改为全量覆盖会破坏群工具保护。
- 改 `ChannelSubject.metadata` 键名：同步 `_track_subject`（`:804-841`）、`resolve_push_subject`（`:483-502`）、`EPHEMERAL_PUSH_META`（`src/octop_gateway/push_routing.py:8-28`）与各适配器 `_enrich_push_metadata`。
- 必跑：`pytest tests/test_models.py tests/test_utils.py tests/test_media.py`。

术语映射见 [`../../overview/glossary.md`](../../overview/glossary.md)，事件分派与投递见 [`../../architecture/core-engine.md`](../../architecture/core-engine.md)。
