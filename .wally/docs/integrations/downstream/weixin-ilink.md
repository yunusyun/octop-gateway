---
kind: downstream-contract
scope: weixin-ilink
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/weixin/api.py, src/octop_gateway/channels/weixin/types.py, src/octop_gateway/push_routing.py]
symbols: [WeixinAPIClient, _headers, _post_json, get_updates, send_message, send_items, get_upload_url, get_config, send_typing, WeixinAPIError]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：微信 iLink Bot HTTP API

`WeixinAPIClient`（`src/octop_gateway/channels/weixin/api.py:67`）是 iLink Bot API 的瘦异步客户端，共享 `WeixinChannel` 的 `aiohttp.ClientSession`，自己不持有会话。请求用 snake_case 键、响应为 camelCase（Pydantic `populate_by_name=True` + alias 双向解析，`src/octop_gateway/channels/weixin/types.py:1-5`）。本页展开 5 个端点的完整字典键；公共底座见 [`../index.md`](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_gateway/channels/weixin/api.py` + `types.py` | 业务参数字典组装与返回解包层 |
| 底层传输 | 共享 `aiohttp.ClientSession`，`POST JSON`（手写 `json.dumps` 非 `json=` 参数） | `src/octop_gateway/channels/weixin/api.py:95-106` |
| 端点常量 | `ilink/bot/getupdates`、`sendmessage`、`getuploadurl`、`getconfig`、`sendtyping` | `src/octop_gateway/channels/weixin/api.py:38-42` |
| 鉴权头 | `AuthorizationType: ilink_bot_token`、`Authorization: Bearer <token>`、`X-WECHAT-UIN: base64(uint32)`、`iLink-App-Id: bot`、`iLink-App-ClientVersion` | `:85-93`、`:44-47` |
| 公共请求信封 | `{"<业务字段>": ..., "base_info": {"channel_version": "2.2.0"}}`，另加 `Content-Length` | `:44`、`:98-99`、`:145-148` |
| 下游成功判定 | HTTP 200 且 `ret`/`errcode` 均为 `0` 或 `None` | `:107-125`、`:130-137` |
| 超时 | `_HTTP_TIMEOUT_S = 45.0`；`get_updates` 可按 `longpolling_timeout_ms/1000 + 5` 覆盖；`send_typing` 用 10 秒 | `:48`、`:140-153`、`:210` |
| 推送持久令牌 | `weixin_context_token` 不被 `strip_ephemeral_push_meta` 剥离，cron 从会话行读取 | `src/octop_gateway/push_routing.py:44-47` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `get_updates` | `WeixinChannel` 长轮询循环 | [`business/wf-inbound-processing.md`](../../business/wf-inbound-processing.md) | `src/octop_gateway/channels/weixin/channel.py:238-250` |
| `send_message` / `send_items` | `_send_text` / `_send_content` | 回复态出站 | `src/octop_gateway/channels/weixin/channel.py:355`、`:425` |
| `send_typing` | `_send_typing_indicator` 覆写 | 打字指示 | `src/octop_gateway/channel.py:1229-1234` |
| `get_config` | iLink 能力查询 | 生命周期 | `src/octop_gateway/channels/weixin/api.py:187-193` |
| `push_message` → `resolve_push_subject` | `ChannelManager.push_content` | [`business/wf-proactive-push.md`](../../business/wf-proactive-push.md) | `src/octop_gateway/manager.py:355-365` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / `METHOD Path` | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `get_updates(sync_cursor, timeout_ms=None) -> GetUpdatesResponse` | `POST ilink/bot/getupdates` | 读 | 长轮询，超时临时放大 | `src/octop_gateway/channels/weixin/api.py:140-153` |
| 2 | `send_message(to_user_id, text, context_token="")` | `POST ilink/bot/sendmessage` | 写 | 不自动重试 | `:155-160` |
| 3 | `send_items(to_user_id, items, context_token="")` | `POST ilink/bot/sendmessage` | 写 | 不自动重试 | `:162-180` |
| 4 | `get_upload_url(payload) -> dict` | `POST ilink/bot/getuploadurl` | 读 | 不自动重试 | `:182-185` |
| 5 | `get_config(ilink_user_id, context_token="")` | `POST ilink/bot/getconfig` | 读 | 不自动重试 | `:187-193` |
| 6 | `send_typing(ilink_user_id, typing_ticket, status)` | `POST ilink/bot/sendtyping` | 写 | 不自动重试 | `:195-230` |
| 7 | `_post_json(endpoint, data) -> dict` | 通用 POST + 错误拦截 | — | 失败抛 `WeixinAPIError` | `:95-125` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `send_items` → `POST ilink/bot/sendmessage`（`src/octop_gateway/channels/weixin/api.py:162-180`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `msg.from_user_id` | `str` | 必填 | `""` 固定值 | 常量空串 | `:170` |
| `msg.to_user_id` | `str` | 必填 | — | 入参 `to_user_id` | `:171` |
| `msg.client_id` | `str` | 必填 | — | `_client_id()` = `f"hg-weixin-{uuid4().hex}"` | `:63-64`、`:172` |
| `msg.message_type` | `int` | 必填 | `2`（`_MSG_TYPE_BOT`） | 常量 | `:51`、`:173` |
| `msg.message_state` | `int` | 必填 | `2`（`_MSG_STATE_FINISH`） | 常量 | `:52`、`:174` |
| `msg.context_token` | `str \| None` | 可选 | `context_token or None` | 回复态来自入向，推送态由持久令牌提供 | `:175` |
| `msg.item_list` | `list[dict]` | 必填 | — | `send_message` 构造 `[{"type": 1, "text_item": {"text": text}}]`；媒体项由 `WeixinChannel` 构造 | `:158`、`:176` |
| `base_info.channel_version` | `str` | 必填 | `"2.2.0"` | 常量 `_CHANNEL_VERSION` | `:44`、`:178` |
| `longpolling_timeout_ms`（仅 get_updates） | `int` | `timeout_ms` 非空时 | — | 直接写入 `data` | `:150` |
| `get_updates_buf`（仅 get_updates） | `str` | 必填 | — | 上一轮 `getUpdatesBuf` 游标 | `:146` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `ret` / `errcode` | `int \| None` | `errcode` 非 `None` 且非 0 → 抛 `WeixinAPIError(ret=..., errcode=..., errmsg=...)`；`ret` 同理 | `:119-124` |
| `errmsg` | `str \| None` | 仅进异常消息 | `:122`、`:124` |
| `GetUpdatesResponse.msgs` | `list[WeixinMessage]` | Pydantic 解析，缺省 `[]` | `src/octop_gateway/channels/weixin/types.py:82` |
| `GetUpdatesResponse.getUpdatesBuf` | `str` | alias 映射 `get_updates_buf`，缺省 `""` | `src/octop_gateway/channels/weixin/types.py:83` |
| `GetUpdatesResponse.longpollingTimeoutMs` | `int \| None` | alias，缺省 `35000` | `src/octop_gateway/channels/weixin/types.py:84` |
| `SendMessageResponse.messageId` / `contextToken` | `int` / `str` | alias 映射到 `message_id`/`context_token` | `src/octop_gateway/channels/weixin/types.py:87-94` |
| `GetConfigResponse.typingTicket` | `str \| None` | alias 映射到 `typing_ticket` | `src/octop_gateway/channels/weixin/types.py:97-102` |

### 4.2 `get_updates` / `get_config` / `send_typing` / `get_upload_url`（`src/octop_gateway/channels/weixin/api.py:140-230`）

| 方法 | 请求字典键路径 | 值来源 | 组装行号 |
|---|---|---|---|
| `get_updates` | `get_updates_buf`、`base_info.channel_version`、`longpolling_timeout_ms` | 游标 / 常量 / 入参 | `:145-150` |
| `get_config` | `ilink_user_id`、`context_token`、`base_info.channel_version` | 入参 / 入参 / 常量 | `:188-192` |
| `send_typing` | `ilink_user_id`、`typing_ticket`、`status`、`base_info.channel_version` | 入参 | `:196-201` |
| `get_upload_url` | `dict(payload)` 原样透传 + `setdefault("base_info", {"channel_version": "2.2.0"})` | 调用方 | `:182-185` |
| `send_message` | `msg.item_list[0] = {"type": _ITEM_TYPE_TEXT=1, "text_item": {"text": text}}` | 入参 | `:55`、`:158` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `resp.status != 200` | HTTP 失败 | `WeixinAPIError(ret=status, errcode=status, errmsg=f"HTTP {status}: {body[:100]}")` | `:107-109` |
| 响应非 JSON | 解析失败 | 先尝试 `json.loads(body_text)`，仍失败抛 `WeixinAPIError(ret=-1, errcode=-1, errmsg=f"parse error: {exc}")` | `:110-117` |
| `errcode != 0` / `ret != 0` | 业务失败 | `WeixinAPIError(ret=..., errcode=..., errmsg=payload.get("errmsg"))` | `:121-124`、`:130-137` |
| `send_typing` 非 200 或 ret/errcode 非 0 | typing 失败 | `WeixinAPIError(ret=int(ret or errcode or -1), errcode=..., errmsg=...)` | `:213-230` |
| `WeixinAPIError` 定义 | — | 携带 `ret`/`errcode`/`errmsg` 结构化字段，消息形如 `WeChat API error: ret=N` | `src/octop_gateway/channels/weixin/types.py:105-117` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改 `send_items` 字典键**：同步 `send_message`（`:155-160`）的 `item_list` 构造、`WeixinChannel._send_content`（`src/octop_gateway/channels/weixin/channel.py:425-433`）的媒体项构造，以及 `types.py` 的 `MessageItem` alias（`src/octop_gateway/channels/weixin/types.py:53-60`）；请求 snake_case、响应 camelCase 不可混写。
- **改鉴权头**：`_headers`（`:85-93`）注释明确旧方案（`Authorization: ilink_bot_token <token>` 无 `X-WECHAT-UIN`）会被服务端拒绝并导致 `errcode=-14 session timeout`，**不得**简化；`X-WECHAT-UIN` 由 `_wechat_uin()` 每次随机生成（`base64(struct.pack(">I", getrandbits(32)))`，`:58-60`）。
- **改推送令牌**：`weixin_context_token`（`src/octop_gateway/push_routing.py:46`）与一次性 `context_token` 必须区分，后者在 `EPHEMERAL_PUSH_META`（`:8-28`）中被剥离。
- **改超时**：`_HTTP_TIMEOUT_S=45.0`（`:48`）与 `get_updates` 的 `timeout_ms/1000 + 5`（`:143`）联动，长轮询超时需大于服务端 `longpollingTimeoutMs`。
- **必跑回归**：`pytest tests/channels/test_weixin.py tests/test_push_routing.py`。

其余 11 个下游契约见 [`../index.md`](../index.md)，全仓错误码字典见 [`../../contracts/error-codes.md`](../../contracts/error-codes.md)。
