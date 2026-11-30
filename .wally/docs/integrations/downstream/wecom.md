---
kind: downstream-contract
scope: wecom-aibot
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/wecom.py, src/octop_gateway/push_routing.py, src/octop_gateway/channel.py]
symbols: [WeComChannel, _send_text, _send_content, _send_media, reply_stream, _wecom_media_type_and_filename]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：企业微信 AIBot SDK 与 response_url

`WeComChannel`（`src/octop_gateway/channels/wecom.py:69`）经 `wecom_aibot_sdk` WebSocket 收 `message` 事件（`:153`），出站按「流式回复 → response_url webhook → 主动 send_message」三级优先级降级（`:174-245`）。本页展开三种路径各自组装的完整请求字典键；公共底座见 [`../index.md`](../index.md)，降级顺序见 [`../topology-and-mapping.md`](../topology-and-mapping.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_gateway/channels/wecom.py` | 业务参数字典组装与返回解包层 |
| 底层传输 | `wecom_aibot_sdk` WS 客户端 + `BaseChannel._ensure_http()` | `src/octop_gateway/channels/wecom.py:153`、`src/octop_gateway/channel.py:408-433` |
| 鉴权 | SDK 内部持有 bot 凭据；`response_url` 自带临时签名，无需额外 header | `src/octop_gateway/channels/wecom.py:204-208` |
| 公共请求信封 | webhook `POST JSON {"msgtype": "text", "text": {"content": text}}` | `src/octop_gateway/channels/wecom.py:207` |
| 主动消息信封 | SDK `send_message(chat_id, {"msgtype": "markdown", "markdown": {"content": text}})` | `src/octop_gateway/channels/wecom.py:237-240` |
| 下游成功判定 | webhook `resp.status == 200`；SDK 方法不返码，异常即失败 | `src/octop_gateway/channels/wecom.py:209-215`、`:242-245` |
| 推送元数据回填 | `_enrich_push_metadata` 用 `alias_subject_fields(out, subject.subject_id, "chat_id")` | `src/octop_gateway/channels/wecom.py:169-172` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `_send_text` | `BaseChannel.reply_text` → `_process_inbound` | [`business/wf-inbound-processing.md`](../../business/wf-inbound-processing.md) | `src/octop_gateway/channel.py:447-457` |
| `_send_content` | `reply_content` / `push_message` | 回复与主动推送 | `src/octop_gateway/channel.py:461-469`、`:508-524` |
| `_send_media` | `_deliver_event` 的 `reply_media` | 富媒体回复 | `src/octop_gateway/channel.py:1286-1287` |
| `_enrich_push_metadata` | `resolve_push_subject` | [`business/wf-proactive-push.md`](../../business/wf-proactive-push.md) | `src/octop_gateway/channel.py:493` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / 方法 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `_send_text(subject, text)` | `reply_stream` / webhook / `send_message` 三选一 | 写 | 三级降级，每级失败才进下一级 | `src/octop_gateway/channels/wecom.py:174-245` |
| 2 | `_send_content(subject, parts)` | 文本走 `_send_text`，媒体逐个 `_send_media` | 写 | 媒体逐条发送 | `:247-255` |
| 3 | `_send_media(subject, media)` | `upload_media` → `reply_media` / `send_media_message` | 写 | 异常时降级为 URL 文本或失败标记 | `:257-289` |
| 4 | `_wecom_media_type_and_filename(media)` | 纯函数类型映射 | 读 | 无 | `:291-294` |
| 5 | `_process_inbound(message, subject)` | 流式适配覆写 | 写 | 首 token 超时在覆写内处理 | `:366` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 一级：`reply_stream`（`src/octop_gateway/channels/wecom.py:186-198`）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `frame` | SDK frame 对象 | `ws_client` 且 `frame` 均存在 | — | `meta["_frame"]`，来自本次上行，`strip_ephemeral_push_meta` 在推送态会剥离 | `:181-186` |
| `stream_id` | `str` | 必填 | — | `generate_req_id("him")` | `:190` |
| `content` | `str` | 必填 | — | 待发送文本 | `:194` |
| `finish` | `bool` | 必填 | `True` 固定值 | 一次性收尾 | `:195` |

### 4.2 二级：response_url webhook（`src/octop_gateway/channels/wecom.py:204-216`）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `msgtype` | `str` | 必填 | `"text"` 固定值 | 常量字面量 | `:207` |
| `text.content` | `str` | 必填 | — | 待发送文本 | `:207` |
| `timeout`（ClientTimeout） | `float` | 必填 | `total=10` | `aiohttp.ClientTimeout(total=10)` | `:208` |
| `resp.status`（返回） | `int` | — | — | `== 200` 记 debug；否则读 body 前 200 字并抛 `RuntimeError("WeCom response_url failed: HTTP <status>")` | `:209-215` |

### 4.3 三级：主动 `send_message`（`src/octop_gateway/channels/wecom.py:223-245`）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `chat_id`（位置参数） | `str` | 必填 | — | `meta["chat_id"] or subject.subject_id`，空则抛 `RuntimeError` | `:230-234` |
| `msgtype` | `str` | 必填 | `"markdown"` 固定值 | 常量字面量 | `:239` |
| `markdown.content` | `str` | 必填 | — | 待发送文本 | `:239` |

### 4.4 媒体上传与投递（`src/octop_gateway/channels/wecom.py:264-280`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `upload_media(data, type=, filename=)` 返回 `media_id` | `str` | 必填 | `load_media_bytes(media)` 取字节；`_wecom_media_type_and_filename` 给 `type`/`filename`；缺失 `media_id` 抛 `RuntimeError` | `:264-270` |
| `reply_media(frame, media_type, media_id)` | 位置参数 | 有 `frame` 时 | 原生回复媒体 | `:272-275` |
| `send_media_message(chat_id, media_type, media_id)` | 位置参数 | 无 `frame` 时 | 主动媒体，`chat_id` 空抛错 | `:277-280` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `reply_stream` 抛任意 `Exception` | SDK 流式回复失败 | 记 `logger.exception` 后继续尝试 `response_url`（SDK 无稳定异常层级，故宽捕获） | `:199-201` |
| webhook `status != 200` | webhook 拒绝 | `RuntimeError("WeCom response_url failed: HTTP <status>")` | `:214-215` |
| `aiohttp.ClientError` / `TimeoutError` | 网络失败 | `RuntimeError("WeCom response_url send failed")` | `:219-221` |
| 无 `ws_client` / 无 `chat_id` | 无法主动发送 | `RuntimeError("WeComChannel: no ws_client available...")` / `no chat_id or subject_id` | `:225-234` |
| 媒体 SDK 异常 | 上传或投递失败 | 降级发送 URL 文本或 `(native upload failed)` 标记 | `:281-289` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改 `_send_text` 优先级或字典**：同步检查 `src/octop_gateway/push_routing.py:8-28` 的 `_frame`/`_ws_client`/`response_url` 剥离项 —— 这些键决定回复态与推送态走不同分支，误删会让主动推送误用被动回复路径。
- **改 `msgtype` 结构**：webhook 用 `text.content`、主动用 `markdown.content`，两者字段名不同，不可互换；改动需回归 `tests/channels/test_wecom.py`。
- **新增媒体类型**：改 `_wecom_media_type_and_filename`（`src/octop_gateway/channels/wecom.py:291-294`），并核对 `ImageContent`/`FileContent`/`AudioContent`/`VideoContent` 分支。
- **首 token 超时**：`_process_inbound` 覆写（`:366`）与 `ChannelConstraints.timeout_strategy="placeholder"` 联动，见 [`../../architecture/media-and-transport.md`](../../architecture/media-and-transport.md)。
- **必跑回归**：`pytest tests/channels/test_wecom.py tests/channels/test_error_delivery.py`。

其余 11 个下游契约见 [`../index.md`](../index.md)，错误码全表见 [`../../contracts/error-codes.md`](../../contracts/error-codes.md)。
