---
kind: downstream-contract
scope: dingtalk-robot
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/dingtalk.py, src/octop_gateway/format_tables.py, src/octop_gateway/push_routing.py]
symbols: [DingTalkChannel, _send_via_webhook, _send_via_openapi, _send_media_message, fetch_remote_media, _upload_to_dingtalk]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：钉钉 Stream 与 Robot OpenAPI

`DingTalkChannel`（`src/octop_gateway/channels/dingtalk.py:70`）经 `dingtalk-stream` 收回调（`:789` 的 `_DingTalkMessageHandler`），出站分两条路径：有 `webhook_url` 时 POST 会话 webhook，否则走 `/v1.0/robot/oToMessages/batchSend` 单聊 API；群聊媒体另走 `groupMessages/send`。本页展开全部请求字典键；公共底座见 [`../index.md`](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_gateway/channels/dingtalk.py` | 业务参数字典组装与返回解包层 |
| 底层传输 | `BaseChannel._ensure_http()` 共享 `aiohttp.ClientSession` | `src/octop_gateway/channel.py:408-433` |
| API 基址 | `_API_BASE`（新 OpenAPI）、`_OAPI_BASE`（旧媒体上传） | `src/octop_gateway/channels/dingtalk.py:414`、`:568` |
| 鉴权 | `_get_auth_headers()` 注入 appKey/appSecret 换取的 access_token | `:413`、`:539`、`:565` |
| webhook 信封 | `POST JSON`，`msgtype=markdown` 或 `msgtype=text` | `:380-392` |
| OpenAPI 信封 | `POST JSON`，`robotCode`/`userIds`/`msgKey`/`msgParam`（`msgParam` 为 JSON 字符串） | `:423-428` |
| 下游成功判定 | webhook `errcode == 0`；OpenAPI 判响应含 `processQueryKey` 或 `requestId` | `:397-403`、`:433-434` |
| 推送元数据 | `webhook_url`、`context_token`、`response_url` 在 `EPHEMERAL_PUSH_META` 中，推送时被剥离 | `src/octop_gateway/push_routing.py:8-28` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `_send_text` | `BaseChannel.reply_text` / `push_text` | [`business/wf-inbound-processing.md`](../../business/wf-inbound-processing.md) | `src/octop_gateway/channel.py:447-457`、`:526-534` |
| `_send_via_webhook` | `_send_text`（`meta["webhook_url"]` 存在时） | 回复态 | `src/octop_gateway/channels/dingtalk.py:308-309` |
| `_send_via_openapi` | `_send_text`（无 webhook 时） | 主动单聊 | `src/octop_gateway/channels/dingtalk.py:311` |
| `_send_media_message` | `_send_media` | 媒体回复 | `:350`、`:353`、`:356` |
| `fetch_remote_media` | `BaseChannel.load_media_bytes` 的 `url` 分支 | 入站媒体 | `src/octop_gateway/channel.py:607-669` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / `METHOD Path` | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `_send_via_webhook(webhook_url, text)` | `POST <session webhook>` | 写 | 不重试 | `src/octop_gateway/channels/dingtalk.py:373-405` |
| 2 | `_send_via_openapi(subject_id, text, meta)` | `POST /v1.0/robot/oToMessages/batchSend` | 写 | 不重试 | `:407-436` |
| 3 | `_send_media_message(subject_id, media_type, media_id, meta, *, filename="")` | `POST /v1.0/robot/oToMessages/batchSend` 或 `/v1.0/robot/groupMessages/send` | 写 | 群/单聊按 `conversation_type` 分流 | `:438-523` |
| 4 | `fetch_remote_media(url)` | `POST /v1.0/robot/messageFiles/download` + `GET <downloadUrl>` | 读 | `raise_for_status()` | `:529-555` |
| 5 | `_upload_to_dingtalk(part, media_type)` | `POST <_OAPI_BASE>/media/upload?access_token=...&type=...` multipart | 写 | 不重试 | `:557-589` |
| 6 | `_send_content` / `_send_media` | 组合上述方法 | 写 | 媒体逐条 | `:313-371` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `_send_via_webhook`（`src/octop_gateway/channels/dingtalk.py:373-405`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `msgtype` | `str` | 必填 | `len(text) > 3500` 时 `"text"`，否则 `"markdown"` | 长度阈值 `3500` 分支 | `:380-387` |
| `text.content` | `str` | 仅超长分支 | — | 原始文本 | `:383` |
| `markdown.title` | `str` | 仅未超长分支 | `"Octop"` 固定值 | 常量 | `:389` |
| `markdown.text` | `str` | 仅未超长分支 | — | 原始文本 | `:390` |
| `errcode`（返回） | `int` | — | `data.get("errcode", 0)` | `!= 0` 记 `logger.error` 输出 `errcode`/`errmsg` | `:397-403` |
| `errmsg`（返回） | `str` | — | 缺省 `"unknown"` | 仅日志 | `:402` |

### 4.2 `_send_via_openapi`（`src/octop_gateway/channels/dingtalk.py:407-436`）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `robotCode` | `str` | 必填 | — | `self._config.effective_robot_code` | `:424` |
| `userIds` | `list[str]` | 必填 | — | `[subject_id]` | `:425` |
| `msgKey` | `str` | 必填 | 超长 `"sampleText"`，否则 `"sampleMarkdown"` | 长度阈值 3500 | `:416-421` |
| `msgParam` | `str`（JSON 编码） | 必填 | — | `json.dumps({"content": text})` 或 `json.dumps({"title": "Octop", "text": text})` | `:418`、`:421`、`:427` |
| `processQueryKey` / `requestId`（返回） | `str` | — | — | 两者全缺判失败并记 `logger.error` | `:433-434` |

### 4.3 `_send_media_message` 群聊分支（`src/octop_gateway/channels/dingtalk.py:481-499`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `robotCode` | `str` | 群聊必填 | `effective_robot_code` | `:488` |
| `openConversationId` | `str` | 群聊必填 | `meta["conversation_id"] or subject_id`，空则抛 `RuntimeError` | `:483-485`、`:489` |
| `msgKey` | `str` | 必填 | `msg_key_map` 映射：`image→sampleImageMsg`、`file→sampleFile`、`voice→sampleAudio`（`:456-461`） | `:490` |
| `msgParam` | `str`（JSON） | 必填 | image `{"photoURL": media_id}`；file `{"mediaId", "fileName", "fileType"}`；其它 `{"mediaId": media_id}` | `:464-476`、`:491` |
| `is_group` 判定 | `bool` | — | `str(meta.get("conversation_type", "1")) != "1"` | `:481` |

### 4.4 媒体下载与上传（`src/octop_gateway/channels/dingtalk.py:529-589`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `downloadCode` | `str` | 非 http 标识符时 | 直接把 `url` 当 downloadCode | `:542` |
| `robotCode` | `str` | 必填 | `effective_robot_code` | `:543` |
| `downloadUrl`（返回） | `str` | — | 必须以 `http://`/`https://` 开头，否则抛 `RuntimeError` | `:548-550` |
| `type` / `media`（form） | `str` / `bytes` | 上传必填 | `aiohttp.FormData()`，`type=media_type`，`media=bytes`，文件名 `_upload_filename` | `:570-577` |
| `media_id`（返回） | `str` | — | 缺失抛 `RuntimeError(f"DingTalk media upload failed: {errmsg}")` | `:582-585` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| webhook `errcode != 0` | 发送失败 | 仅 `logger.error`，不抛异常、不重试 | `:397-403` |
| OpenAPI 无 `processQueryKey`/`requestId` | 发送失败 | 记 `logger.error`（单聊）或抛 `RuntimeError`（群聊 `:497-498`） | `:433-434`、`:497-498` |
| `aiohttp.ClientError` / `TimeoutError` / `JSONDecodeError` | 网络/解析失败 | 捕获记 `logger.exception`；媒体路径包装为 `RuntimeError` | `:404-405`、`:435-436`、`:500-503` |
| `downloadUrl` 非法 | 下载解析失败 | `RuntimeError("DingTalk message file response missing a valid downloadUrl")` | `:550` |
| 媒体发送整体异常 | — | `_send_media` 降级为 `[Attachment: <url>]` 或 `(local upload failed)` 文本 | `:363-371` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改 `msgKey`/`msgParam` 映射**：同步 `src/octop_gateway/channels/dingtalk.py:456-476` 的 `msg_key_map` 与三处 `json.dumps`，`msgParam` 必须是字符串；改动回归 `tests/channels/test_dingtalk.py`。
- **改 3500 长度阈值**：`:380` 与 `:416` 两处独立硬编码，必须成对修改，否则 webhook 与 OpenAPI 分支不一致。
- **新增一次性元数据**：核对 `src/octop_gateway/push_routing.py:8-28`（`webhook_url`、`context_token` 已登记），推送态漏删会让定时任务误走会话 webhook。
- **表格降级**：钉钉出站未强制转纯文本，但 QQ 与微信 iLink 走 `convert_tables_to_plain`（`src/octop_gateway/format_tables.py:122-124`），新增内容类型需评估。
- **必跑回归**：`pytest tests/channels/test_dingtalk.py tests/test_format_tables.py`。

其余 11 个下游契约见 [`../index.md`](../index.md)，配置键见 [`../../contracts/configuration.md`](../../contracts/configuration.md)。
