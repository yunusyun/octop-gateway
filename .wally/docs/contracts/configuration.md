---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/feishu_dedup.py, src/octop_gateway/constraints.py, src/octop_gateway/group_context.py, src/octop_gateway/channel.py, .env.example, pyproject.toml]
symbols: [resolve_dedup_db_path, max_message_age_seconds, ChannelConstraints, GroupContextConfig, ChannelConfig, EPHEMERAL_PUSH_META]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md, business/domain-models/group-policy.md]
---

# 配置项、环境变量与动态开关全集

本页 100% 扫描库源码 `os.environ`/`getenv` 读取点，并登记 `.env.example` 中仅被 `examples/` 消费的示例环境变量、运行时策略开关与凭据安全规则。**诚实边界**：库源码自身只读取 2 个 `OCTOP_FEISHU_*` 环境变量，其余平台凭据由宿主通过 `ChannelConfig` 字段传入，不直接读环境变量。运行期目录契约见 [`../operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md)。

## 1. 配置覆盖优先级链

`单次 add_channel / push_* 显式参数` > `ChannelManager(constraints=...)` 全局覆盖（`src/octop_gateway/manager.py:117`、`:175-177`、`:249-273`）> `实例/持久化配置（ChannelConfig / GroupContextConfig）` > `代码硬编码默认值`（解析入口：`src/octop_gateway/channel.py:132-180`）。`ChannelConfig.from_dict` 对未知键静默忽略、字符串自动 strip、`field_aliases` 兼容旧键（`:161-179`）。

## 2. 进程环境变量全集（100% 扫描库源码 `getenv` / `environ`）

| 环境变量名 | 类型 | 代码默认值 | 必填 | 控制行为与边界影响 | 读取锚点（`路径:行号`） |
|---|---|---|---|---|---|
| `OCTOP_FEISHU_DEDUP_DB` | `str`（路径） | `""`（空则仅内存去重） | 否 | 飞书消息 ID 持久化 SQLite 文件路径；`config.dedup_db_path` 优先于此值 | `src/octop_gateway/channels/feishu_dedup.py:28-35` |
| `OCTOP_FEISHU_MAX_MSG_AGE_SECONDS` | `float` | `180.0` | 否 | 飞书陈旧事件年龄门禁；`0` 关闭、负值或非法值回退默认；`>=0` 生效 | `src/octop_gateway/channels/feishu_dedup.py:38-52` |

> 全库 `src/` 中 `os.environ`/`getenv` 读取点仅上述 2 处（已用 `grep` 对账）。`.env.example` 与 `examples/` 中的环境变量**不入库源码**，由宿主示例程序读取后构造 Config；下表记录以免 Agent 误以为库会自动读取。

| 示例环境变量（仅被 `examples/` 消费） | 消费位置（`路径:行号`） | 说明 |
|---|---|---|
| `OPENAI_API_KEY` / `OPENAI_BASE_URL` / `OPENAI_MODEL_NAME` | `examples/backends/octop_harness.py:142-144` | Agent 运行时示例后端 |
| `HARNESS_AGENT_ROOT` | `examples/backends/octop_harness.py:139` | 示例后端根目录 |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_HTTP_PROXY` / `TELEGRAM_SHOW_TYPING` / `TELEGRAM_SHOW_THINKING` / `TELEGRAM_SHOW_TOOL_HINTS` | `examples/telegram_bot.py:30-34` | Telegram 示例 |
| `FEISHU_APP_ID` / `FEISHU_APP_SECRET` | `examples/advanced/feishu_advanced.py:39-40` | 飞书示例 |
| `QQ_APP_ID` / `QQ_TOKEN` / `QQ_SECRET` | `examples/advanced/qq_advanced.py:39-41`、`examples/advanced/push_scheduler.py:28-30` | QQ 示例与推送计划器 |
| `DINGTALK_APP_KEY` / `DINGTALK_APP_SECRET` / `WECOM_BOT_ID` / `WECOM_SECRET` | `examples/all_channels.py:38-39`、`examples/wecom_bot.py:35` | 钉钉/企微示例 |
| `WEIXIN_ACCOUNT_ID` / `WEIXIN_TOKEN` / `WEIXIN_BASE_URL` | `examples/weixin_bot.py:38-40` | iLink 示例 |
| `XIAOYI_AK` / `XIAOYI_SK` / `XIAOYI_AGENT_ID` / `XIAOYI_SHOW_THINKING` / `XIAOYI_SHOW_TOOL_HINTS` | `examples/xiaoyi_bot.py:30-34` | 小艺示例 |
| `MQTT_HOST` / `MQTT_PORT` / `MQTT_USERNAME` / `MQTT_PASSWORD` / `MQTT_SUBSCRIBE_TOPIC` / `MQTT_PUBLISH_TOPIC` / `MQTT_TLS_ENABLED` / `MQTT_TLS_CA_FILE` / `MQTT_SHOW_THINKING` / `MQTT_SHOW_TOOL_HINTS` | `examples/mqtt_bot.py:43`、`:61-70` | MQTT 示例 |
| `DISCORD_BOT_TOKEN` / `DISCORD_ALLOW_ALL_CHANNELS` / `DISCORD_ALLOWED_CHANNEL_IDS` / `DISCORD_ALLOWED_USER_IDS` / `DISCORD_HTTP_PROXY` / `DISCORD_HTTP_PROXY_AUTH` | `examples/discord_bot.py:20-25` | Discord 示例 |
| `WHATSAPP_PROVIDER` / `WHATSAPP_ACCESS_TOKEN` / `WHATSAPP_PHONE_NUMBER_ID` / `WHATSAPP_VERIFY_TOKEN` / `WHATSAPP_APP_SECRET` / `WHATSAPP_BRIDGE_URL` / `WHATSAPP_BRIDGE_API_KEY` / `WHATSAPP_SESSION_NAME` | `examples/whatsapp_bot.py:19-28` | WhatsApp 三模式示例 |

模板文件 `.env.example:1-55` 按平台分组列出上述键；`.gitignore` 明确忽略 `.env` 与 `.env.*`（保留 `.env.example`）。

## 3. 动态运行时 / 单实例策略开关表

| 所属配置域（存储位置） | 配置键（Key） | 类型 | 默认值 | 允许取值范围 | 生效时机与副作用 | 读写校验锚点（`路径:行号`） |
|---|---|---|---|---|---|---|
| `ChannelConstraints`（`src/octop_gateway/constraints.py:28-95`） | `reply_timeout` | `float` | `0.0` | `>=0`，`0` 关闭 | `>0` 时启动 `ReplyTimeoutGuard`，`timeout*0.8` 触发占位符 | `:44`、`:229` |
| 同上 | `send_rate_limit` | `tuple[int, float] \| None` | `None` | `(max_calls, window_seconds)` | 构造 `RateLimiter`，`acquire()` 阻塞等待 | `:47`、`:128-177` |
| 同上 | `typing_keepalive_interval` | `float` | `0.0` | `>=0`，`0` 关闭 | `>0` 启动 `TypingKeepalive` 后台任务 | `:50`、`:260-282` |
| 同上 | `timeout_strategy` | `str` | `"none"` | `"placeholder"` / `"none"` | 超时时是否发 `placeholder_text` | `:59`、`:975-976` |
| 同上 | `tool_hint_throttle` / `show_tool_hints` / `show_thinking` | `float`/`bool`/`bool` | `6.0` / `True` / `False` | — | 工具提示节流与思考展示；`apply_config_display_flags` 从 Config 覆盖（`:113-120`） | `:72-88` |
| 同上 | `placeholder_texts` / `thinking_template` / `tool_hint_template` / `tool_end_template` | `list[str]`/`str` | 见 `:63-88` | 可自定义 | `placeholder_text` 随机选一条（`:90-95`） | `:63-95` |
| `ChannelConfig`（`src/octop_gateway/channel.py:125-130`） | `show_thinking` / `show_tool_hints` | `bool` | `False` / `True` | `true\|false` | 经 `apply_config_display_flags` 下发到约束 | `:127-128`、`src/octop_gateway/constraints.py:113-120` |
| `ChannelConfig` | `channel_id` / `tenant_id` | `str \| None` | `None` | — | `channel_id` 空时 manager 生成 `uuid4().hex` | `:125-126`、`:116-118` 契约注释 |
| `GroupContextConfig`（`src/octop_gateway/group_context.py:128-138`） | `enabled` | `bool` | `False` | `true\|false` | 关闭时 `group_context=None`，但 owner 保护仍生效 | `:128`、`:322-324` |
| 同上 | `visibility` | `str` | `auto` | `auto`/`all`/`mention_recent`/`mention_only` | 决定平台可见性判定 | `:129`、`:79-85` |
| 同上 | `activation` | `str` | `mention` | `mention`/`always` | `always` 仅在 `visibility=all` 生效，否则降级 | `:130`、`:378-384` |
| 同上 | `history` | `str` | `recent` | `recent`/`none` | 是否附加被动群聊 | `:131`、`:95-99` |
| 同上 | `history_limit` / `history_ttl_seconds` | `int`/`float` | `10` / `300.0` | `>=0` | 缓冲条数与 TTL；解析时 `max(0, ...)` | `:132-133`、`:192-193` |
| 同上 | `clear_after_reply` | `bool` | `True` | `true\|false` | 成功回复后清空缓冲 | `:134`、`:391-398` |
| 同上 | `owner_commands_only` / `owner_tools_only` | `bool` | `True` / `False` | `true\|false` | 前者拒非 owner 内置命令，后者置 `allowed_tools=[]` | `:136`、`:138` |
| 同上 | `owner_ids` | `list[str]` | `[]` | 非空字符串列表 | 空列表拒绝全部内置群命令 | `:137`、`:73-76` |
| 同上 | `groups` | `dict[str, dict]` | `{}` | 支持 `"*"` 通配 | 按 `conversation_id` 覆盖策略 | `:135`、`:162-183` |
| `EPHEMERAL_PUSH_META`（`src/octop_gateway/push_routing.py:8-28`） | 17 个一次性元数据键 | `frozenset[str]` | 常量 | — | 主动推送前剥离 | `:50-54` |
| `WEIXIN_CONTEXT_TOKEN_KEY` / `..._MS_KEY`（`:46-47`） | `weixin_context_token` / `weixin_context_token_ms` | `str` 常量 | — | 持久键 | cron 从会话行读取，不被剥离 | `:44-47` |
| `DEDUP_TTL_SECONDS` / `_DEFAULT_MAX_MSG_AGE_SECONDS` | `src/octop_gateway/channels/feishu_dedup.py:17-18` | `int`/`float` | `86400` / `180.0` | — | 去重表 TTL 与陈旧事件门禁 | `:106-127`、`:38-52` |
| `ChannelManager`（`src/octop_gateway/manager.py:113-121`） | `workers_per_channel` / `queue_maxsize` / `media_backend` / `constraints` / `inbound_handler` | 各异 | `4` / `1000` / `None` / `{}` / `None` | — | 构造期一次性；`set_constraints` 可运行时改约束 | `:100-137`、`:249-273` |

## 4. 下游服务端点与凭据安全规则

| 下游目标 | 地址/模型配置来源 | 凭据存储与脱敏规则 | 未配置时的默认回退行为 | 源码锚点 |
|---|---|---|---|---|
| 飞书 / Lark | `FeishuConfig.domain`（`src/octop_gateway/channels/feishu.py:110`），`_api_base`/`_ws_domain`（`:172-196`） | `app_id`/`app_secret` 经 `_refresh_token` 换 `tenant_access_token`（`:248-278`）；日志只打 `app_id` 不打 secret | 域名缺省用飞书国内基址；鉴权失败抛 `RuntimeError` | `src/octop_gateway/channels/feishu.py:94-114` |
| 钉钉 | `DingTalkConfig` 的 `effective_robot_code`、`_API_BASE`/`_OAPI_BASE` | appKey/appSecret 换 token（`_get_auth_headers`） | `response_url` 存在则优先 webhook，否则 OpenAPI | `src/octop_gateway/channels/dingtalk.py:407-436` |
| QQ | `QQConfig.sandbox` 切换 `_API_BASE`/`_SANDBOX_API_BASE`（`qq/channel.py:159-160`、`:308`） | `QQBot <access_token>` 或 legacy `Bot <appId>.<token>`（`:1648-1656`） | token 401 触发 `_invalidate_access_token`（`:1663`） | `src/octop_gateway/channels/qq/channel.py:159-160` |
| 微信 iLink | `WEIXIN_BASE_URL`（示例默认 `https://ilinkai.weixin.qq.com`，`examples/weixin_bot.py:40`） | `_headers` 注入 `Bearer <token>`、`X-WECHAT-UIN`（`src/octop_gateway/channels/weixin/api.py:85-93`）；旧方案被服务端拒绝 | `ret`/`errcode` 非 0 抛 `WeixinAPIError` | `src/octop_gateway/channels/weixin/api.py:85-93` |
| Telegram / Slack / WhatsApp | PTB `bot_token` / `SlackConfig.bot_token` / `WhatsAppConfig.access_token` | Bearer / bridge key 注入 header；`sanitized_errors` 把 URL 与长 token 替换为 `[redacted URL]`/`[redacted token]`（`telegram/delivery.py:60-68`） | 见各下游契约页 | `src/octop_gateway/channels/telegram/delivery.py:60-68` |
| 元宝 | `DEFAULT_WS_URL` / `DEFAULT_API_DOMAIN`（`yuanbao/constants.py`） | `AuthBindReq` 的 `bot_id`/`source`/`token`（`src/octop_gateway/channels/yuanbao/protocol.py:146-181`），COS 凭据完整性校验（`src/octop_gateway/channels/yuanbao/channel.py:415`） | 凭据不完整抛 `RuntimeError("Yuanbao COS credentials are incomplete")` | `src/octop_gateway/channels/yuanbao/channel.py:415` |
| 通用 | `.env`（git-ignored，模板 `.env.example`） | `AGENTS.md:597-602` 要求密钥不明文落库、不回显、不写日志；`README.md:188` 说明复制模板 | 未配置凭据由 `missing_credentials()` 拦截并抛 `ChannelCredentialsError` | `src/octop_gateway/channel.py:182-213` |

安全约束：`pyproject.toml:123-131` 对第三方 SDK 启用 mypy `ignore_missing_imports`；`AGENTS.md:597-602` 与 `SECURITY.md` 规定密钥不明文落库、不回显、不写日志、SQL 参数化；飞书 `FeishuDedupStore` 的 SQL 全部使用 `?` 占位符（`src/octop_gateway/channels/feishu_dedup.py:110-121`）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增库级环境变量：必须在 `src/` 内显式 `os.environ.get` 并同步本页 §2 全表与 [`../operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md)；`.env.example` 与 `examples/` 的消费点一并更新。
- 新增 `ChannelConstraints` 字段：`src/octop_gateway/constraints.py:28-95` → `BaseChannel._default_constraints`（`src/octop_gateway/channel.py:343-355`）→ `manager._apply_constraints`（`src/octop_gateway/manager.py:264-273`）→ 各通道覆写 → `tests/test_constraints.py`。
- 新增 `GroupContextConfig` 字段：四处同步（`src/octop_gateway/group_context.py:118-138`、`:186-198`、`:200-214`、`:140-160`）并更新 `README.md:250-308` 与 `tests/test_group_context.py`。
- 新增一次性推送元数据键：同步 `src/octop_gateway/push_routing.py:8-28` 与各 `_enrich_push_metadata`，见 [`../business/wf-proactive-push.md`](../business/wf-proactive-push.md)。
- 改凭据字段：同步 `required_credentials` 与各平台 Config 的 `missing_credentials` 覆写，并跑 `pytest tests/test_channel_config.py`。
- 必跑：`pytest tests/test_constraints.py tests/test_group_context.py tests/test_channel_config.py tests/test_push_routing.py`。

策略字段精度见 [`../business/domain-models/group-policy.md`](../business/domain-models/group-policy.md)，组件默认值见 [`../architecture/media-and-transport.md`](../architecture/media-and-transport.md)。
