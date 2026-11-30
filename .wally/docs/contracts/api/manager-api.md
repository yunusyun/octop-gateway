---
kind: api-contract
scope: manager-api
status: draft
origin: generated
source_paths: [src/octop_gateway/manager.py, src/octop_gateway/channel.py, docs/inbound-admission.md]
symbols: [ChannelManager, start, stop, set_constraints, set_pre_lock_handler, set_inbound_handler, enqueue, push_text, push_content, push_to_all, run_in_session, add_channel, remove_channel, probe_channel, get_channel, channel_ids, list_subjects, list_all_users, add_feishu_channel, add_whatsapp_channel]
upstream: [contracts/api-reference.md, architecture/manager-workers.md]
downstream: [contracts/error-codes.md, business/wf-proactive-push.md]
---

# 入向接口契约：`ChannelManager` 全部公共方法（Group 1/3）

本页逐接口展开 `src/octop_gateway/manager.py` 的全部公共方法入参/出参与错误分支，不省略任何便捷注册方法。其余分组见 [`../api-reference.md`](../api-reference.md)：适配器契约 [`channel-api.md`](channel-api.md)、模型与注册扩展点 [`models-and-registration.md`](models-and-registration.md)。

## 1. 公共协议约定

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 协议形态 | 纯 Python `asyncio`，无 HTTP 包络 | `pyproject.toml:11` |
| 配置覆盖优先级 | 单次 `add_channel` 显式参数 > `ChannelManager(constraints=...)` 全局覆盖 > 通道 `_default_constraints` > 代码默认值 | `src/octop_gateway/manager.py:117`、`:175-177`、`:249-273` |
| 凭据校验 | `ChannelConfig.missing_credentials()` 由 `probe_channel` 前置触发 | `src/octop_gateway/channel.py:182-193`、`src/octop_gateway/manager.py:602-657` |
| 响应包络 | 方法直接返回 Python 对象 / `str` / `None`，无统一 JSON 包络 | `src/octop_gateway/manager.py:395-548` |
| 线程安全 | `enqueue` 用 `loop.call_soon_threadsafe`，SDK 回调线程可直调 | `src/octop_gateway/manager.py:275-295` |

## 2. 生命周期与配置接口

### `ChannelManager.__init__(...)`（`src/octop_gateway/manager.py:100-137`）

| 位置 | 字段名 | 类型 | 必填 | 默认值 | 含义与透传去向 |
|---|---|---|---|---|---|
| kw | `channels` | `dict[str, BaseChannel] \| None` | 否 | `None` | 预注入适配器，存入 `_channels`（`:113`） |
| kw | `workers_per_channel` | `int` | 否 | `4` | `_workers_per_channel`（`:114`） |
| kw | `queue_maxsize` | `int` | 否 | `1000` | `_queue_maxsize`（`:115`），`start()` 用于 `asyncio.Queue(maxsize=...)`（`:182`） |
| kw | `media_backend` | `MediaBackend \| None` | 否 | `None` | `_media_backend`（`:116`）；`start()` 回退 `FileSystemMediaBackend("/")`（`:168-169`） |
| kw | `constraints` | `dict[str, Any] \| None` | 否 | `None` | `_global_constraints`（`:117`），`_apply_constraints` 只应用已知字段（`:264-273`） |
| kw | `processor` | `MessageProcessor \| None` | 否 | `None` | `_default_processor`（`:118`） |
| kw | `on_pre_lock` | `PreLockHandler \| None` | 否 | `None` | 锁前钩子，见 `docs/inbound-admission.md:3-12` |
| kw | `control_message_predicate` | `MessagePredicate \| None` | 否 | `None` | 控制消息不参与批处理（`:800`） |
| kw | `interrupt_message_predicate` | `MessagePredicate \| None` | 否 | `None` | 命中即 `_run_interrupt` 绕过会话锁（`:309-316`） |
| kw | `inbound_handler` | `AdmissionHandler \| None` | 否 | `None` | 准入钩子，构造时同步 `_set_inbound_admission_enabled`（`:123-124`） |

- **出参**：`ChannelManager` 实例；**错误分支**：无构造期校验。

### `async start()` / `async stop()`（`:157-210` / `:212-243`）

| 方法 | 入参 | 出参 | 关键行为与错误分支 |
|---|---|---|---|
| `start()` | 无 | `None` | 幂等：`if self._running: return`（`:159-160`）；注入后端 → 建队列 → 逐通道 `start()`（单通道失败仅记日志，`:188-195`）→ 派生 `workers_per_channel` 个 worker（`:197-204`） |
| `stop()` | 无 | `None` | 幂等（`:214-215`）；取消 worker 与 interrupt 任务并 `gather(return_exceptions=True)`（`:219-230`）；逐通道 `stop()` best-effort（`:232-239`）；清空 `_queues`/`_session_locks`（`:241-242`） |

### `set_constraints(**kwargs)` / `set_pre_lock_handler(...)` / `set_inbound_handler(...)`（`:249-273` / `:139-141` / `:143-151`）

| 方法 | 入参 | 出参 | 关键行为与错误分支 |
|---|---|---|---|
| `set_constraints(**kwargs)` | 任意 `ChannelConstraints` 字段名 | `None` | `_apply_constraints` 用 `hasattr` 过滤未知键（`:264-273`）；作用于所有已注册通道 |
| `set_pre_lock_handler(handler)` | `PreLockHandler \| None` | `None` | 直接替换 `_on_pre_lock`（`:141`） |
| `set_inbound_handler(handler)` | `AdmissionHandler \| None` | `None` | 替换 `_inbound_handler` 并逐通道 `_set_inbound_admission_enabled(handler is not None)`（`:149-151`）；`True` 认领、`False` 保留原生路由 |

## 3. 入站投递、推送与会话互斥接口

| 方法 | 精确签名（`路径:行号`） | 入参 | 出参 | 错误分支 |
|---|---|---|---|---|
| `enqueue` | `enqueue(channel_id, payload)`（`src/octop_gateway/manager.py:275-295`） | `channel_id: str`、`payload: Any` | `None` | 队列不存在记 warning 丢弃（`:281-284`）；`QueueFull` 记 error 丢弃（`:293-295`） |
| `push_text` | `push_text(channel_id, subject, text)`（`:343-353`） | `channel_id`、`ChannelSubject`、`text` | `None` | 通道不存在抛 `ValueError("Channel not found: <id>")`（`:350-352`） |
| `push_content` | `push_content(channel_id, subject, parts)`（`:355-365`） | `parts: list[ContentPart]` | `None` | 同上（`:362-364`） |
| `push_to_all` | `push_to_all(channel_id, text)`（`:897-911`） | `channel_id`、`text` | `None` | 遍历 `list_subjects(channel_id)` 逐个推送 |
| `run_in_session` | `run_in_session(channel_id, session_key, operation)`（`:367-385`） | `operation: Callable[[], Awaitable[T]]` | `T` | `channel_id` 不存在（`:379-380`）或 `session_key.strip()` 为空（`:381-383`）抛 `ValueError` |

## 4. 通道管理与 12 个便捷注册方法

| 方法 | 精确签名（`路径:行号`） | 入参 | 出参 | 错误分支 |
|---|---|---|---|---|
| `get_channel` | `get_channel(channel_id)`（`:391-393`） | `str` | `BaseChannel \| None` | 无 |
| `channel_ids` | `channel_ids()`（`:729-735`） | 无 | `list[str]` | 无 |
| `list_subjects` | `list_subjects(channel_id)`（`:886-891`） | `str` | `list[Any]` | 无 |
| `list_all_users` | `list_all_users()`（`:893-895`） | 无 | `dict[str, list[Any]]` | 无 |
| `add_channel` | `add_channel(kind \| channel, config, ...)`（`:395-548`） | `BaseChannel` 或 kind + Config、`channel_id`、`processor`、`constraints` | `str`（channel_id） | 凭据缺失抛 `ChannelCredentialsError`；`_register_channel` 生成 `uuid4().hex`（`:659-707`） |
| `remove_channel` | `remove_channel(channel_id)`（`:709-727`） | `str` | `None` | 停止并移除通道、队列、worker |
| `probe_channel` | `probe_channel(...)`（`:602-657`） | 通道类 + Config | 探测结果 | 连通性失败由适配器抛错 |
| `add_feishu_channel` | `add_feishu_channel(config, ...)`（`:913-943`） | `FeishuConfig \| dict` | `str` | 凭据 `app_id`/`app_secret`（`src/octop_gateway/channels/feishu.py:114`） |
| `add_wecom_channel` | `add_wecom_channel(config, ...)`（`:944-972`） | `WeComConfig \| dict` | `str` | 凭据见 `src/octop_gateway/channels/wecom.py:49` |
| `add_qq_channel` | `add_qq_channel(config, ...)`（`:973-1001`） | `QQConfig \| dict` | `str` | 凭据见 `src/octop_gateway/channels/qq/channel.py:192` |
| `add_dingtalk_channel` | `add_dingtalk_channel(config, ...)`（`:1002-1030`） | `DingTalkConfig \| dict` | `str` | 凭据见 `src/octop_gateway/channels/dingtalk.py:45` |
| `add_weixin_channel` | `add_weixin_channel(config, ...)`（`:1031-1059`） | `WeixinConfig \| dict` | `str` | 需至少一个 account（`src/octop_gateway/channels/weixin/channel.py:101`） |
| `add_yuanbao_channel` | `add_yuanbao_channel(config, ...)`（`:1060-1092`） | `YuanbaoConfig \| dict` | `str` | 凭据见 `src/octop_gateway/channels/yuanbao/config.py:28` |
| `add_xiaoyi_channel` | `add_xiaoyi_channel(config, ...)`（`:1093-1102`） | `XiaoyiConfig \| dict` | `str` | 凭据 `ak`/`sk`/`agent_id`（`src/octop_gateway/channels/xiaoyi/channel.py:60`） |
| `add_mqtt_channel` | `add_mqtt_channel(config, ...)`（`:1103-1112`） | `MQTTConfig \| dict` | `str` | 见 `src/octop_gateway/channels/mqtt.py:26` |
| `add_telegram_channel` | `add_telegram_channel(config, ...)`（`:1113-1122`） | `TelegramConfig \| dict` | `str` | 凭据 `bot_token`（`src/octop_gateway/channels/telegram/channel.py:58`） |
| `add_discord_channel` | `add_discord_channel(config, ...)`（`:1123-1132`） | `DiscordConfig \| dict` | `str` | 凭据 `bot_token`（`src/octop_gateway/channels/discord.py:38`） |
| `add_slack_channel` | `add_slack_channel(config, ...)`（`:1133-1142`） | `SlackConfig \| dict` | `str` | 凭据见 `src/octop_gateway/channels/slack.py:128` |
| `add_whatsapp_channel` | `add_whatsapp_channel(config, ...)`（`:1143-1151`） | `WhatsAppConfig \| dict` | `str` | 凭据见 `src/octop_gateway/channels/whatsapp.py:153` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增 `add_<kind>_channel` 必须同步 `TYPE_CHECKING` Config 导入块（`src/octop_gateway/manager.py:15-27`）、`_config_class_for`（`:47-74`）、[`../api-reference.md`](../api-reference.md) 路由总表与 `tests/test_manager.py`。
- 改 `enqueue` 线程重入：`src/octop_gateway/manager.py:286-295` 的 `call_soon_threadsafe` 是 SDK 回调线程唯一合法入队路径，见 [`../../overview/callchain-panorama.md`](../../overview/callchain-panorama.md)。
- 改 `set_inbound_handler`：与 `docs/inbound-admission.md:3-12` 及 `BaseChannel._set_inbound_admission_enabled`（`src/octop_gateway/channel.py:373-378`）联动。
- 改 `push_*` 错误语义：`ValueError("Channel not found: ...")`（`:351-352`）被 [`../error-codes.md`](../error-codes.md) 收录，改动需同步。
- 必跑：`pytest tests/test_manager.py tests/test_channel_config.py tests/test_channel_registration.py`。

分组总表见 [`../api-reference.md`](../api-reference.md)，适配器契约见 [`channel-api.md`](channel-api.md)。
