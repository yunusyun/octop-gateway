---
kind: component
scope: channel-adapters
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/__init__.py, src/octop_gateway/channels/feishu.py, src/octop_gateway/channels/mqtt.py, src/octop_gateway/channels/discord.py]
symbols: [_CHANNEL_MAP, _CLASS_NAMES, ChannelKind, _LazyBuiltinDict, register_channel_kind, BUILTIN_CHANNELS, FeishuChannel, MQTTChannel, DiscordChannel]
upstream: [architecture/core-engine.md, contracts/api-reference.md]
downstream: [integrations/index.md, architecture/module-dep-matrix.md]
---

# 协议接入组件：12 个平台适配器与懒加载注册中心

`channels/` 是唯一允许 import 核心层的一层，每个平台用 `BaseChannel` 子类实现「连接 → 解析入站 → 发出站」三件事；`channels/__init__.py` 是唯一注册点，用 `_CHANNEL_MAP` + `_CLASS_NAMES` + `_LazyBuiltinDict` 做到「导入 `octop_gateway` 不拖入任何平台 SDK」。本页聚焦接入层共性机制；每个平台的出向字典契约独立成篇，见 [`integrations/index.md`](../integrations/index.md)，引擎模板见 [`architecture/core-engine.md`](core-engine.md)。

## 1. 请求处理洋葱链（接入与分发调用树）

```text
平台 SDK / webhook / 长轮询线程
  ├─ [1. 接收] SDK callback（lark-oapi WS 线程 / wecom-aibot-sdk / paho 网络线程）
  │    └─ self.enqueue(native) 或 loop.call_soon_threadsafe(manager.enqueue)
  │         （src/octop_gateway/channels/mqtt.py:225-232、src/octop_gateway/manager.py:275-295；线程必须重入事件循环）
  ├─ [2. 队列] ChannelManager._queues[channel_id]（每通道 asyncio.Queue(maxsize=1000)）
  ├─ [3. 解析] channel.parse_inbound(raw) -> InboundMessage（各通道 :parse_inbound 行号见下表）
  ├─ [4. 共享模板] BaseChannel.handle_inbound（core-engine.md 第 3 节）
  ├─ [5. 出站] channel._send_text / _send_content / _send_media（平台原生字典）
  └─ [6. 异常隔离] worker 内 try/except 记录日志，单条坏消息不终止 worker（src/octop_gateway/manager.py:829-831）
```

## 2. 12 个内置通道接入模型总表

| 通道 kind | 实现类 / Config | 传输与接入方式 | `parse_inbound` 锚点 | 出站 `_send_text` 锚点 | 专属契约页 |
|---|---|---|---|---|---|
| `discord` | `DiscordChannel` / `DiscordConfig` | Gateway WebSocket + REST（discord.py） | `src/octop_gateway/channels/discord.py:261` | `src/octop_gateway/channels/discord.py:351-359` | [`downstream/discord.md`](../integrations/downstream/discord.md) |
| `feishu` | `FeishuChannel` / `FeishuConfig` | lark-oapi 长连接 WS 收 + REST 发 | `src/octop_gateway/channels/feishu.py:1108` | `src/octop_gateway/channels/feishu.py:757-770` | [`downstream/feishu-lark.md`](../integrations/downstream/feishu-lark.md) |
| `dingtalk` | `DingTalkChannel` / `DingTalkConfig` | dingtalk-stream + robot OpenAPI | `src/octop_gateway/channels/dingtalk.py:595` | `src/octop_gateway/channels/dingtalk.py:299-311` | [`downstream/dingtalk.md`](../integrations/downstream/dingtalk.md) |
| `qq` | `QQChannel` / `QQConfig` | WebSocket + v2 REST | `src/octop_gateway/channels/qq/channel.py:1117` | `src/octop_gateway/channels/qq/channel.py:465-522` | [`downstream/qq-bot.md`](../integrations/downstream/qq-bot.md) |
| `wecom` | `WeComChannel` / `WeComConfig` | wecom-aibot-sdk WS + response_url webhook | `src/octop_gateway/channels/wecom.py:641` | `src/octop_gateway/channels/wecom.py:174-245` | [`downstream/wecom.md`](../integrations/downstream/wecom.md) |
| `weixin` | `WeixinChannel` / `WeixinConfig` | iLink HTTP 长轮询 | `src/octop_gateway/channels/weixin/channel.py:698` | `src/octop_gateway/channels/weixin/channel.py:355` | [`downstream/weixin-ilink.md`](../integrations/downstream/weixin-ilink.md) |
| `yuanbao` | `YuanbaoChannel` / `YuanbaoConfig` | 二进制 ConnMsg WebSocket + COS | `src/octop_gateway/channels/yuanbao/channel.py:264` | `src/octop_gateway/channels/yuanbao/channel.py:149` | [`downstream/yuanbao.md`](../integrations/downstream/yuanbao.md) |
| `xiaoyi` | `XiaoyiChannel` / `XiaoyiConfig` | WebSocket + JSON-RPC artifact 流 | `src/octop_gateway/channels/xiaoyi/channel.py:740` | `src/octop_gateway/channels/xiaoyi/channel.py:721-725` | [`downstream/xiaoyi.md`](../integrations/downstream/xiaoyi.md) |
| `mqtt` | `MQTTChannel` / `MQTTConfig` | paho-mqtt 订阅/发布 | `src/octop_gateway/channels/mqtt.py:259` | `src/octop_gateway/channels/mqtt.py:235-240` | [`downstream/mqtt.md`](../integrations/downstream/mqtt.md) |
| `telegram` | `TelegramChannel` / `TelegramConfig` | python-telegram-bot 长轮询 | `src/octop_gateway/channels/telegram/channel.py:744` | `src/octop_gateway/channels/telegram/channel.py:557-599` | [`downstream/telegram-bot-api.md`](../integrations/downstream/telegram-bot-api.md) |
| `slack` | `SlackChannel` / `SlackConfig` | Socket Mode + HTTP Events API | `src/octop_gateway/channels/slack.py:591` | `src/octop_gateway/channels/slack.py:1203-1236` | [`downstream/slack.md`](../integrations/downstream/slack.md) |
| `whatsapp` | `WhatsAppChannel` / `WhatsAppConfig` | Cloud API / WAHA / Evolution 三模式 | `src/octop_gateway/channels/whatsapp.py:1103` | `src/octop_gateway/channels/whatsapp.py:1627-1642` | [`downstream/whatsapp.md`](../integrations/downstream/whatsapp.md) |

## 3. 注册中心与懒加载机制

`_CHANNEL_MAP`（`src/octop_gateway/channels/__init__.py:12-25`）给出 12 个 kind 到模块路径的映射，`_CLASS_NAMES`（`:52-65`）给出 kind 到类名的映射，`_load_channel`（`:68-75`）用 `importlib.import_module` 按需加载。`BUILTIN_CHANNELS` 是 `_LazyBuiltinDict` 实例（`:78-132`）：`__getitem__`/`__contains__` 先查已加载项，再查 `_CHANNEL_MAP` 触发懒加载；`keys`/`values`/`items`/`__iter__` 才会 `_ensure_loaded()` 全量装载（`:85-93`），且每个 kind 用 `contextlib.suppress(Exception)` 隔离单个 SDK 缺失。`ChannelKind`（`:28-46`）是 `StrEnum` 镜像映射键，注释明确由 parity 测试守护漂移，`SUPPORTED_CHANNEL_KINDS`（`:50`）是 `frozenset(_CHANNEL_MAP)` 的兼容快照。

## 4. 插件注册与运行时替换边界

`register_channel_kind(kind, channel_cls, *, plugin_id)`（`src/octop_gateway/channels/__init__.py:143-164`）把宿主自定义 `BaseChannel` 子类登记进 `BUILTIN_CHANNELS` 与 `_PLUGIN_OWNERS`。硬约束：kind 与 `plugin_id` 去空白并小写（`normalized`/`owner`，`:151-152`）；`normalized in _CHANNEL_MAP` 时抛 `ValueError` 禁止覆盖内置 kind（`:157-158`）；`channel_cls` 必须是 `BaseChannel` 子类否则 `TypeError`（`:159-160`）；已存在且属其他 owner 时抛 `ValueError`（`:161-162`）。同 owner 重载可替换类。`unregister_channel_kind`（`:167-181`）只移除注册项、不动运行实例与持久化配置，且内置 kind 不可注销。`registered_channel_kinds()`（`:138-140`）返回内置并插件 kind 的并集，宿主替换前须先 `stop()` 受影响实例（`README.md:365-374`）。

## 5. 共变耦合与新增通道清单（Agent Co-Change Playbook）

1. 新建 `src/octop_gateway/channels/<kind>.py`（或子包），实现 `parse_inbound` / `start` / `stop` / `_send_text` / `_send_content` / `_send_media`，并覆写 `_enrich_push_metadata` 主动推送字段回填（基类默认空实现 `src/octop_gateway/channel.py:504-506`）。
2. 在 `src/octop_gateway/channels/__init__.py:12-25` 加 `_CHANNEL_MAP` 条目、`:52-65` 加 `_CLASS_NAMES` 条目、`:28-46` 加 `ChannelKind` 枚举值，三者必须同步，否则 parity 测试失败。
3. 在 `src/octop_gateway/manager.py:913-1151` 区域补 `add_<kind>_channel` 便捷方法，并在 `TYPE_CHECKING` 导入块（`src/octop_gateway/manager.py:15-27`）补对应 Config 类型。
4. 在 `pyproject.toml:26-42` 登记新平台 SDK 依赖，并在 `:123-131` mypy overrides 补 `ignore_missing_imports`。
5. 新增 `tests/channels/test_<kind>.py` 与 `examples/<kind>_bot.py`，在 [`contracts/api-reference.md`](../contracts/api-reference.md) 登记 `add_<kind>_channel`，在 [`integrations/downstream/<target>.md`](../integrations/index.md) 独立写出向字典契约。
6. 必跑：`pytest tests/test_channel_registration.py tests/channels/test_<kind>.py` 与 `make lint typecheck`（命令见 [`operations/dev-and-test.md`](../operations/dev-and-test.md)）。

模块间依赖方向与循环检测见 [`architecture/module-dep-matrix.md`](module-dep-matrix.md)，平台 SDK 线程重入事件循环的桥接见 [`overview/callchain-panorama.md`](../overview/callchain-panorama.md)。
