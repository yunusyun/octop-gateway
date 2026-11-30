---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/group_context.py, src/octop_gateway/channels/feishu_dedup.py, src/octop_gateway/models.py]
symbols: [health_metrics, note_inbound, note_outbound, note_reconnect, InboundReceipt, current_inbound_receipt, list_subjects, channel_ids, max_message_age_seconds]
upstream: [contracts/error-codes.md, architecture/manager-workers.md]
downstream: [operations/pitfalls-and-adr.md]
---

# 可观测性信号与故障定位决策树（Agent Runbook）

本库无图形化监控面板、无结构化审计端点、无 `GET /health`；可观测性由「`BaseChannel.health_metrics()` 计数器 + `logging` 日志 + `InboundReceipt` 回执 + 内存注册表查询」构成。本页给出信号读取入口与症状到源码根因的确定性排查路径；错误字面量全表见 [`../contracts/error-codes.md`](../contracts/error-codes.md)。

## 1. 诊断信号读取入口表

| 信号类别 | 接口 / 磁盘文件位置 | 核心诊断字段 | 源码锚点（`路径:行号`） |
|---|---|---|---|
| 通道健康计数 | `BaseChannel.health_metrics()` | 返回 inbound / outbound / reconnect 等计数字典 | `src/octop_gateway/channel.py:322-332` |
| 入站/出站/重连打点 | `note_inbound()` / `note_outbound()` / `note_reconnect()` | 递增对应计数器 | `src/octop_gateway/channel.py:309-320` |
| 注册通道清单 | `ChannelManager.channel_ids()` / `get_channel(channel_id)` | 当前已注册通道 ID 列表 | `src/octop_gateway/manager.py:391-393`、`:729-735` |
| 已知会话对象 | `BaseChannel.list_subjects()` / `get_subject(subject_id)` / `ChannelManager.list_all_users()` | `ChannelSubject`（含 `metadata` 路由 extras） | `src/octop_gateway/channel.py:792-800`、`src/octop_gateway/manager.py:886-895` |
| 送达回执 | `current_inbound_receipt()` / `InboundReceipt` | `attempted`、`delivered`、`input_filter`、`text_filter`、`suppress_thinking` | `src/octop_gateway/channel.py:69-88`、`docs/inbound-admission.md:28-34` |
| 群策略生效状态 | `GroupContextManager.policy_for(message)` | `GroupContextPolicy`（可见性/激活/owner 开关） | `src/octop_gateway/group_context.py:304-306` |
| 群上下文降级标记 | `InboundMessage.group_context.capability_degraded` | `True` 表示 `always` 被降级为 `mention` | `src/octop_gateway/models.py:165`、`src/octop_gateway/group_context.py:378-384` |
| 飞书去重陈旧门禁 | `max_message_age_seconds()` | `OCTOP_FEISHU_MAX_MSG_AGE_SECONDS`，默认 180 秒 | `src/octop_gateway/channels/feishu_dedup.py:38-52` |
| 去重持久化文件 | `<OCTOP_FEISHU_DEDUP_DB>/feishu_seen` | `(channel_id, message_id, seen_at)` | `src/octop_gateway/channels/feishu_dedup.py:93-127` |
| 媒体文件 | `{MediaBackend.root_path}/{key}` | `ContentPart.local_path` 指向的字节 | `src/octop_gateway/media.py:60-75` |
| 日志信号 | Python `logging`（`logger = logging.getLogger(__name__)`） | `Worker error`、`inbound admission handler failed`、`Event stream cleanup failed` 等 | `src/octop_gateway/manager.py:29`、`src/octop_gateway/channel.py:51`、`src/octop_gateway/utils.py:21` |

## 2. 症状 → 根因定位与修复决策树

### 症状 A：消息已到达平台但机器人不回复

1. 查 `channel_ids()`（`src/octop_gateway/manager.py:729-735`）：通道是否已注册；`get_channel(channel_id)` 是否为 `None`。
2. 查 worker 日志 `Worker error: channel=<id>`（`src/octop_gateway/manager.py:829-831`）：单条坏 payload 或适配器异常是否被隔离；该异常只记日志不终止 worker。
3. 查群准入：`group_context_manager.accepts(message)`（`src/octop_gateway/manager.py:792-793`）与 `GroupContextManager.accepts`（`src/octop_gateway/group_context.py:244-252`）；若 `non_owner_blocked_in_group:`（`:251`）出现，说明非 owner 内置群命令被 `owner_commands_only` 静默丢弃。
4. 查 `Inbound filter failed; message skipped`（`src/octop_gateway/channel.py:895`）：`receipt.input_filter` 异常导致消息被吞。
5. 查 `force_activation` 分支（`src/octop_gateway/channel.py:911-914`）：`visibility != "all"` 时强制激活返回 `None`。
6. 查 `GroupContextManager.prepare`（`src/octop_gateway/group_context.py:308-359`）：`should_process` 为假时消息只进被动缓冲、返回 `None`（`:333-336`），属预期行为，见 [`../business/wf-group-admission.md`](../business/wf-group-admission.md)。

### 症状 B：回复发送失败或内容被吞

1. 读 `current_inbound_receipt()`（`src/octop_gateway/channel.py:86-88`）：`attempted=True` 但 `delivered=False` 表示发送后失败，**不等于未送达**，宿主不得盲目重发（`docs/inbound-admission.md:28-34`）。
2. 查 `inbound text filter failed; reply suppressed`（`src/octop_gateway/channel.py:1135`）与 `... finish failed; reply suppressed`（`:1154`）：过滤器抛异常或返回非 `str` 时 fail-closed 返回 `None`，原文被抑制（`:1116-1156`）。
3. 查 `An error occurred while processing your message.`（`src/octop_gateway/channel.py:1079-1082`）：宿主处理器异常；`_finalize_inbound` 因 `processing_succeeded=False` **不清空**群上下文（`:943-946`）。
4. 查平台字典错误：按 [`../contracts/error-codes.md`](../contracts/error-codes.md) §3 下游翻译矩阵定位（飞书 `code != 0`、QQ `status`、iLink `WeixinAPIError`、Slack `ok` 非真等）。
5. 查 `delivery_failed=True`（`src/octop_gateway/channels/telegram/channel.py:570`、`:594`）：`NetworkError` 后该回合停止后续发送，避免重复消息。

### 症状 C：主动推送/定时任务把回复发到错误会话

1. 核对 `EPHEMERAL_PUSH_META`（`src/octop_gateway/push_routing.py:8-28`）17 个键是否被 `resolve_push_subject` 剥离（`src/octop_gateway/channel.py:493-494`）；漏剥 `msg_id`/`response_url`/`webhook_url` 会让定时任务误走被动回复路径。
2. 核对 `_enrich_push_metadata` 平台覆写是否用 `alias_subject_fields` 的 `setdefault`（`src/octop_gateway/push_routing.py:31-41`）回填 `chat_id`/`to_handle`/`recipient_id`，且不覆盖显式值。
3. 核对 iLink 持久令牌 `weixin_context_token`（`src/octop_gateway/push_routing.py:46`）是否被误加入剥离集合，见 [`../business/wf-proactive-push.md`](../business/wf-proactive-push.md)。
4. 核对 `run_in_session`（`src/octop_gateway/manager.py:367-385`）是否让定时任务与入站共享会话锁，防止交错。

### 症状 D：飞书消息重复处理或陈旧事件被消费

1. 查 `OCTOP_FEISHU_DEDUP_DB`（`src/octop_gateway/channels/feishu_dedup.py:28-35`）：未配置则仅内存去重，进程重启即丢失 ID（`src/octop_gateway/channels/feishu.py:128-129`）。
2. 查 `feishu_seen` 表 TTL `DEDUP_TTL_SECONDS=86400`（`:17`）与 `already_seen` 的 `DELETE ... WHERE seen_at < ?`（`:106-127`）。
3. 查 `OCTOP_FEISHU_MAX_MSG_AGE_SECONDS`（`:38-52`）：默认 180 秒，非法值回退；`0` 关闭陈旧门禁。
4. 查 `message_create_time_seconds`（`:55-72`）：毫秒/秒单位换算由 `_MILLISECOND_THRESHOLD=10**11`（`:19`）判定。

### 症状 E：媒体不可用或上传失败

1. 按 `load_media_bytes` 三源优先级核对（`src/octop_gateway/channel.py:607-669`）：`data` → `local_path` → `url`；`TextContent` 直接抛 `ValueError`（`:622`）。
2. 查 `FileNotFoundError(f"Media not found: {key}")`（`src/octop_gateway/media.py:68`）：`save` 与 `read` 的 key 是否一致。
3. 查平台降级文本标记 `[label (upload unavailable)]`（`telegram/channel.py:733`）、`[label (local upload failed)]`（`src/octop_gateway/channels/dingtalk.py:371`）、`[label (native upload failed)]`（`src/octop_gateway/channels/wecom.py:289`），见 [`../contracts/error-codes.md`](../contracts/error-codes.md) §4。

## 3. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增诊断日志字面量：同步本页 §1/§2 与 [`../contracts/error-codes.md`](../contracts/error-codes.md) §4，便于排障检索。
- 改 `health_metrics()` 返回结构：`src/octop_gateway/channel.py:322-332` 与 `note_*`（`:309-320`）成对修改。
- 改回执字段：`InboundReceipt`（`:69-79`）与 `docs/inbound-admission.md:28-48` 的过滤回调语义联动。
- 改去重门禁：`src/octop_gateway/channels/feishu_dedup.py:38-52`、`:106-127` 与 `tests/channels/test_feishu.py` 同步。
- 必跑：`pytest tests/test_manager.py tests/channels/test_error_delivery.py tests/channels/test_feishu.py tests/test_push_routing.py`。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增诊断日志字面量：同步本页 §1/§2 与 [`../contracts/error-codes.md`](../contracts/error-codes.md) §4，保证排障检索可按原词命中。
- 改 `health_metrics()` 返回结构：`src/octop_gateway/channel.py:322-332` 与 `note_inbound`/`note_outbound`/`note_reconnect`（`:309-320`）成对修改。
- 改回执字段：`InboundReceipt`（`src/octop_gateway/channel.py:69-79`）与 `docs/inbound-admission.md:28-48` 的过滤回调语义联动。
- 改去重门禁：`src/octop_gateway/channels/feishu_dedup.py:38-52`、`:106-127` 与 `tests/channels/test_feishu.py` 同步。
- 改推送诊断：`src/octop_gateway/push_routing.py:8-28` 与 `tests/test_push_routing.py` 同步，见 [`../business/wf-proactive-push.md`](../business/wf-proactive-push.md)。
- 必跑：`pytest tests/test_manager.py tests/channels/test_error_delivery.py tests/channels/test_feishu.py tests/test_push_routing.py`。

高危雷区与存量死代码见 [`pitfalls-and-adr.md`](pitfalls-and-adr.md)，配置键与环境变量见 [`../contracts/configuration.md`](../contracts/configuration.md)。
