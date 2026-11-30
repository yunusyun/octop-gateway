---
kind: api-contract
scope: models-and-registration-api
status: draft
origin: generated
source_paths: [src/octop_gateway/models.py, src/octop_gateway/utils.py, src/octop_gateway/format_tables.py, src/octop_gateway/channels/__init__.py, src/octop_gateway/__init__.py, src/octop_gateway/channel.py]
symbols: [MessageEvent, ChannelConfig, register_channel_kind, unregister_channel_kind, registered_channel_kinds, merge_messages, convert_markdown_tables, __all__]
upstream: [contracts/api-reference.md, overview/glossary.md]
downstream: [contracts/error-codes.md, architecture/channel-adapters.md]
---

# 入向接口契约：模型构造、工具函数、注册扩展点与公共导出（Group 3/3）

本页逐接口展开 `MessageEvent` 的 10 个构造类方法、`ChannelConfig` 配置契约、7 个工具函数、3 个表格转换函数、注册中心 3 个扩展点与 `__all__` 公共导出面。其余分组见 [`../api-reference.md`](../api-reference.md)：管理器方法 [`manager-api.md`](manager-api.md)、适配器契约 [`channel-api.md`](channel-api.md)。

## 1. 公共协议约定

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 模型框架 | Pydantic v2 `BaseModel`，判别联合 `Field(discriminator="type")` | `src/octop_gateway/models.py:14`、`:116-119` |
| 配置框架 | `@dataclass` + `from_dict` 容错解析 | `src/octop_gateway/channel.py:97-200` |
| 注册中心 | `_LazyBuiltinDict` 按需 `importlib.import_module`，导入 `octop_gateway` 不拖入 SDK | `src/octop_gateway/channels/__init__.py:78-132` |
| 公共导出 | `__all__` 49 个名字 | `src/octop_gateway/__init__.py:48-96` |
| 响应包络 | 直接返回 Python 对象，无 HTTP 包络 | `src/octop_gateway/utils.py:53-124` |

## 2. `MessageEvent` 十个构造类方法（全量）

| 方法 | 精确签名 | 入参 | 产出 `type` | 写入字段 | 定义锚点 |
|---|---|---|---|---|---|
| `text` | `text(text, **kwargs)` | `str`、任意额外字段 | `MESSAGE` | `content=[TextContent(text=text)]` | `src/octop_gateway/models.py:213-219` |
| `delta` | `delta(text, **kwargs)` | `str` | `DELTA` | 同上，累积至 `COMPLETED` | `:222-233` |
| `typing` | `typing()` | 无 | `TYPING` | 无 content | `:236-238` |
| `flush` | `flush()` | 无 | `FLUSH` | 冲刷累积缓冲为一条消息 | `:241-253` |
| `thinking` | `thinking(text, **kwargs)` | `str` | `THINKING` | `content=[TextContent(...)]` | `:256-267` |
| `thinking_delta` | `thinking_delta(text, **kwargs)` | `str` | `THINKING_DELTA` | 同上，单独累积 | `:269-279` |
| `tool_start` | `tool_start(tool_name, **kwargs)` | `str` | `TOOL_START` | `metadata={"tool_name": ..., **kwargs}` | `:282-287` |
| `tool_end` | `tool_end(tool_name, **kwargs)` | `str` | `TOOL_END` | 同上 | `:290-295` |
| `completed` | `completed()` | 无 | `COMPLETED` | 结束流 | `:298-300` |
| `error_event` | `error_event(message)` | `str` | `ERROR` | `error=message` | `:303-305` |

## 3. `ChannelConfig` 配置契约（全量字段）

| 字段 / 方法 | 精确签名（`路径:行号`） | 入参 | 出参 | 关键行为与错误分支 |
|---|---|---|---|---|
| `channel_id` | `src/octop_gateway/channel.py:125` | — | `str \| None` | `None` 时 manager 生成 `uuid4().hex`（`:116-118` 契约注释） |
| `tenant_id` | `:126` | — | `str \| None` | 多租户隔离 |
| `show_thinking` / `show_tool_hints` | `:127-128` | — | `bool`（`False` / `True`） | 经 `apply_config_display_flags` 覆盖 `ChannelConstraints`（`src/octop_gateway/constraints.py:113-120`） |
| `group_context` | `:129` | — | `GroupContextConfig` | `from_dict` 内解析（`:166-176`） |
| `plugin_group_settings` | `:130` | — | `dict[str, bool]` | `_plugin_group_settings` 从非策略字段提取布尔插件开关（`:56-62`） |
| `from_dict` | `from_dict(data)`（`:132-180`） | `dict[str, Any]` | `Self` | 字符串 strip → 未知键忽略 → `group_context` dict 解析 → `field_aliases` 旧键映射（`:177-179`） |
| `missing_credentials` | `missing_credentials()`（`:182-193`） | 无 | `list[str]` | 依据 `required_credentials` 返回空值字段名 |
| `field_aliases` / `required_credentials` | `:199-200` | — | `dict` / `tuple` | 类属性（非 dataclass 字段），由各平台 Config 覆写 |

## 4. 工具函数与表格转换（全量）

| 函数 | 精确签名（`路径:行号`） | 入参 | 出参 | 关键行为与错误分支 |
|---|---|---|---|---|
| `has_text` | `src/octop_gateway/utils.py:53-55` | `list[ContentPart]` | `bool` | 存在非空 `TextContent.text` |
| `has_media` | `:58-60` | `list[ContentPart]` | `bool` | 存在 `_MEDIA_TYPES`（`:45`）成员 |
| `extract_text` | `:63-69` | `list[ContentPart]` | `str` | `\n`.join 所有文本 |
| `extract_media` | `:72-74` | `list[ContentPart]` | `list[ContentPart]` | 非文本 part 列表 |
| `get_media_url` | `:77-81` | `ContentPart` | `str \| None` | 文本返回 `None` |
| `merge_messages` | `:89-124` | `list[InboundMessage]` | `InboundMessage` | 空列表抛 `ValueError("Cannot merge empty message list")`（`:95-96`）；`allowed_tools` 取交集（`:103-109`） |
| `close_event_stream` | `:25-42` | `AsyncIterator` | `None` | `asyncio.timeout(5.0)` 包裹 `aclose()`，超时记 warning |
| `Debouncer` | `:132-188` | `delay`、`callback` | 实例 | `add`/`flush`/`flush_all`/`pending_keys`；回调异常按 key 隔离（`:175-177`） |
| `convert_markdown_tables` | `src/octop_gateway/format_tables.py:80-119` | `text`、`renderer` | `str` | 代码围栏内表格原样保留；规则不满足时原样返回 |
| `convert_tables_to_plain` | `:122-124` | `text` | `str` | 调 `convert_markdown_tables(text, renderer=_render_plain)` |
| `has_gfm_table` | `:127-129` | `text` | `bool` | `convert_markdown_tables(text, renderer=lambda rows: "") != text` |

## 5. 注册扩展点与公共导出（全量）

| 接口 | 精确签名（`路径:行号`） | 入参 | 出参 | 错误分支 |
|---|---|---|---|---|
| `register_channel_kind` | `src/octop_gateway/channels/__init__.py:143-164` | `kind: str`、`channel_cls: type[BaseChannel]`、`plugin_id: str` | `None` | `plugin_id` 空（`:153-154`）或 kind 空（`:155-156`）抛 `ValueError`；内置 kind 不可覆盖（`:157-158`）；非 `BaseChannel` 子类抛 `TypeError`（`:159-160`）；其他 owner 抛 `ValueError`（`:161-162`） |
| `unregister_channel_kind` | `:167-181` | `kind`、`plugin_id` | `bool` | `plugin_id` 空或内置 kind 抛 `ValueError`；未注册返回 `False`；owner 不匹配抛 `ValueError` |
| `registered_channel_kinds` | `:138-140` | 无 | `frozenset[str]` | 返回 `frozenset(_CHANNEL_MAP) | frozenset(_PLUGIN_OWNERS)` |
| `SUPPORTED_CHANNEL_KINDS` | `:50` | — | `frozenset[str]` | 内置兼容快照，不含插件 |
| `__all__` | `src/octop_gateway/__init__.py:48-96` | — | `list[str]` | 49 个名字；其中 `DASHBOARD_CHANNEL_ID`（`:49`）与 `DashboardChannel`（`:62`）**未在本文件 import**，属存量悬空导出，见 [`../../operations/pitfalls-and-adr.md`](../../operations/pitfalls-and-adr.md) |

## 6. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增 `MessageEvent` 构造类方法：同步 `MessageEventType`（`src/octop_gateway/models.py:127-139`）、`_process_inbound` 分派（`src/octop_gateway/channel.py:996-1065`）与 `_deliver_event`（`:1236-1287`）。
- 改 `ChannelConfig.from_dict`：`field_aliases`（`:199`）与 `plugin_group_settings`（`:170-176`）联动，新增旧键兼容需回归 `tests/test_channel_config.py`。
- 改 `merge_messages`：`allowed_tools` 交集语义（`:103-109`）是群工具保护的一部分，改为并集会放大权限，见 [`../../business/wf-group-admission.md`](../../business/wf-group-admission.md)。
- 改注册扩展点：`_PLUGIN_OWNERS`（`:135`）与 `BUILTIN_CHANNELS`（`:132`）成对修改；`README.md:365-374` 要求宿主替换注册前先 `stop()` 受影响实例。
- 新增公共符号：`src/octop_gateway/__init__.py:16-46` 补 import 并在 `:48-96` 的 `__all__` 登记。
- 必跑：`pytest tests/test_models.py tests/test_utils.py tests/test_format_tables.py tests/test_channel_registration.py tests/test_channel_config.py`。

分组总表见 [`../api-reference.md`](../api-reference.md)，管理器方法见 [`manager-api.md`](manager-api.md)，适配器契约见 [`channel-api.md`](channel-api.md)。
