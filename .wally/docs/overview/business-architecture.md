---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [README.md, src/octop_gateway/manager.py, src/octop_gateway/channel.py, src/octop_gateway/group_context.py, src/octop_gateway/channels/__init__.py]
symbols: [MessageProcessor, ChannelManager, BaseChannel, GroupContextManager, add_channel, register_channel_kind]
upstream: [INDEX.md]
downstream: [business/index.md, business/domain-models/index.md]
---

# 业务架构全景

本仓面向的调用角色是「宿主 AI Agent / Bot 应用」：宿主写一次 `MessageProcessor`，`ChannelManager` 把 12 个 IM 平台的原生消息统一成 `InboundMessage` 并把 `MessageEvent` 流投递回各平台。业务闭环为「接入 → 规范化 → 群策略准入 → 处理器 → 出站」，平台差异全部收敛在网关内，换平台只是配置变更（`README.md:31-33`、`:50-52`）。多仓视角：`octop-harness`/`octop-memory`/`octop-browser`/`Octop` 是 `README.md:344-352` 列出的协作仓，本仓不含其源码，不构成 `repo_deps` 边（见 [`../operations/boundary.md`](../operations/boundary.md)）。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源 Actors and Triggers"]
        User["IM 平台终端用户"]
        Host["宿主应用 / Agent 运行时"]
        Timer["定时任务 / Webhook / 管理入口"]
    end
    subgraph domains ["业务能力域"]
        D1["DOM-01 入站消息处理"]
        D2["DOM-02 群会话治理"]
        D3["DOM-03 主动触达"]
        D4["DOM-04 通道生命周期与扩展"]
    end
    subgraph comps ["支撑组件与下游"]
        C1["ChannelManager 队列与会话锁"]
        C2["BaseChannel 共享模板"]
        C3["GroupContextManager 策略"]
        C4["12 平台适配器"]
    end

    User --> D1
    Host --> D1
    Timer --> D3
    D1 --> C1
    D1 --> C2
    D2 --> C3
    D3 --> C4
    D4 --> C1
    C1 --> C2
    C2 --> C3
    C2 --> C4
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入/配额约束 | 关联业务清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | 入站消息处理 | 把平台原生事件规范化、批处理、交给处理器并投递回复 | `InboundMessage`、`MessageEvent`、`InboundReceipt` | `src/octop_gateway/manager.py`、`channel.py` | 每通道 `queue_maxsize=1000`、`workers_per_channel=4`、会话锁（`src/octop_gateway/manager.py:100-137`、`:835-838`） | [`../business/index.md`](../business/index.md) |
| `DOM-02` | 群会话治理 | 群可见性/激活分离、被动上下文缓冲、owner 命令与工具保护 | `GroupContextConfig`、`GroupContextPolicy`、`GroupContext` | `src/octop_gateway/group_context.py` | `owner_commands_only` 默认 `True`、`owner_tools_only` 默认 `False`、`history_limit=10`、`ttl=300.0`（`:102-138`） | [`../business/wf-group-admission.md`](../business/wf-group-admission.md) |
| `DOM-03` | 主动触达 | 定时/管理/webhook 主动推送、全量广播、会话内定时任务 | `ChannelSubject.metadata` | `src/octop_gateway/channel.py`、`push_routing.py` | `EPHEMERAL_PUSH_META` 17 键剥离、公共限流槽（`src/octop_gateway/channel.py:435-443`、`:483-534`） | [`../business/wf-proactive-push.md`](../business/wf-proactive-push.md) |
| `DOM-04` | 通道生命周期与扩展 | 注册/启动/探测/停机、自定义 kind 插件 | `_channels`/`_queues`/`BUILTIN_CHANNELS` | `src/octop_gateway/manager.py`、`channels/__init__.py` | 内置 kind 不可覆盖、插件需 `plugin_id`（`channels/__init__.py:143-164`） | [`../architecture/channel-adapters.md`](../architecture/channel-adapters.md) |
| `DOM-05` | 媒体与约束底座 | 二进制存储、去重、限流/超时/打字保活、表格降级 | `MediaBackend`、`feishu_seen` | `media.py`、`feishu_dedup.py`、`constraints.py`、`format_tables.py` | 24 小时去重 TTL、180 秒陈旧门禁（`src/octop_gateway/channels/feishu_dedup.py:17-18`） | [`../architecture/media-and-transport.md`](../architecture/media-and-transport.md) |

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口（路由 / 定时器 / 命令） | 串联组件与下游（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| `WF-01` | 平台原生消息 → 统一回复闭环 | SDK 回调 → `ChannelManager.enqueue`（`src/octop_gateway/manager.py:275-295`） | `enqueue → _worker_loop → handle_inbound → MessageProcessor → 平台 _send_*` | `queued → processing → replied/failed` | [`../business/wf-inbound-processing.md`](../business/wf-inbound-processing.md) |
| `WF-02` | 群激活与被动上下文、owner 保护 | `_prepare_inbound`（`src/octop_gateway/channel.py:898-941`）、`_admit`（`src/octop_gateway/manager.py:737-770`） | `GroupContextManager.accepts → should_persist_media → prepare → mark_replied` | `observed → buffered/activated → cleared/retained` | [`../business/wf-group-admission.md`](../business/wf-group-admission.md) |
| `WF-03` | 定时/管理主动推送 | `push_text`/`push_content`/`push_to_all`（`src/octop_gateway/manager.py:343-365`、`:897-911`） | `push_* → resolve_push_subject → strip_ephemeral_push_meta → 平台 _send_*` | `metadata 剥离一次性键` | [`../business/wf-proactive-push.md`](../business/wf-proactive-push.md) |
| `WF-04` | 通道注册与生命周期 | `start`/`stop`/`add_*_channel`（`src/octop_gateway/manager.py:157-243`、`:913-1151`） | `_register_channel → 适配器 start/stop` | `_channels/_queues/_workers` 建立与清空 | [`../architecture/manager-workers.md`](../architecture/manager-workers.md) |
| `WF-05` | 插件 kind 注册 | `register_channel_kind`（`src/octop_gateway/channels/__init__.py:143-164`） | `BUILTIN_CHANNELS + _PLUGIN_OWNERS` | 注册项增删（不动运行实例） | [`../architecture/channel-adapters.md`](../architecture/channel-adapters.md) |
| `WF-06` | QQ / iLink 扫码凭据绑定 | `QQBotQRLogin.fetch_qr_code`（`src/octop_gateway/channels/qq/login_qr.py:76-90`） | `create_bind_task → poll_bind_result → AES-GCM 解密 → Config` | `pending → success/expired` | [`../integrations/downstream/qq-bot.md`](../integrations/downstream/qq-bot.md) |

## 4. 全局业务不变量（不可破坏的业务红线）

1. **权限与资源归属不变量**：`owner_commands_only` 默认 `True`，非 owner 的内置群命令在 `accepts` 阶段静默丢弃，且排除于被动上下文（`src/octop_gateway/group_context.py:244-252`、`README.md:303-304`）。
2. **读写一致性 / 工具天花板不变量**：`utils.merge_messages` 对 `allowed_tools` 取交集（`src/octop_gateway/utils.py:103-124`），`prepare` 对非 owner 置 `[]`（`src/octop_gateway/group_context.py:314-319`），合并或批处理不得放大权限。
3. **幂等与防重入不变量**：`_session_lock`（`src/octop_gateway/manager.py:835-838`）串行同会话；`FeishuDedupStore.already_seen` 用 `PRIMARY KEY (channel_id, message_id)` + TTL 判重（`src/octop_gateway/channels/feishu_dedup.py:106-127`）；QQ 仅两个明确 Markdown 拒绝码允许重发（`qq/channel.py:514`）。
4. **敏感凭据安全不变量**：QR 一次性密钥仅存内存（`qq/login_qr.py:74`、`:141-143`），`AGENTS.md:597-602` 要求密钥不明文落库、不回显、不写日志、SQL 参数化；`README.md:238-240` 明确凭据持久化由宿主负责。
5. **失败不等于未送达不变量**：`InboundReceipt.attempted`/`delivered` 分开记账（`src/octop_gateway/channel.py:69-79`、`:447-459`），宿主不得据发送失败盲目重发（`docs/inbound-admission.md:28-34`）。

业务能力全表见 [`../business/index.md`](../business/index.md)，实体字段字典见 [`../business/domain-models/index.md`](../business/domain-models/index.md)，主干符号链路见 [`callchain-panorama.md`](callchain-panorama.md)。
