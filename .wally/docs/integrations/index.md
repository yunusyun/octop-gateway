---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/push_routing.py, src/octop_gateway/channels/__init__.py, src/octop_gateway/channels/feishu.py, src/octop_gateway/channels/wecom.py]
symbols: [resolve_push_subject, strip_ephemeral_push_meta, _CHANNEL_MAP, _send_message, reply_stream]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/feishu-lark.md]
---

# 上下游集成与调用拓扑总览

本仓是网关库，**上游**是被 `ChannelManager` 编排的 12 个外部 IM 平台（其 SDK/webhook/长轮询把原生事件投入队列），**下游**是同一批平台的 REST/WS 出向接口（由各适配器 `_send_*` 组装业务字典）。本页汇总双向拓扑并登记全部外部下游业务封装入口；字段级映射见 [`integrations/topology-and-mapping.md`](topology-and-mapping.md)，逐系统请求/返回字典见 `integrations/downstream/` 下 12 篇契约页。

## 1. 上下游调用拓扑图（Inbound ↔ Internal ↔ Outbound）

```mermaid
graph LR
    subgraph inbound ["上游触发源"]
        In1["平台 SDK / Webhook / 长轮询"]
        In2["宿主定时任务 / 主动推送"]
    end
    subgraph internal ["本仓核心与业务封装层"]
        Mgr["ChannelManager 队列与会话锁"]
        Core["BaseChannel 共享模板"]
        Grp["GroupContextManager 群策略"]
        Ada["12 平台适配器 _send_*"]
        Base["aiohttp 会话 / 平台 SDK"]
    end
    subgraph outbound ["外部下游系统"]
        D1["飞书 / 钉钉 / 企微 / QQ"]
        D2["微信 iLink / 元宝 / 小艺"]
        D3["Telegram / Slack / WhatsApp"]
        D4["Discord / MQTT Broker"]
    end

    In1 --> Mgr --> Core --> Grp --> Ada --> Base
    In2 --> Ada
    Base --> D1 & D2 & D3 & D4
```

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 / 模块 | 源码路径 | 直接上游调用方（符号 + `路径:行号`） | 调用的仓内下游模块 | 调用的外部下游封装 | 组件架构页 |
|---|---|---|---|---|---|
| `ChannelManager` | `src/octop_gateway/manager.py` | 宿主 `start()`（`src/octop_gateway/manager.py:157`）、SDK 线程 `enqueue`（`:275`） | `BaseChannel.handle_inbound`（`:825`） | 无直接外部调用 | [`../architecture/manager-workers.md`](../architecture/manager-workers.md) |
| `BaseChannel` | `src/octop_gateway/channel.py` | `ChannelManager._worker_loop` | `GroupContextManager`、`MediaBackend`、`RateLimiter` | 经适配器 `_send_*` 出向 | [`../architecture/core-engine.md`](../architecture/core-engine.md) |
| `GroupContextManager` | `src/octop_gateway/group_context.py` | `_prepare_inbound`（`src/octop_gateway/channel.py:908`、`:926`） | `InboundMessage.group_context` | 无 | [`../business/wf-group-admission.md`](../business/wf-group-admission.md) |
| `resolve_push_subject` | `src/octop_gateway/channel.py` | `push_text`/`push_message`（`:526-534`、`:508-524`） | `strip_ephemeral_push_meta`（`src/octop_gateway/push_routing.py:50-54`）、各 `_enrich_push_metadata` | 无（清洗元数据） | [`../architecture/media-and-transport.md`](../architecture/media-and-transport.md) |
| 飞书适配器 | `src/octop_gateway/channels/feishu.py` | lark-oapi WS 线程 `_start_ws_client`（`:208`） | `BaseChannel`、`feishu_dedup` | 飞书 OpenAPI REST | [`downstream/feishu-lark.md`](downstream/feishu-lark.md) |
| 企微适配器 | `src/octop_gateway/channels/wecom.py` | wecom-aibot-sdk `on("message")`（`:153`） | `BaseChannel` | wecom SDK `reply_stream` / `response_url` webhook | [`downstream/wecom.md`](downstream/wecom.md) |
| 注册中心 | `src/octop_gateway/channels/__init__.py` | `ChannelManager.add_channel`（`src/octop_gateway/manager.py:395`） | `_load_channel`（`:68-75`）动态装载适配器 | 平台 SDK（按需） | [`../architecture/channel-adapters.md`](../architecture/channel-adapters.md) |

## 3. 外部下游依赖系统全量清单（Downstream Registry）

> **强制区分传输底座与业务封装层**：下表「本仓业务封装文件」列即组装请求字典的中间层，严禁只登记 `aiohttp`/SDK 底座而漏掉它；每个系统均在 `integrations/downstream/<target>.md` 独立成篇并展开完整请求/返回字典键。

| 下游系统名 | 承担业务职责 | 协议与成功码判定 | 底层传输（`路径:行号`） | 本仓业务封装文件（组装参数层） | 出向字典契约专页 |
|---|---|---|---|---|---|
| 飞书 / Lark OpenAPI | 发消息、回复线程、上传图片/文件、tenant token、bot info | HTTP JSON，`data.get("code") == 0`（`src/octop_gateway/channels/feishu.py:936-947`） | `BaseChannel._ensure_http`（`src/octop_gateway/channel.py:408-433`） | `src/octop_gateway/channels/feishu.py:906-1038` | [`downstream/feishu-lark.md`](downstream/feishu-lark.md) |
| 钉钉 Stream + Robot OpenAPI | webhook 回复、单聊/群聊主动发送、媒体上传 | webhook `errcode == 0`（`src/octop_gateway/channels/dingtalk.py:397-403`）；OpenAPI 判 `processQueryKey`/`requestId`（`:433`） | 同上 | `src/octop_gateway/channels/dingtalk.py:373-589` | [`downstream/dingtalk.md`](downstream/dingtalk.md) |
| 企业微信 AIBot | 流式回复 `reply_stream`、response_url webhook、原生媒体 | `resp.status == 200`（`src/octop_gateway/channels/wecom.py:209`） | `wecom_aibot_sdk` WS 客户端（`:153`） | `src/octop_gateway/channels/wecom.py:174-289` | [`downstream/wecom.md`](downstream/wecom.md) |
| QQ Bot OpenAPI v2 | C2C/群/频道/私聊消息、Markdown 降级、富媒体上传 | `status in (200,201,202,204)`（`src/octop_gateway/channels/qq/channel.py:1576`）；Markdown 拒绝码 `304036/40034127`（`:514`） | `aiohttp` + `QQBot` 鉴权头（`:1648-1656`） | `src/octop_gateway/channels/qq/channel.py:1541-1646` | [`downstream/qq-bot.md`](downstream/qq-bot.md) |
| 微信 iLink Bot API | 长轮询收消息、发消息、上传 URL、config、typing | `ret`/`errcode` 均为 `0`（`src/octop_gateway/channels/weixin/api.py:119-125`） | 共享 `aiohttp.ClientSession`（`:101-106`） | `src/octop_gateway/channels/weixin/api.py:140-230` | [`downstream/weixin-ilink.md`](downstream/weixin-ilink.md) |
| Telegram Bot API | send_message/send_photo/...、原生富表、回调按钮、请求调度 | PTB SDK；`data.get("ok")` | `python-telegram-bot` `Bot`（`src/octop_gateway/channels/telegram/channel.py:575-581`） | `src/octop_gateway/channels/telegram/channel.py:557-742`、`src/octop_gateway/channels/telegram/delivery.py:87-119` | [`downstream/telegram-bot-api.md`](downstream/telegram-bot-api.md) |
| Slack Web API | `chat.postMessage`、files v2 三步上传、Socket Mode 事件 | `data.get("ok")`（`src/octop_gateway/channels/slack.py:1231-1233`） | `aiohttp` + Bearer（`:1210-1213`） | `src/octop_gateway/channels/slack.py:1203-1339` | [`downstream/slack.md`](downstream/slack.md) |
| WhatsApp（Cloud / WAHA / Evolution） | 三模式发文本、会话创建、媒体与 reaction | `resp.status < 400`（`src/octop_gateway/channels/whatsapp.py:1666-1668`） | `aiohttp` + Bearer / bridge key（`:1646-1649`） | `src/octop_gateway/channels/whatsapp.py:1627-1710` | [`downstream/whatsapp.md`](downstream/whatsapp.md) |
| 元宝 ConnMsg / TIM | 二进制 ConnMsg 收发、鉴权绑定、COS 媒体 | `decode_status_response` 返回 `RET_SUCCESS`（`src/octop_gateway/channels/yuanbao/protocol.py:184-189`） | `websockets` + 自研 protobuf 风格编解码（`src/octop_gateway/channels/yuanbao/protocol.py:114-143`） | `src/octop_gateway/channels/yuanbao/protocol.py:146-312` | [`downstream/yuanbao.md`](downstream/yuanbao.md) |
| 小艺 / 华为 OpenClaw | WebSocket artifact 流、JSON-RPC 状态更新 | WS 连接态 `_connected`（`src/octop_gateway/channels/xiaoyi/channel.py:587`） | `websockets` | `src/octop_gateway/channels/xiaoyi/channel.py:575-714` | [`downstream/xiaoyi.md`](downstream/xiaoyi.md) |
| Discord Gateway + REST | 频道/DM 文本与附件发送 | discord.py 异常传播 | `discord.py` `target.send`（`src/octop_gateway/channels/discord.py:351-359`） | `src/octop_gateway/channels/discord.py:351-380` | [`downstream/discord.md`](downstream/discord.md) |
| MQTT Broker | 主题订阅/发布、QoS、TLS | paho `publish` 返回（无响应码） | `paho.mqtt`（`src/octop_gateway/channels/mqtt.py:235-240`） | `src/octop_gateway/channels/mqtt.py:235-286` | [`downstream/mqtt.md`](downstream/mqtt.md) |

## 4. 无外部网络时的行为与边界

本仓不内置 mock server；12 个平台的服务端实现均属「外部黑盒：本仓未包含服务端实现」，其请求/响应契约只按本仓代码字面记录，远端内部逻辑、限流配额与线上配置值不可推断（详见 [`../operations/boundary.md`](../operations/boundary.md)）。测试态隔离依赖 `tests/channels/` 各单测对 SDK / HTTP 会话打桩，见 [`../operations/dev-and-test.md`](../operations/dev-and-test.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增下游平台**：同步 `src/octop_gateway/channels/__init__.py:12-25`（`_CHANNEL_MAP`）、`:52-65`（`_CLASS_NAMES`）、`:28-46`（`ChannelKind`）、本页 §3 下游总表、[`topology-and-mapping.md`](topology-and-mapping.md) 映射矩阵与 `downstream/<target>.md` 独立契约页。
- **改某平台请求字典**：先核对对应 `downstream/<target>.md` 的「上游调用方反查表」，再更新 `src/octop_gateway/push_routing.py:8-28` 是否需新增一次性元数据键，最后跑 `pytest tests/channels/test_<kind>.py`。
- **改公共传输底座**：`BaseChannel._ensure_http`（`src/octop_gateway/channel.py:408-433`）影响全部 HTTP 适配器；`strip_ephemeral_push_meta` 影响全部主动推送路径。
- **必跑回归**：`pytest tests/test_push_routing.py tests/channels/` 与 `make typecheck`。

字段级入向→出向变形规则见 [`topology-and-mapping.md`](topology-and-mapping.md)，入向接口全量清单见 [`../contracts/api-reference.md`](../contracts/api-reference.md)。
