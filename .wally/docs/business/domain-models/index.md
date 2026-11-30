---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [src/octop_gateway/models.py, src/octop_gateway/group_context.py, src/octop_gateway/channels/feishu_dedup.py, src/octop_gateway/channels/weixin/types.py]
symbols: [InboundMessage, MessageEvent, ContentPart, ChannelSubject, GroupContext, GroupContextPolicy, WeixinMessage, FeishuDedupStore]
upstream: [business/index.md, overview/glossary.md]
downstream: [business/domain-models/message-models.md, architecture/index.md]
---

# 核心领域与数据模型总览

本库领域模型分三组：**统一消息模型**（Pydantic v2，跨全仓流转）、**群策略状态**（dataclass + 内存 deque 缓冲）、**平台私有传输模型**（iLink camelCase 响应、飞书去重 SQLite）。本页给出聚合关系、精确字段字典入口与 Writer/Reader 归属矩阵；字段级字典见 [`message-models.md`](message-models.md) 与 [`group-policy.md`](group-policy.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    INBOUND_MESSAGE ||--o| CHANNEL_SUBJECT : "channel_subject"
    INBOUND_MESSAGE ||--o| GROUP_CONTEXT : "group_context"
    INBOUND_MESSAGE ||--o{ CONTENT_PART : "content"
    GROUP_CONTEXT ||--o{ GROUP_CONTEXT_MESSAGE : "messages"
    MESSAGE_EVENT ||--o{ CONTENT_PART : "content"
    MESSAGE_PROCESSOR ||--o{ MESSAGE_EVENT : "yields"
    CHANNEL_SUBJECT ||--o{ SUBJECT_REGISTRY : "known_subjects"
    FEISHU_DEDUP_STORE ||--o{ SEEN_ROW : "feishu_seen"
    INBOUND_MESSAGE {
        string channel_id
        string channel_type
        list content
        object metadata
        list allowed_tools
    }
    MESSAGE_EVENT {
        string type
        list content
        string error
    }
    GROUP_CONTEXT {
        string conversation_id
        string visibility
        string activation
        bool capability_degraded
    }
```

## 2. 精确字段字典入口（Exact Schema Dictionary）

| 聚合实体 | 权威定义（`路径:行号`） | 字段数量与关键约束 | 字段专页 |
|---|---|---|---|
| `ContentType` / 5 个内容模型 / `ContentPart` | `src/octop_gateway/models.py:21-119` | 5 个 `StrEnum` 值 + `Field(discriminator="type")` 判别联合；媒体三源优先级 `data` > `local_path` > `url`（`:38-63`） | [`message-models.md`](message-models.md) |
| `MessageEventType` / `GroupContextMessage` / `GroupContext` | `src/octop_gateway/models.py:127-165` | 11 个事件枚举字面量；`GroupContextMessage.timestamp` 默认 `time.time`（`:155`） | [`message-models.md`](message-models.md) |
| `InboundMessage` | `src/octop_gateway/models.py:168-201` | 9 字段；`text`/`has_media` 为派生 property（`:189-201`）；`allowed_tools` 为 `None`/`[]`/列表三态 | [`message-models.md`](message-models.md) |
| `MessageEvent` + 10 个构造类方法 | `src/octop_gateway/models.py:204-305` | `error` 仅 `error_event` 写入（`:303-305`）；`tool_start/end` 写 `metadata["tool_name"]`（`:282-295`） | [`message-models.md`](message-models.md) |
| `ChannelSubject` | `src/octop_gateway/models.py:314-334` | dataclass；`metadata: dict` 携带平台原生路由 extras，`first_seen`/`last_seen` 为 float | [`message-models.md`](message-models.md) |
| `GroupVisibility` / `GroupActivation` / `GroupHistoryMode` | `src/octop_gateway/group_context.py:79-99` | 4/2/2 个枚举值 | [`group-policy.md`](group-policy.md) |
| `GroupContextPolicy` / `GroupContextConfig` | `src/octop_gateway/group_context.py:102-138` | 冻结 dataclass 11 字段；可序列化 Config 含 `groups` 覆盖与 `owner_*` 开关 | [`group-policy.md`](group-policy.md) |
| `GroupContextManager._buffers` | `src/octop_gateway/group_context.py:227-230` | `dict[str, deque[GroupContextMessage]]`，纯内存、重启即清空 | [`group-policy.md`](group-policy.md) |
| `feishu_seen` 表 | `src/octop_gateway/channels/feishu_dedup.py:93-104` | `PRIMARY KEY (channel_id, message_id)` + `seen_at REAL`，TTL 24 小时 | [`../../architecture/media-and-transport.md`](../../architecture/media-and-transport.md) |
| iLink 传输模型 | `src/octop_gateway/channels/weixin/types.py:15-102` | 请求 snake_case / 响应 camelCase，全部 `populate_by_name=True` + alias | [`../../integrations/downstream/weixin-ilink.md`](../../integrations/downstream/weixin-ilink.md) |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体（DB 表 / 磁盘 JSON / 缓存键） | 精确表名或路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| SQLite `feishu_seen` | `OCTOP_FEISHU_DEDUP_DB` 指定路径，缺省仅内存 | `FeishuDedupStore.already_seen`（`src/octop_gateway/channels/feishu_dedup.py:106-127`）`INSERT` | 同方法 `SELECT 1` 判重 | `threading.Lock` + `BEGIN IMMEDIATE` + 参数化 SQL，异常 `rollback` |
| 磁盘媒体文件 | `{MediaBackend.root_path}/{key}` | `FileSystemMediaBackend.save`（`src/octop_gateway/media.py:60-63`）、`BaseChannel._persist_media_part`（`src/octop_gateway/channel.py:694-726`） | `FileSystemMediaBackend.read`（`:65-69`）、`BaseChannel.load_media_bytes`（`:607-669`） | `write_bytes` 全量覆盖；`mkdir(parents=True)` |
| 内存 `_known_subjects` | `BaseChannel._known_subjects`（`src/octop_gateway/channel.py:804-841`） | `_track_subject`（`:804-841`）每条入站刷新 `to_handle`/`metadata` | `resolve_push_subject`（`:490-492`）、`list_subjects`（`:792-795`） | 单通道实例内，无跨进程同步 |
| 内存 `_buffers`（群上下文） | `GroupContextManager._buffers`（`src/octop_gateway/group_context.py:229`） | `_append`（`:433-460`） | `_merge_messages`（`:361-376`）、`prepare`（`:338-346`）、`mark_replied`/`clear`（`:391-405`） | `deque` + 单事件循环内串行，重启清空 |
| 内存 `_channels`/`_queues`/`_workers` | `ChannelManager.__init__`（`src/octop_gateway/manager.py:113-137`） | `start`/`_register_channel`（`:157-210`、`:659-707`） | `_worker_loop`（`:772-833`）、`push_*`（`:343-365`） | `asyncio` 单循环 + 会话锁（`:835-838`） |
| 内存 `InboundReceipt` | `ContextVar[InboundReceipt]`（`src/octop_gateway/channel.py:82`） | `reply_*`（`:447-479`）、`_mark_receipt_*`（`:1094-1103`） | `_filter_outbound_text`（`:1116-1137`）、宿主 `current_inbound_receipt()`（`:86-88`） | `ContextVar` 逐 dispatch 隔离 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增或重命名 `ContentPart` 字段：同步 `src/octop_gateway/models.py:31-113` 的 5 个 Pydantic 模型 → `utils.extract_media/has_media`（`src/octop_gateway/utils.py:45-74`）→ `BaseChannel.load_media_bytes`（`src/octop_gateway/channel.py:607-669`）→ 12 个适配器 `_send_media` → `tests/test_models.py` 与 `tests/test_media.py`。
- 新增 `InboundMessage` 字段：同步 `merge_messages`（`src/octop_gateway/utils.py:89-124`）的合并语义（尤其 `allowed_tools` 交集）→ `GroupContextManager.prepare`（`src/octop_gateway/group_context.py:308-359`）→ `examples/backends/octop_harness.py:511-544` 的 `_build_request` → 对外响应与单测 Fixture。
- 新增 `GroupContextConfig` 字段：同步 `GroupContextPolicy`（`:102-115`）、`_policy_from_mapping`（`:186-198`）、`_overlay`（`:200-214`）、`README.md:250-308` JSON 示例与 `tests/test_group_context.py`。
- 修改 `feishu_seen` 表结构：`src/octop_gateway/channels/feishu_dedup.py:93-104` 用 `CREATE TABLE IF NOT EXISTS`，**无增量 `ALTER TABLE`**，现有库需手工迁移。
- 修改 iLink 模型 alias：`src/octop_gateway/channels/weixin/types.py:15-102` 的 `Field(alias=...)` 与 `WeixinAPIClient` 的 snake_case 请求键（`:145-201`）必须保持双向一致。

模型术语映射见 [`../../overview/glossary.md`](../../overview/glossary.md)，组件架构见 [`../../architecture/index.md`](../../architecture/index.md)。
