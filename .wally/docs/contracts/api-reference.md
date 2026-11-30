---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [src/octop_gateway/__init__.py, src/octop_gateway/manager.py, src/octop_gateway/channel.py, src/octop_gateway/channels/__init__.py]
symbols: [__all__, ChannelManager, BaseChannel, MessageProcessor, register_channel_kind, registered_channel_kinds, SUPPORTED_CHANNEL_KINDS]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 入向接口契约全集（公共 SDK / 扩展点参考）

本仓是 Python 库，**没有 HTTP/REST 路由、RPC Service、MCP Tool 或 CLI 子命令**；对外的「入向接口」是 `octop_gateway.__all__` 公共导出面、`ChannelManager` 公共方法、`BaseChannel` 抽象契约、注册中心扩展点与 12 个 `add_*_channel` 便捷方法。本页保留公共协议约定 + 全量接口路由总表；因接口总数 `> 20`，逐接口参数字典按业务组拆至 [`api/manager-api.md`](api/manager-api.md)、[`api/channel-api.md`](api/channel-api.md)、[`api/models-and-registration.md`](api/models-and-registration.md)，全部接口均逐条展开，不做任何省略。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 协议形态 | 纯 Python `asyncio` 库，宿主以 `import` 方式调用；Python `>=3.12` | `pyproject.toml:11`、`README.md:46` |
| 公共导出 | `octop_gateway.__all__` 共 49 个名字，覆盖模型、通道、约束、群策略、媒体、工具 | `src/octop_gateway/__init__.py:48-96` |
| 顶层再导出 | `__init__.py` 从 8 个核心模块 + 3 个平台模块汇总符号 | `src/octop_gateway/__init__.py:16-46` |
| 处理器契约 | `MessageProcessor = Callable[[InboundMessage], AsyncIterator[MessageEvent]]`，由宿主注入 `ChannelManager` | `src/octop_gateway/channel.py:65-66` |
| 配置契约 | 所有平台 Config 继承 `ChannelConfig`，`from_dict` 容错未知键、`field_aliases` 兼容旧键 | `src/octop_gateway/channel.py:97-200` |
| 凭据校验 | `missing_credentials()` 依据 `required_credentials` 返回缺失字段，构造期抛 `ChannelCredentialsError` | `src/octop_gateway/channel.py:182-193`、`:203-213` |
| 响应包络 | 无 HTTP 包络；处理器产出 `MessageEvent` 流，由 `BaseChannel._deliver_event` 投递 | `src/octop_gateway/channel.py:1236-1287` |
| 平台 kind 快照 | `SUPPORTED_CHANNEL_KINDS = frozenset(_CHANNEL_MAP)` 共 12 个 | `src/octop_gateway/channels/__init__.py:50` |
| 注册中心 | `BUILTIN_CHANNELS` 为 `_LazyBuiltinDict`，导入时按需装载 SDK | `src/octop_gateway/channels/__init__.py:78-132` |

## 2. 全量入向接口路由总表（Master Inbound Inventory）

| 分组 | 协议 / 形式 | 精确接口 / 符号 | 鉴权级别 | 执行模式 | Handler 符号与源码锚点 | 专页 |
|---|---|---|---|---|---|---|
| 管理器生命周期 | `async def` | `ChannelManager.start()` | 宿主调用 | 异步 | `src/octop_gateway/manager.py:157` | [`api/manager-api.md`](api/manager-api.md) |
| 管理器生命周期 | `async def` | `ChannelManager.stop()` | 宿主调用 | 异步 | `src/octop_gateway/manager.py:212` | [`api/manager-api.md`](api/manager-api.md) |
| 管理器配置 | `def` | `ChannelManager.__init__(...)`（11 参数） | 宿主调用 | 同步 | `src/octop_gateway/manager.py:100-137` | [`api/manager-api.md`](api/manager-api.md) |
| 管理器配置 | `def` | `set_constraints(**kwargs)` / `set_pre_lock_handler(...)` / `set_inbound_handler(...)` | 宿主调用 | 同步 | `src/octop_gateway/manager.py:139-151`、`:249` | [`api/manager-api.md`](api/manager-api.md) |
| 入站投递 | `def`（线程安全） | `enqueue(channel_id, payload)` | 平台 SDK 回调 | 同步→事件循环 | `src/octop_gateway/manager.py:275-295` | [`api/manager-api.md`](api/manager-api.md) |
| 主动推送 | `async def` | `push_text` / `push_content` / `push_to_all` | 宿主调用 | 异步 | `src/octop_gateway/manager.py:343-365`、`:897-911` | [`api/manager-api.md`](api/manager-api.md) |
| 会话互斥 | `async def` | `run_in_session(channel_id, session_key, operation)` | 宿主调用 | 异步 | `src/octop_gateway/manager.py:367-385` | [`api/manager-api.md`](api/manager-api.md) |
| 通道管理 | `async def` | `add_channel` / `remove_channel` / `probe_channel` | 宿主调用 | 异步 | `src/octop_gateway/manager.py:395`、`:602`、`:709` | [`api/manager-api.md`](api/manager-api.md) |
| 通道管理 | `def` | `get_channel` / `channel_ids` / `list_subjects` / `list_all_users` | 宿主调用 | 同步 | `src/octop_gateway/manager.py:391`、`:729`、`:886`、`:893` | [`api/manager-api.md`](api/manager-api.md) |
| 便捷注册 1 | `async def` | `add_feishu_channel` / `add_wecom_channel` / `add_qq_channel` | 宿主调用 | 异步 | `src/octop_gateway/manager.py:913`、`:944`、`:973` | [`api/manager-api.md`](api/manager-api.md) |
| 便捷注册 2 | `async def` | `add_dingtalk_channel` / `add_weixin_channel` / `add_yuanbao_channel` | 宿主调用 | 异步 | `src/octop_gateway/manager.py:1002`、`:1031`、`:1060` | [`api/manager-api.md`](api/manager-api.md) |
| 便捷注册 3 | `async def` | `add_xiaoyi_channel` / `add_mqtt_channel` / `add_telegram_channel` | 宿主调用 | 异步 | `src/octop_gateway/manager.py:1093`、`:1103`、`:1113` | [`api/manager-api.md`](api/manager-api.md) |
| 便捷注册 4 | `async def` | `add_discord_channel` / `add_slack_channel` / `add_whatsapp_channel` | 宿主调用 | 异步 | `src/octop_gateway/manager.py:1123`、`:1133`、`:1143` | [`api/manager-api.md`](api/manager-api.md) |
| 共享模板 | `async def` | `BaseChannel.handle_inbound(raw_payload)` | 适配器/Manager | 异步 | `src/octop_gateway/channel.py:843-862` | [`api/channel-api.md`](api/channel-api.md) |
| 共享模板 | `async def` | `dispatch_inbound(raw, *, force_activation, receipt)` | 宿主准入 | 异步 | `src/octop_gateway/channel.py:864-876` | [`api/channel-api.md`](api/channel-api.md) |
| 回复入口 | `async def` | `reply_text` / `reply_content` / `reply_media` | 内部/宿主 | 异步 | `src/octop_gateway/channel.py:447-479` | [`api/channel-api.md`](api/channel-api.md) |
| 推送入口 | `async def` | `push_text` / `push_message` / `resolve_push_subject` | 宿主 | 异步/同步 | `src/octop_gateway/channel.py:483-534` | [`api/channel-api.md`](api/channel-api.md) |
| 适配器抽象 1 | `@abstractmethod` | `start` / `stop` / `parse_inbound` | 子类实现 | 异步/同步 | `src/octop_gateway/channel.py:401`、`:405`、`:575` | [`api/channel-api.md`](api/channel-api.md) |
| 适配器抽象 2 | `@abstractmethod` | `_send_text` / `_send_content` / `_send_media` | 子类实现 | 异步 | `src/octop_gateway/channel.py:538-567` | [`api/channel-api.md`](api/channel-api.md) |
| 适配器覆写钩子 | `def` | `_preprocess_inbound` / `_process_inbound` / `_enrich_push_metadata` / `get_debounce_key` / `should_batch_inbound` / `merge_inbound` | 子类实现 | 异步/同步 | `src/octop_gateway/channel.py:878`、`:948`、`:504`、`:1327-1360` | [`api/channel-api.md`](api/channel-api.md) |
| 配置与凭据 | `classmethod` / `def` | `ChannelConfig.from_dict` / `missing_credentials` | 宿主 | 同步 | `src/octop_gateway/channel.py:132-193` | [`api/models-and-registration.md`](api/models-and-registration.md) |
| 模型构造 | `classmethod`（10 个） | `MessageEvent.text/delta/typing/flush/thinking/thinking_delta/tool_start/tool_end/completed/error_event` | 宿主处理器 | 同步 | `src/octop_gateway/models.py:212-305` | [`api/models-and-registration.md`](api/models-and-registration.md) |
| 注册扩展点 | `def` | `register_channel_kind` / `unregister_channel_kind` / `registered_channel_kinds` | 宿主插件 | 同步 | `src/octop_gateway/channels/__init__.py:138-181` | [`api/models-and-registration.md`](api/models-and-registration.md) |
| 工具函数 | `def`（7 个） | `has_text` / `has_media` / `extract_text` / `extract_media` / `get_media_url` / `merge_messages` / `close_event_stream` | 内部/宿主 | 同步/异步 | `src/octop_gateway/utils.py:25-124` | [`api/models-and-registration.md`](api/models-and-registration.md) |
| 表格转换 | `def`（3 个） | `convert_markdown_tables` / `convert_tables_to_plain` / `has_gfm_table` | 内部/宿主 | 同步 | `src/octop_gateway/format_tables.py:80-129` | [`api/models-and-registration.md`](api/models-and-registration.md) |
| 公共导出 | `__all__`（49 名） | `BaseChannel`、`ChannelManager`、`InboundMessage`、`MessageEvent` 等 | 宿主 `import` | — | `src/octop_gateway/__init__.py:48-96` | [`api/models-and-registration.md`](api/models-and-registration.md) |

## 3. 逐接口入参/出参精确契约（Endpoint Schemas）

> 全量逐接口参数字典见分组专页，本页给出最高频的两个样例，保证「按序必读」链路的第一跳可用。

### `[构造] ChannelManager(processor=...)` — 创建编排器

- **入口与编排链**：`src/octop_gateway/manager.py:100-137` → `start()`（`:157-210`）→ `add_<kind>_channel(Config)`（`:913-1151`）（关联流程：[`business/wf-inbound-processing.md`](../business/wf-inbound-processing.md)）
- **入参字典 / Schema**：

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| kw | `processor` | `MessageProcessor \| None` | 否 | `None` | 默认处理器；`add_channel` 时可被覆盖 |
| kw | `channels` | `dict[str, BaseChannel] \| None` | 否 | `None` | 预注入适配器 |
| kw | `workers_per_channel` | `int` | 否 | `4` | 每通道 worker 数（`:114`） |
| kw | `queue_maxsize` | `int` | 否 | `1000` | 队列上限（`:115`） |
| kw | `media_backend` | `MediaBackend \| None` | 否 | `None`（启动时回退 `FileSystemMediaBackend("/")`） | 媒体存储 |
| kw | `constraints` | `dict[str, Any] \| None` | 否 | `None` | 全局约束覆盖 |
| kw | `inbound_handler` | `AdmissionHandler \| None` | 否 | `None` | 准入钩子，见 `docs/inbound-admission.md:3-12` |
| kw | `on_pre_lock` / `control_message_predicate` / `interrupt_message_predicate` | `Callable \| None` | 否 | `None` | 锁前钩子 / 控制消息 / 中断消息谓词 |

- **出参结构**：`ChannelManager` 实例；无返回值包络。
- **错误分支**：无构造期校验；`start()` 逐通道 `channel.start()` 失败仅记日志不阻断（`:188-195`）。

### `[async] manager.add_feishu_channel(config)` — 注册飞书通道

- **入口与编排链**：`src/octop_gateway/manager.py:913-943` → `_config_class_for`（`:47-74`）→ `_build_config`（`:589-600`）→ `probe_channel`（`:602-657`）→ `_register_channel`（`:659-707`）
- **入参字典 / Schema**：

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| 位置 | `config` | `FeishuConfig \| dict` | 是 | `required_credentials=("app_id","app_secret")`（`src/octop_gateway/channels/feishu.py:114`） | 凭据与 `channel_id`/`tenant_id`/`group_context` |
| kw | `channel_id` | `str \| None` | 否 | `None` → `uuid4().hex` | 稳定注册键 |
| kw | `processor` | `MessageProcessor \| None` | 否 | 回退 `manager._default_processor` | 单通道处理器覆盖 |

- **出参结构（成功）**：`str` 类型的 `channel_id`（`_register_channel` 返回）。
- **错误分支**：凭据缺失抛 `ChannelCredentialsError`（`src/octop_gateway/channel.py:203-213`）；`probe_channel` 连通性失败按适配器实现抛错。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增公共方法：同步 `src/octop_gateway/__init__.py:16-46` 的 import 与 `:48-96` 的 `__all__`，并在本页 §2 路由总表登记、在对应分组专页展开参数字典。
- 新增 `add_<kind>_channel`：同步 `src/octop_gateway/channels/__init__.py:12-25`（`_CHANNEL_MAP`）、`:52-65`（`_CLASS_NAMES`）、`:28-46`（`ChannelKind`）与 `src/octop_gateway/manager.py:15-27` 的 `TYPE_CHECKING` 导入块，见 [`../architecture/channel-adapters.md`](../architecture/channel-adapters.md) §5。
- 改 `ChannelConfig.from_dict`：`src/octop_gateway/channel.py:132-180` 的 `field_aliases` 兼容旧键与未知键忽略语义联动 `tests/test_channel_config.py`。
- 改处理器契约：`MessageProcessor`（`src/octop_gateway/channel.py:65-66`）联动 `tests/conftest.py:10-18` 与全部 `examples/*_bot.py`。
- 必跑：`pytest tests/test_manager.py tests/test_channel.py tests/test_channel_config.py tests/test_channel_registration.py` 与 `make lint typecheck`。

全量逐接口契约见 [`api/manager-api.md`](api/manager-api.md)、[`api/channel-api.md`](api/channel-api.md)、[`api/models-and-registration.md`](api/models-and-registration.md)；错误字面量见 [`error-codes.md`](error-codes.md)，配置键见 [`configuration.md`](configuration.md)。
