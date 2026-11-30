---
kind: component
scope: media-and-transport
status: draft
origin: generated
source_paths: [src/octop_gateway/media.py, src/octop_gateway/push_routing.py, src/octop_gateway/constraints.py, src/octop_gateway/channels/feishu_dedup.py, src/octop_gateway/format_tables.py]
symbols: [MediaBackend, FileSystemMediaBackend, EPHEMERAL_PUSH_META, strip_ephemeral_push_meta, alias_subject_fields, ChannelConstraints, RateLimiter, ReplyTimeoutGuard, TypingKeepalive, FeishuDedupStore]
upstream: [architecture/index.md, architecture/core-engine.md]
downstream: [integrations/index.md, contracts/configuration.md]
---

# 数据持久化、缓存、约束与传输底座组件

本页聚焦平台无关的底座：`media.py` 的可插拔二进制存储、`push_routing.py` 的主动推送元数据清洗、`constraints.py` 的限流/超时/打字保活、`feishu_dedup.py` 的 SQLite 去重，以及 `format_tables.py` 的无 GFM 降级。**各具体外部下游系统的业务字典拼装层一律在 [`integrations/downstream/`](../integrations/index.md) 独立展开**，本页只记录通用底座契约，不带过业务字典。

## 1. 本地持久化契约（媒体二进制与去重 SQLite）

| 表名 / 磁盘文件路径模式 | 主键 / 唯一约束 | 权威读写函数（`路径:行号`） | 事务、锁与安全约束 |
|---|---|---|---|
| `{root_path}/{key}` 文件 | `key` 为后端不透明字符串，同时写入 `ContentPart.local_path` | `FileSystemMediaBackend.save`（`src/octop_gateway/media.py:60-63`）、`read`（`:65-69`）、`exists`（`:71-72`） | `save` 用 `mkdir(parents=True)` + `write_bytes` 全量覆盖；`read` 不存在抛 `FileNotFoundError`；`get_local_path` 返回真实路径供需要磁盘路径的 SDK 使用（`:74-75`） |
| `feishu_seen` SQLite 表 | `PRIMARY KEY (channel_id, message_id)` | `FeishuDedupStore._connect`（`src/octop_gateway/channels/feishu_dedup.py:93-104`）、`already_seen`（`:106-127`） | `threading.Lock` + `BEGIN IMMEDIATE`，先 `DELETE FROM feishu_seen WHERE seen_at < ?` 清理过期，再 `SELECT 1` 判重、`INSERT`，异常 `rollback`；参数化占位符 SQL |

`MediaBackend` ABC（`src/octop_gateway/media.py:19-47`）只约定 `save`/`read`/`exists` 三个异步方法与可选 `get_local_path`（默认 `None`，非文件系统后端由调用方回退 `read(key)`）。`ChannelManager.start()` 未注入后端时默认 `FileSystemMediaBackend("/")`（`src/octop_gateway/manager.py:168-169`）；`BaseChannel.load_media_bytes` 按 `data`（base64）→ `local_path`（backend.read）→ `url`（fetch_remote_media + 缓存）优先级取字节（`src/octop_gateway/channel.py:607-669`），禁止直接 `open(local_path)`。

## 2. 缓存指纹与失效机制

| 缓存维度 | 实现细节与常量 | 源码锚点（`路径:行号`） |
|---|---|---|
| 去重 TTL | `DEDUP_TTL_SECONDS = 24 * 60 * 60`，`already_seen(now, ttl_seconds)` 按 `seen_at < now - ttl` 清理 | `src/octop_gateway/channels/feishu_dedup.py:17`、`src/octop_gateway/channels/feishu_dedup.py:106-127` |
| 陈旧事件年龄门禁 | `_DEFAULT_MAX_MSG_AGE_SECONDS = 180.0`；`OCTOP_FEISHU_MAX_MSG_AGE_SECONDS` 为 `0` 时关闭，非法值回退默认 | `src/octop_gateway/channels/feishu_dedup.py:18`、`src/octop_gateway/channels/feishu_dedup.py:38-52` |
| 进程内共享 ID 缓存 | `FeishuChannel._shared_seen_ids` 为类级 `OrderedDict` + `threading.Lock`，`_DEDUP_MAX_SIZE` 上限淘汰最旧 | `src/octop_gateway/channels/feishu.py:128-129`、`src/octop_gateway/channels/feishu.py:740-742` |
| 去重库路径解析 | `config.dedup_db_path` 优先，否则 `OCTOP_FEISHU_DEDUP_DB`；空结果表示仅内存去重 | `src/octop_gateway/channels/feishu_dedup.py:28-35` |
| 存储单例缓存 | `_STORES` 字典 + `_STORES_LOCK`，`open_dedup_store` 按解析后路径缓存，创建失败仅告警返回 `None` | `src/octop_gateway/channels/feishu_dedup.py:20`、`src/octop_gateway/channels/feishu_dedup.py:130-145` |
| 一次性群上下文清空 | `mark_replied` 在 `clear_after_reply=True` 时 `pop(conversation_id)` 淘汰缓冲 | `src/octop_gateway/group_context.py:391-398` |

## 3. 通用外部传输底座与出站元数据清洗

| 底座类 / 函数 | 统一鉴权与规则 | 默认超时与重试策略 | 无外部环境时的行为 | 源码锚点 |
|---|---|---|---|---|
| `BaseChannel._ensure_http` | 惰性创建共享 `aiohttp.ClientSession`，`_close_http` 关闭 | 由各通道 `aiohttp.ClientTimeout` 决定 | 无网络时各 `_send_*` 捕获 `aiohttp.ClientError` 记日志 | `src/octop_gateway/channel.py:408-433` |
| `strip_ephemeral_push_meta` | 删除 `EPHEMERAL_PUSH_META` 冻结集合中的 17 个一次性上行键 | — | 主动推送必须调用，防止把过期 `msg_id`/`response_url`/`webhook_url` 带入定时任务 | `src/octop_gateway/push_routing.py:8-28`、`:50-54` |
| `alias_subject_fields` | 当 `subject_id` 非空时对每个字段名 `meta.setdefault` 回填 | — | 稀疏推送目标的 `chat_id`/`to_handle`/`recipient_id` 兜底 | `src/octop_gateway/push_routing.py:31-41` |
| `WEIXIN_CONTEXT_TOKEN_KEY` | iLink 持久上下文令牌键，与一次性 `context_token` 区分 | — | cron 从会话行读取此键而非被剥离的临时键 | `src/octop_gateway/push_routing.py:44-47` |
| `convert_markdown_tables` | `_FENCE` 正则保护代码围栏内表格，`renderer` 可插拔 | — | 无原生 GFM 的平台降级为对齐代码块；`convert_tables_to_plain` 降级为键值列表 | `src/octop_gateway/format_tables.py:80-124` |

`resolve_push_subject`（`src/octop_gateway/channel.py:483-502`）是推送总入口：合并 `_known_subjects` 的历史路由元数据 → `_enrich_push_metadata` 平台回填 → `strip_ephemeral_push_meta` 清洗 → 重建 `ChannelSubject`。`EPHEMERAL_PUSH_META` 明确列出 `msg_id`、`msg_idx`、`ref_msg_idx`、`reply_to_bot`、`reply_quote_text`、`reply_to_sender_id`、`message_id`、`source_message_id`、`reply_to_message_id`、`reply_to_text`、`reply_to_is_own_bot`、`_frame`、`_ws_client`、`response_url`、`context_token`、`webhook_url`、`ts`（`src/octop_gateway/push_routing.py:8-28`），新增平台一次性字段必须同步此集合。

## 4. 约束三件套：限流 / 超时 / 打字保活

| 约束类 | 核心参数与默认值 | 行为契约 | 源码锚点 |
|---|---|---|---|
| `ChannelConstraints` | `reply_timeout=0.0`、`send_rate_limit=None`、`typing_keepalive_interval=0.0`、`timeout_strategy="none"`、`tool_hint_throttle=6.0`、`show_tool_hints=True`、`show_thinking=False` | 平台差异集中在各通道 `_default_constraints`；`placeholder_texts` 随机选一条 | `src/octop_gateway/constraints.py:28-95` |
| `RateLimiter` | 滑动窗口 `(max_calls, window_seconds)` | `acquire()` 用 `deque` + `asyncio.Lock`，超限时 `await asyncio.sleep(wait_time)` 等到最旧时间戳过期，睡眠后二次清理 | `src/octop_gateway/constraints.py:128-177` |
| `ReplyTimeoutGuard` | `timeout`、`on_timeout` | `_countdown` 睡 `timeout * 0.8` 后触发回调并置 `_fired=True`；`cancel()` 取消未完成任务 | `src/octop_gateway/constraints.py:185-233` |
| `TypingKeepalive` | `interval`、`send_typing` | 后台任务循环发打字指示，回调异常只记日志不终止任务 | `src/octop_gateway/constraints.py:241-282` |

`RateLimiter.available`（`src/octop_gateway/constraints.py:167-173`）是无需等待的实时可用槽数，`reset()` 清空时间戳用于测试隔离。`apply_config_display_flags`（`:113-120`）从 `ChannelConfig` 的 `show_thinking`/`show_tool_hints` 覆盖约束，`tool_hint_message`（`:98-110`）优先取 `metadata["tool_hint_text"]` 预本地化文本再回退模板。配置键全集见 [`contracts/configuration.md`](../contracts/configuration.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增持久化状态文件**：若该文件影响概览或去重状态，必须同步加入 `EPHEMERAL_PUSH_META`（主动推送）或 `feishu_seen` 的清理条件，否则定时任务会读到陈旧路由或去重表无限增长。
- **改 SQL 表结构**：`feishu_seen` 的 DDL 在 `src/octop_gateway/channels/feishu_dedup.py:93-104` 用 `CREATE TABLE IF NOT EXISTS`，无增量 `ALTER TABLE` 迁移；现有库字段变更需手工迁移，回归 `tests/channels/test_feishu.py`。
- **改媒体优先级**：`load_media_bytes`（`src/octop_gateway/channel.py:607-669`）与 `_persist_media_part`（`:694-726`）成对修改，并核对 12 个适配器 `fetch_remote_media` 覆写与 `tests/test_media_integration.py`。
- **改限流/超时默认值**：`src/octop_gateway/constraints.py:28-95` → `BaseChannel._default_constraints`（`src/octop_gateway/channel.py:343-355`）→ 各通道覆写 → `tests/test_constraints.py`。
- **新增一次性上行元数据键**：同步 `src/octop_gateway/push_routing.py:8-28` 与各 `_enrich_push_metadata`（`src/octop_gateway/channel.py:504-506` 为基类空实现），并回归 `tests/test_push_routing.py`。
- **必跑回归**：`pytest tests/test_media.py tests/test_constraints.py tests/test_push_routing.py tests/test_format_tables.py tests/channels/test_feishu.py`。

下游业务封装清单见 [`integrations/index.md`](../integrations/index.md)，环境变量与去重库开关见 [`contracts/configuration.md`](../contracts/configuration.md)。
