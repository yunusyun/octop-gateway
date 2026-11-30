---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/group_context.py, src/octop_gateway/push_routing.py]
symbols: [handle_inbound, _worker_loop, GroupContextManager.prepare, push_text, resolve_push_subject]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

全量归档本库对外业务用例与后台自动化闭环流程（`WF-*`），建立「业务场景 ↔ 触发入口 ↔ 下游扇出 ↔ 数据模型」的结构化索引。本库是网关 SDK，**没有 HTTP 路由/定时器注册**，业务触发源是宿主调用与各平台 SDK 回调；接口全量清单见 [`contracts/api-reference.md`](../contracts/api-reference.md)。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口（路由 / 定时器 / 命令 + `路径:行号`） | 串联模块与外部下游链 | 变更的核心实体/状态 | 专页路径 |
|---|---|---|---|---|---|---|
| `WF-01` | `DOM-01` 入站消息处理 | 平台原生消息 → 统一回复闭环 | SDK 回调 → `ChannelManager.enqueue`（`src/octop_gateway/manager.py:275-295`）→ `_worker_loop`（`:772-833`）→ `handle_inbound`（`src/octop_gateway/channel.py:843-862`） | Manager 队列 → BaseChannel 共享模板 → GroupContextManager → MessageProcessor → 平台 `_send_*` | `InboundMessage`、`InboundReceipt.attempted/delivered`、`GroupContext` 缓冲 | [`wf-inbound-processing.md`](wf-inbound-processing.md) |
| `WF-02` | `DOM-02` 群会话治理 | 群激活、被动上下文与 owner 命令/工具保护 | `_prepare_inbound`（`src/octop_gateway/channel.py:898-941`）、`_worker_loop` 准入（`:792`）、`_admit`（`:737-770`） | `GroupContextManager.accepts/prepare/should_persist_media/mark_replied` → `InboundMessage.group_context` / `allowed_tools` | `GroupContextPolicy`、`GroupContext.messages`、`_buffers` | [`wf-group-admission.md`](wf-group-admission.md) |
| `WF-03` | `DOM-03` 主动触达 | 定时/管理/webhook 主动推送 | `ChannelManager.push_text/push_content/push_to_all`（`src/octop_gateway/manager.py:343-365`、`:897-911`） | `BaseChannel.push_*` → `resolve_push_subject` → `strip_ephemeral_push_meta` → 平台 `_send_*` | `ChannelSubject.metadata`（剥离一次性键） | [`wf-proactive-push.md`](wf-proactive-push.md) |
| `WF-04` | `DOM-04` 通道生命周期 | 注册、启动、探测、停机 | `ChannelManager.start/stop`（`:157-243`）、`add_channel`（`:395`）、`probe_channel`（`:602`）、`remove_channel`（`:709`） | `_register_channel` → 各适配器 `start/stop` | `_channels`/`_queues`/`_workers`/`_session_locks` | [`../architecture/manager-workers.md`](../architecture/manager-workers.md) |
| `WF-05` | `DOM-05` 插件扩展 | 自定义通道 kind 注册与热替换 | `register_channel_kind`（`src/octop_gateway/channels/__init__.py:143-164`）、`unregister_channel_kind`（`:167-181`） | `BUILTIN_CHANNELS`、`_PLUGIN_OWNERS`、parity 测试 | 注册项（不含运行实例） | [`../architecture/channel-adapters.md`](../architecture/channel-adapters.md) |
| `WF-06` | `DOM-06` 凭据绑定 | QQ / 微信 iLink 扫码换取凭据 | `QQBotQRLogin.fetch_qr_code`（`src/octop_gateway/channels/qq/login_qr.py:76-90`）、`WeixinQRLogin` | `https://q.qq.com` / iLink 绑定端点 → AES-GCM 解密 → `Config` | `QQBotQRCredentials`、`_bind_keys`（内存） | [`../integrations/downstream/qq-bot.md`](../integrations/downstream/qq-bot.md) |

## 2. 业务域 ↔ 接口组 ↔ 错误码 ↔ 配置键交叉速查

| 业务域 | 入向接口前缀 | 调用的外部下游封装 | 专属错误码 / 降级标识前缀 | 核心控制配置键 |
|---|---|---|---|---|
| `DOM-01` 入站消息处理 | `ChannelManager.enqueue` / `BaseChannel.handle_inbound`（见 [`../contracts/api/manager-api.md`](../contracts/api/manager-api.md)） | 12 个平台 `_send_*`（[`../integrations/index.md`](../integrations/index.md)） | `ERROR` 事件、`An error occurred while processing your message.`（`src/octop_gateway/channel.py:1079-1082`） | `workers_per_channel`、`queue_maxsize`、`ChannelConstraints.*` |
| `DOM-02` 群会话治理 | `AdmissionHandler` / `set_inbound_handler`（[`../contracts/api/manager-api.md`](../contracts/api/manager-api.md)） | 无外部调用（纯内存策略） | `capability_degraded=True`（`src/octop_gateway/group_context.py:383`）、非 owner 命令静默丢弃（`:251`） | `enabled`、`visibility`、`activation`、`history`、`history_limit`、`history_ttl_seconds`、`clear_after_reply`、`owner_commands_only`、`owner_ids`、`owner_tools_only` |
| `DOM-03` 主动触达 | `push_text` / `push_content` / `push_to_all` | 12 个平台 `_send_*` | 通道不存在 `ValueError("Channel not found: ...")`（`src/octop_gateway/manager.py:351-352`） | `EPHEMERAL_PUSH_META`、`weixin_context_token`（`src/octop_gateway/push_routing.py:8-47`） |
| `DOM-04` 通道生命周期 | `start` / `stop` / `add_*_channel` / `probe_channel` | 平台 SDK 连接 | `ChannelCredentialsError`（`src/octop_gateway/channel.py:203-213`） | `required_credentials`、`channel_id`、`tenant_id` |
| `DOM-05` 插件扩展 | `register_channel_kind` / `registered_channel_kinds` | 宿主自定义适配器 | `ValueError`/`TypeError`（`src/octop_gateway/channels/__init__.py:153-162`） | `plugin_id`、`SUPPORTED_CHANNEL_KINDS` |
| `DOM-06` 凭据绑定 | `fetch_qr_code` / `poll` / `wait_for_login` | `q.qq.com`、iLink | `RuntimeError`（QR 过期/超时/解密失败） | `poll_interval`、`timeout_s=480.0` |

## 3. 全局业务不变量速查

1. **入站模板不可绕过**：任何平台事件都必须经 `BaseChannel.handle_inbound` 五步生命周期（`src/octop_gateway/channel.py:843-862`），适配器只覆写约定钩子；`_process_inbound` 覆写仍保留 preparation/finalization（`:948-952`）。
2. **群工具天花板只收紧**：`utils.merge_messages` 对 `allowed_tools` 取 `set` 交集（`src/octop_gateway/utils.py:103-124`），`GroupContextManager.prepare` 对非 owner 置 `[]`（`src/octop_gateway/group_context.py:314-319`），合并或批处理不得放大权限。
3. **推送必须剥离一次性上行元数据**：`resolve_push_subject` 必经 `strip_ephemeral_push_meta`（`src/octop_gateway/channel.py:493-494`），否则定时任务会携带过期 `msg_id`/`response_url`。
4. **失败不等于未送达**：`InboundReceipt.attempted`/`delivered` 分开记账（`src/octop_gateway/channel.py:69-79`、`:447-459`），宿主不得据发送失败盲目重发（`docs/inbound-admission.md:28-34`）。
5. **凭据不落盘**：QR 一次性解密密钥仅存 `_bind_keys` 内存字典，成功/过期/取消/超时即丢弃（`src/octop_gateway/channels/qq/login_qr.py:112-143`），凭据持久化由宿主负责。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增业务流程：在本页 §1 登记 `WF-*` ID、触发入口与状态迁移，并在 [`../overview/business-architecture.md`](../overview/business-architecture.md) §3 同步主索引、在 §2 补业务域交叉速查行。
- 改业务不变量：核对 [`../overview/business-architecture.md`](../overview/business-architecture.md) §4 与本页 §3，新增源码强制校验锚点，并回归对应 `WF-*` 专页与 `tests/test_group_context.py`。
- 改错误码或配置键：`src/octop_gateway/manager.py:350-352` 的 `ValueError`、群策略字段与 `EPHEMERAL_PUSH_META` 分别联动 [`../contracts/error-codes.md`](../contracts/error-codes.md)、[`../contracts/configuration.md`](../contracts/configuration.md)。
- 新增下游平台：同步 [`../integrations/index.md`](../integrations/index.md) §3 下游总表本页 §2 交叉速查与 `downstream/<target>.md` 独立契约页。
- 必跑：`pytest tests/test_manager.py tests/test_group_context.py tests/test_push_routing.py tests/test_channel_config.py`。

业务流程全景与角色触发源见 [`../overview/business-architecture.md`](../overview/business-architecture.md)，符号级主干链路见 [`../overview/callchain-panorama.md`](../overview/callchain-panorama.md)，核心实体字段字典见 [`domain-models/index.md`](domain-models/index.md)。
