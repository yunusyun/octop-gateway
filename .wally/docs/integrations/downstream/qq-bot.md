---
kind: downstream-contract
scope: qq-bot-openapi
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/qq/channel.py, src/octop_gateway/channels/qq/login_qr.py, src/octop_gateway/format_tables.py]
symbols: [QQChannel, _resolve_send_endpoint, _send_message, _try_send_message, _auth_headers, QQBotQRLogin, _decrypt_secret]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：QQ Bot OpenAPI v2 与扫码绑定

`QQChannel`（`src/octop_gateway/channels/qq/channel.py:268`）经 WebSocket 收事件，经 v2 REST 发消息；基址按 `config.sandbox` 在 `_API_BASE`（`https://api.sgroup.qq.com`）与 `_SANDBOX_API_BASE` 间切换（`:159-160`、`:308`）。另有独立的 `QQBotQRLogin` 两阶段扫码绑定出向 HTTP 接口。本页展开两套请求字典键；公共底座见 [`../index.md`](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_gateway/channels/qq/channel.py`、`qq/login_qr.py` | 业务参数字典组装与返回解包层 |
| 底层传输 | `aiohttp` + `_auth_headers()`；QR 绑定用 `httpx.AsyncClient` | `src/octop_gateway/channels/qq/channel.py:1572`、`:1648-1656`；`src/octop_gateway/channels/qq/login_qr.py:145-152` |
| 鉴权头 | 有 OAuth token 时 `Authorization: QQBot <access_token>`；否则 legacy `Bot <appId>.<token>` | `src/octop_gateway/channels/qq/channel.py:1648-1656` |
| token 刷新 | `POST` 带 `{"appId": ..., "clientSecret": ...}`，401 触发 `_invalidate_access_token` | `:1746-1758`、`:1663-1670` |
| 公共请求信封 | `POST JSON`，body 含 `content`/`msg_type`/`msg_id`/`msg_seq`，依 `msg_type` 选端点 | `:1541-1575`、`:1624-1646` |
| 下游成功判定 | `status in (200, 201, 202, 204)` | `:1576`、`:1613` |
| 表格降级 | 出站文本先 `convert_tables_to_plain(text)` | `src/octop_gateway/channels/qq/channel.py:472`；`src/octop_gateway/format_tables.py:122-124` |
| QR 绑定基址 | `https://q.qq.com`，路径 `/lite/create_bind_task`、`/lite/poll_bind_result` | `src/octop_gateway/channels/qq/login_qr.py:23-25` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `_send_text` | `BaseChannel.reply_text` / `push_text` | [`business/wf-inbound-processing.md`](../../business/wf-inbound-processing.md) | `src/octop_gateway/channel.py:447-457`、`:526-534` |
| `_send_message` | `_send_text`、`_send_content`、`_send_media` | 回复与推送 | `src/octop_gateway/channels/qq/channel.py:481`、`:492`、`:522`、`:544` |
| `_try_send_message` | `_send_text` Markdown 优先分支 | Markdown 降级判定 | `:505` |
| `QQBotQRLogin.fetch_qr_code` / `wait_for_login` | 宿主绑定流程 | `README.md:220-240` | `README.md:226-235` |
| `_enrich_push_metadata` | `resolve_push_subject` | [`business/wf-proactive-push.md`](../../business/wf-proactive-push.md) | `src/octop_gateway/channel.py:493` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / `METHOD Path` | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `_resolve_send_endpoint(to_handle, msg_type, meta) -> str \| None` | 纯函数端点选择 | 读 | 无 | `src/octop_gateway/channels/qq/channel.py:1624-1646` |
| 2 | `_send_message(to_handle, payload, msg_type, meta)` | `POST /v2/users/{openid}/messages` 等 4 种 | 写 | 注入 `msg_type`/`msg_seq`，不自动重试 | `:1541-1590` |
| 3 | `_try_send_message(...) -> (bool, int, str)` | 同上 | 写 | 不注入字段，供 Markdown 降级判定 | `:1592-1622` |
| 4 | `_send_text(subject, text)` | 组合 1/2/3 | 写 | Markdown 被拒才降级纯文本 | `:465-522` |
| 5 | `_send_media(subject, media)` | 富媒体 `/v2/.../files` 上传 + `msg_type=7` | 写 | 三级来源回退 | `:550-...` |
| 6 | `QQBotQRLogin.fetch_qr_code()` | `POST /lite/create_bind_task` | 写 | 不重试 | `src/octop_gateway/channels/qq/login_qr.py:76-90` |
| 7 | `QQBotQRLogin.poll(task_id)` | `POST /lite/poll_bind_result` | 读 | `wait_for_login` 内按 `poll_interval=2.0` 轮询 | `:92-119`、`:121-139` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `_send_message` → 4 种端点（`src/octop_gateway/channels/qq/channel.py:1541-1646`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `content` | `str` | 必填 | `""`（Markdown 分支） | 纯文本为 `text`（先 `convert_tables_to_plain`） | `:478`、`:489`、`:496`、`:519`、`:541` |
| `msg_type` | `int` | C2C/群必填 | `0`（纯文本）/ `2`（Markdown）/ `7`（富媒体） | `_send_message` 缺失时补 `0` | `:489`、`:498`、`:1560-1561` |
| `markdown.content` | `str` | Markdown 分支必填 | — | `convert_tables_to_plain(text)` | `:499` |
| `msg_id` | `str` | 被动回复必填 | — | `meta["msg_id"]` 或 `payload["msg_id"]`；主动推送时省略 | `:474`、`:480`、`:501`、`:1562-1568` |
| `msg_seq` | `int` | 有 `msg_id` 时必填 | — | `_get_next_msg_seq(msg_id)`；主动推送 `pop` 掉 | `:503`、`:1566`、`:1569` |
| `image` | `str`（URL） | 频道/私聊媒体 | — | 公网 URL，base64 不被该端点接受 | `:586` |
| `file_type` / `file_data` / `srv_send_msg` | `int` / `str` / `bool` | 富媒体上传 | `srv_send_msg=False` | `file_data` 为 base64；端点 `/v2/users/{openid}/files` 或 `/v2/groups/{group_openid}/files` | `:1074-1090` |
| `Authorization`（header） | `str` | 必填 | — | `QQBot <token>` 或 `Bot <appId>.<token>` | `:1653-1656` |

端点解析表（`_resolve_send_endpoint`，`:1624-1646`）：`msg_type="c2c"` → `/v2/users/{openid}/messages`；`"group"` → `/v2/groups/{group_openid}/messages`；`"direct"` → `/dms/{guild_id}/messages`；`"channel"` → `/channels/{channel_id}/messages`。

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| HTTP `status` | `int` | `in (200,201,202,204)` 视为成功，否则记 `logger.error` 并抛 `RuntimeError` | `:1576-1584` |
| `body` | `str` | 成功时 `_remember_reference(meta, body)` 记录引用；失败时截取前 500 字进异常 | `:1585`、`:1578-1584` |
| `code`（错误 body） | `int` | `json.loads(body).get("code")`，仅 `304036`/`40034127` 触发 Markdown→纯文本降级 | `:510-515` |

### 4.2 QR 扫码绑定（`src/octop_gateway/channels/qq/login_qr.py:76-119`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `key`（create 请求） | `str` | 必填 | `base64.b64encode(secrets.token_bytes(32))`，一次性 AES 密钥留内存 | `:78-79` |
| `task_id`（create 返回） | `str` | 必填 | 缺失抛 `RuntimeError`；`qrcode_url` 由 `urlencode({"task_id","source","_wv":2})` 拼出 | `:81-89` |
| `task_id`（poll 请求） | `str` | 必填 | `{"task_id": task_id}` | `:98` |
| `retcode`（返回） | `int` | — | `!= 0` 抛 `RuntimeError(f"QQ Bot {action} failed: {msg}")` | `:155-157` |
| `data.status`（返回） | `int` | — | `2` 完成、`3` 过期、其余 pending | `:100-119`、`:26-27` |
| `data.bot_appid` / `bot_encrypt_secret` / `user_openid` | `str` | 完成时必填 | `_decrypt_secret` 用 AES-GCM（nonce 前 12 字节）解密 `app_secret` | `:103-111`、`:163-171` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `status != 2xx` | 发送失败 | `RuntimeError(f"QQChannel send failed: status={status} body=...")` | `:1584` |
| `status==400` 且 `code in (304036, 40034127)` | Markdown 能力不支持 | 目标加入 `_markdown_unsupported`，改用 `msg_type=0` 纯文本重发一次 | `:514-522` |
| 其他失败 | 不确定送达 | 直接抛 `RuntimeError`，**不重试**避免重复消息 | `:515` |
| `httpx.HTTPError`（QR 轮询） | 网络抖动 | `wait_for_login` 记 warning 并继续轮询直到 `timeout_s=480` | `:128-131` |
| QR `status==3` | 二维码过期 | `connected=False, message="QR code expired"` | `:134-135` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改请求字典键**：同步 `src/octop_gateway/channels/qq/channel.py:478-522`（三种 payload 构造）与 `_send_message` 的 `msg_type`/`msg_seq` 注入（`:1558-1569`），并更新 [`../topology-and-mapping.md`](../topology-and-mapping.md) 场景 B。
- **改 Markdown 拒绝码集合**：`:514` 的 `(304036, 40034127)` 是唯一允许重试的条件，新增码前必须确认属「明确能力拒绝」，否则会造成不确定送达下的重复消息。
- **改 QR 凭据解密**：`_decrypt_secret`（`src/octop_gateway/channels/qq/login_qr.py:163-171`）要求密文 ≥29 字节、密钥 32 字节；一次性密钥只存 `_bind_keys` 内存字典，成功/过期/取消/超时后丢弃（`:112`、`:116`、`:141-143`），凭据持久化由宿主负责（`README.md:238-240`）。
- **改表格降级**：`convert_tables_to_plain`（`src/octop_gateway/format_tables.py:122-124`）被 `_send_text`（`:472`）与 `_send_content`（`:535`）共用。
- **必跑回归**：`pytest tests/channels/test_qq.py tests/channels/test_qq_stream.py tests/channels/test_qq_reference.py tests/channels/test_qq_group_commands.py`。

其余 11 个下游契约见 [`../index.md`](../index.md)，错误码全表见 [`../../contracts/error-codes.md`](../../contracts/error-codes.md)。
