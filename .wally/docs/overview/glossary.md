---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [src/octop_gateway/models.py, src/octop_gateway/channel.py, src/octop_gateway/group_context.py, src/octop_gateway/channels/__init__.py]
symbols: [InboundMessage, MessageEvent, ContentPart, ChannelSubject, MessageProcessor, BaseChannel, GroupContextPolicy, ChannelKind]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [business/domain-models/index.md, architecture/index.md]
---

# 领域术语与代码符号精确映射表

消除「IM 平台业务话术」「宿主 Agent 术语」与底层源码类名、字典键之间的命名鸿沟，供 Agent 把自然语言需求精准翻译为代码符号。本页术语在 [`overview/system-architecture.md`](system-architecture.md) 的分层中被复用，字段细节见 [`business/domain-models/message-models.md`](../business/domain-models/message-models.md)。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求/业务常见叫法（含别名/缩写） | 精确技术与业务定义 | 源码对应类 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 一条入站消息 / 用户消息 / 上行 | 平台原生事件经 `parse_inbound` 规范化后的统一入站模型 | `InboundMessage` | `src/octop_gateway/models.py:168-201` |
| 机器人回复事件 / 下行事件 / 流式 token | 处理器产出的单个事件，`DELTA` 累积、`COMPLETED` 收尾 | `MessageEvent`, `MessageEventType` | `src/octop_gateway/models.py:204-305` |
| 富文本片段 / 图文混排 / 附件 | 判别联合 `ContentPart`，`type` 字面量作判别器 | `ContentPart`, `TextContent`, `ImageContent` | `src/octop_gateway/models.py:116-119` |
| 会话对象 / 回复目标 / 推送目标 | 出站路由句柄，`subject_id` + `metadata` 携带平台原生目标 | `ChannelSubject` | `src/octop_gateway/models.py:314-334` |
| 处理器 / Agent 回调 / bot 逻辑 | `Callable[[InboundMessage], AsyncIterator[MessageEvent]]` 类型别名 | `MessageProcessor` | `src/octop_gateway/channel.py:65-66` |
| 通道 / 适配器 / 平台实现 | 继承 `BaseChannel` 的具体 IM 平台实现类 | `BaseChannel` | `src/octop_gateway/channel.py:248` |
| 通道类型 / kind / 平台标识 | 12 个内置通道的字符串枚举与懒加载映射表 | `ChannelKind`, `_CHANNEL_MAP` | `src/octop_gateway/channels/__init__.py:12-25` |
| 群策略 / 群激活 / 可见性 | 群消息「平台可见性」与「机器人回复激活」分离的有效策略 | `GroupContextConfig`, `GroupContextPolicy` | `src/octop_gateway/group_context.py:102-138` |
| 被动上下文 / 群聊历史缓冲 | 未触发 Agent 回合的群聊消息，带 TTL 与条数上限 | `GroupContext.messages`, `GroupContextMessage` | `src/octop_gateway/models.py:147-165` |
| 工具天花板 / 工具权限 | 单次调用的工具上限，`None` 继承、`[]` 全拒 | `InboundMessage.allowed_tools` | `src/octop_gateway/models.py:184-185` |
| 主动推送 / 定时关怀 / cron 消息 | 无用户上行触发的机器人主动发送，需清理一次性上行元数据 | `push_text`, `push_message` | `src/octop_gateway/channel.py:508-534` |
| 准入钩子 / 预处理器 | 会话批处理前拦截每条入站的宿主回调 | `AdmissionHandler`, `set_inbound_handler` | `src/octop_gateway/manager.py:143-151` |
| 送达回执 / attempted / delivered | 区分「已尝试发送」与「已确认发送」的回执，发送失败不等于未送达 | `InboundReceipt` | `src/octop_gateway/channel.py:69-79` |

## 2. 易混概念严格辨析（Disambiguation）

| 概念 A（`源码符号`） | 概念 B（`源码符号`） | 关键差异（粒度 / 读写时机 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| `reply_text`（回复） | `push_text`（主动推送） | 回复携带本次上行的 `msg_id`/`response_url` 等一次性元数据；推送经 `resolve_push_subject` 调用 `strip_ephemeral_push_meta` 剥离，误用会把过期引用带进定时任务 | `src/octop_gateway/channel.py:447-457` vs `src/octop_gateway/channel.py:526-534` |
| `ChannelSubject.metadata`（路由元数据） | `InboundMessage.metadata`（消息元数据） | 前者是持久化在 `_known_subjects` 的出站路由上下文，每次上行刷新；后者是单条消息的临时上下文（sender_id、chat_type、bot_mentioned） | `src/octop_gateway/channel.py:804-841` vs `src/octop_gateway/models.py:186` |
| `GroupVisibility.auto/all/mention_only`（平台可见性） | `GroupActivation.mention/always`（回复激活） | 可见性描述平台授予的权限，激活描述机器人是否回复；`always` 仅在 `visibility=all` 时生效，否则被降级为 `mention` 并置 `capability_degraded` | `src/octop_gateway/group_context.py:79-99` 与 `src/octop_gateway/group_context.py:378-384` |
| `SUPPORTED_CHANNEL_KINDS`（内置快照） | `registered_channel_kinds()`（含插件） | 前者是 `_CHANNEL_MAP` 的冻结兼容快照；后者额外并入 `_PLUGIN_OWNERS` 注册的插件 kind，插件不得覆盖内置 kind | `src/octop_gateway/channels/__init__.py:50` 与 `src/octop_gateway/channels/__init__.py:138-140` |
| `DELTA`（流式片段） | `MESSAGE`（完整消息） | `DELTA` 进 `delta_buffer` 累积到 `COMPLETED` 一次性发；`MESSAGE` 立即投递并先冲刷缓冲，混用会造成重复或乱序 | `src/octop_gateway/channel.py:996-1056` |
| `MediaBackend` 的 `local_path`（存储键） | `ContentPart.url`（远端地址） | `local_path` 是后端不透明 key，必须经 `backend.read`；`url` 需 `fetch_remote_media` 拉取。优先级为 `data` > `local_path` > `url` | `src/octop_gateway/media.py:19-47` 与 `src/octop_gateway/channel.py:607-669` |

## 3. 代码命名与枚举惯例

- **模块/文件前缀约定**：平台适配层统一位于 `src/octop_gateway/channels/`，单文件平台用 `<kind>.py`（如 `feishu.py`），复杂平台用子包 `<kind>/channel.py` 加辅助模块（`qq/`、`telegram/`、`weixin/`、`yuanbao/`、`xiaoyi/`）；核心层不得反向 import `channels/*`，见 [`architecture/module-dep-matrix.md`](../architecture/module-dep-matrix.md)。
- **`_` 前缀约定**：`_send_*`、`_prepare_inbound`、`_persist_media`、`_group_context` 等下划线方法为 `BaseChannel` 内部模板钩子，宿主与适配器只覆写约定钩子，不得替换 `handle_inbound` 模板本身（`src/octop_gateway/channel.py:843-862`）。
- **关键状态值字面量约定**：`MessageEventType` 共 11 个 `str` 枚举字面量（`message`/`delta`/`thinking`/`thinking_delta`/`flush`/`typing`/`tool_start`/`tool_end`/`error`/`completed`），定义于 `src/octop_gateway/models.py:127-139`；`GroupActivation` 仅 `mention`/`always`，`GroupHistoryMode` 仅 `recent`/`none`，定义于 `src/octop_gateway/group_context.py:88-99`。
- **通道 kind 字面量集合**：`discord`/`feishu`/`dingtalk`/`qq`/`wecom`/`weixin`/`yuanbao`/`xiaoyi`/`mqtt`/`telegram`/`slack`/`whatsapp` 共 12 个，与 `_CLASS_NAMES` 一一对应并由 parity 测试守护（`src/octop_gateway/channels/__init__.py:12-25`）。
- **配置别名与凭据约定**：`ChannelConfig.from_dict` 通过 `field_aliases` 把旧键映射到规范字段，未识别键被静默忽略；`required_credentials` 由 `missing_credentials` 校验并抛 `ChannelCredentialsError`（`src/octop_gateway/channel.py:132-193`）。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增术语或枚举字面量：同步本页 §1/§3 与 [`../contracts/configuration.md`](../contracts/configuration.md) 的策略开关表，并核对 `src/octop_gateway/models.py:127-139` 与 `src/octop_gateway/group_context.py:79-99` 的枚举定义。
- 改易混概念辨析：本页 §2 的 `reply_text`/`push_text`、`GroupVisibility`/`GroupActivation` 等对照锚点分别联动 [`../business/wf-proactive-push.md`](../business/wf-proactive-push.md) 与 [`../business/wf-group-admission.md`](../business/wf-group-admission.md)。
- 改公共导出名：`src/octop_gateway/__init__.py:16-46` 与 `:48-96` 成对修改，避免 `__all__` 出现悬空导出（见 [`../operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md) §3）。
- 改通道 kind 集合：`src/octop_gateway/channels/__init__.py:12-25`、`:28-46`、`:52-65` 三张表与 parity 测试同步，见 [`../architecture/channel-adapters.md`](../architecture/channel-adapters.md)。
- 必跑：`pytest tests/test_models.py tests/test_group_context.py tests/test_channel_registration.py` 与 `make lint typecheck`。

命名锁定后，字段级精度与读写归属见 [`business/domain-models/index.md`](../business/domain-models/index.md)，接口全量清单见 [`contracts/api-reference.md`](../contracts/api-reference.md)。
