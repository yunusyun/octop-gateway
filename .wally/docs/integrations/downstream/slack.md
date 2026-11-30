---
kind: downstream-contract
scope: slack-web-api
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/slack.py, src/octop_gateway/push_routing.py]
symbols: [SlackChannel, _send_text, _upload_file_v2, _api_url, _resolve_target, _send_media]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Slack Web API

`SlackChannel`（`src/octop_gateway/channels/slack.py:190`）支持 Socket Mode 与 HTTP Events API 入站，出站经 Slack Web API：`chat.postMessage` 发文本、files v2 三步流程上传附件。本页展开全部请求字典键与返回解包键；公共底座见 [`../index.md`](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_gateway/channels/slack.py` | 业务参数字典组装与返回解包层 |
| 底层传输 | `BaseChannel._ensure_http()` 的 `aiohttp`，可走 `_proxy()` | `src/octop_gateway/channel.py:408-433`、`src/octop_gateway/channels/slack.py:1227` |
| 鉴权头 | `Authorization: Bearer <bot_token>`、`Content-Type: application/json; charset=utf-8` | `src/octop_gateway/channels/slack.py:1210-1213` |
| API 基址 | `self._api_url("<method>")` 拼接 | `:1224`、`:1292`、`:1328` |
| 公共请求信封 | `POST JSON {"channel": ..., "text": ...}`，线程追加 `thread_ts` | `:1215-1222` |
| 下游成功判定 | `resp.raise_for_status()` 且 `data.get("ok")`，否则抛 `RuntimeError(f"Slack ... failed: {error}")` | `:1229-1233`、`:1299-1300`、`:1335-1336` |
| 文本分块 | `split_slack_text(text, limit=_SLACK_MAX_MESSAGE_LEN)` | `:1208` |
| 推送元数据回填 | `_enrich_push_metadata`（`:232`）、`alias_subject_fields` | `src/octop_gateway/push_routing.py:31-41` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `_send_text` | `BaseChannel.reply_text` / `push_text` | [`business/wf-inbound-processing.md`](../../business/wf-inbound-processing.md) | `src/octop_gateway/channel.py:447-457`、`:526-534` |
| `_send_content` | `reply_content` / `push_message` | 富媒体回复 | `src/octop_gateway/channel.py:461-469`、`:508-524` |
| `_upload_file_v2` | `_send_media` | 附件上传 | `src/octop_gateway/channels/slack.py:1260-1266` |
| `_preprocess_inbound` / `_process_inbound` 覆写 | `BaseChannel.handle_inbound` | 流式与准入 | `src/octop_gateway/channel.py:878-885`、`:948` |
| `_enrich_push_metadata` | `resolve_push_subject` | [`business/wf-proactive-push.md`](../../business/wf-proactive-push.md) | `src/octop_gateway/channel.py:493` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / `METHOD Path` | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `_send_text(subject, text)` | `POST chat.postMessage` | 写 | 逐 chunk 发送，首块可 `reply_broadcast` | `src/octop_gateway/channels/slack.py:1203-1236` |
| 2 | `_upload_file_v2(*, channel_id, thread_ts, raw_bytes, filename, mime_type)` | `files.getUploadURLExternal` → `POST <upload_url>` → `files.completeUploadExternal` | 写 | 三步固定顺序，失败不自动重试 | `:1273-1339` |
| 3 | `_send_content(subject, parts)` | 文本 + 逐个 `_send_media` | 写 | 媒体逐条 | `:1238-1244` |
| 4 | `_send_media(subject, media)` | `load_media_bytes` → `_upload_file_v2` | 写 | 失败降级为 `[label]` 文本 | `:1246-1271` |
| 5 | `fetch_remote_media(url)` | `GET <url>`（私有文件注入 Bearer） | 读 | `raise_for_status()` | `:1341` |
| 6 | `_api_url(method)` | 纯函数拼接 | 读 | 无 | `:1224` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `_send_text` → `chat.postMessage`（`src/octop_gateway/channels/slack.py:1203-1236`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `channel` | `str` | 必填 | — | `_resolve_target(subject)` 返回 `channel_id` | `:1206`、`:1216` |
| `text` | `str` | 必填 | — | `split_slack_text` 产出的单个 chunk | `:1208`、`:1217` |
| `thread_ts` | `str` | 有线程时 | — | `_resolve_target` 返回的 `thread_ts` | `:1219-1220` |
| `reply_broadcast` | `bool` | `thread_ts` 且 `_should_broadcast_reply` 且 `idx == 0` | `True` | 仅首块广播 | `:1221-1222` |
| `Authorization`（header） | `str` | 必填 | — | `Bearer <bot_token>` | `:1211` |
| `Content-Type`（header） | `str` | 必填 | `application/json; charset=utf-8` | 常量 | `:1212` |
| `proxy` | `str \| None` | 可选 | — | `self._proxy()` | `:1227` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `ok` | `bool` | 非真时取 `data.get("error", "unknown_error")` 抛 `RuntimeError` | `:1230-1233` |
| `error` | `str` | 仅错误信息进异常 | `:1232` |
| HTTP status | `int` | `resp.raise_for_status()` 非 2xx 直接抛 | `:1229` |

### 4.2 `_upload_file_v2` 三步流程（`:1273-1339`）

| 步骤 | 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| 1 | `filename` / `length`（form data） | `str` | 必填 | `filename`、`str(len(raw_bytes))` | `:1287-1290` |
| 1 返回 | `ok` / `upload_url` / `file_id` | `bool`/`str` | 必填 | 三者任一缺失抛 `RuntimeError` | `:1298-1303` |
| 2 | `Content-Type: <mime_type>` + raw body | `str`/`bytes` | 必填 | `mime_type or "application/octet-stream"`，body 为 `raw_bytes` | `:1306-1312` |
| 3 | `files` | `list[dict]` | 必填 | `[{"id": file_id, "title": filename}]` | `:1316-1317` |
| 3 | `channel_id` | `str` | 必填 | 入参 | `:1318` |
| 3 | `thread_ts` | `str` | 有线程时 | 入参 | `:1320-1321` |
| 3 返回 | `ok` / `error` | `bool`/`str` | — | `ok` 非真抛 `RuntimeError` | `:1334-1336` |
| 3 返回 | `file_id` | `str` | — | 方法返回该 id | `:1339` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `ok` 非真（chat.postMessage） | 业务失败 | `RuntimeError(f"Slack chat.postMessage failed: {err}")` | `:1232-1233` |
| `ok` 非真或缺 `upload_url`/`file_id` | 上传 URL 获取失败 | `RuntimeError(f"Slack files.getUploadURLExternal failed: {error}")` | `:1299-1300` |
| `ok` 非真（completeUploadExternal） | 完成上传失败 | `RuntimeError(f"Slack files.completeUploadExternal failed: {error}")` | `:1335-1336` |
| `load_media_bytes` 异常 | 媒体字节不可用 | 记 warning 并发送 `[label]` 文本 | `:1249-1254` |
| `_upload_file_v2` 异常 | 上传失败 | 记 warning 并发送 `[label]` 文本 | `:1268-1271` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改 `chat.postMessage` 字典**：同步 `src/octop_gateway/channels/slack.py:1215-1222` 与 `_resolve_target`/`_should_broadcast_reply`，并更新 [`../topology-and-mapping.md`](../topology-and-mapping.md) 场景 A；回归 `tests/channels/test_slack.py`。
- **改三步上传**：`files.getUploadURLExternal` → `upload_url` → `files.completeUploadExternal` 顺序固定，第二步的 `raw_bytes` 已被 PTB 风格逻辑消费思维不适用此处，但流不可二次读，重试必须重新准备字节。
- **改分块长度**：`_SLACK_MAX_MESSAGE_LEN` 与 `split_slack_text`（`:1208`）联动；`thread_ts`/`reply_broadcast` 依赖 `_mark_thread_participated`（`:1234-1235`）记录参与状态。
- **改鉴权/代理**：`_proxy()` 与 header 构造（`:1210-1213`）影响 Socket Mode 之外的所有 HTTP 调用；`proxy` 参数在 `:1227`/`:1295`/`:1311`/`:1331` 四处传递。
- **准入与群策略**：`_preprocess_inbound`（`:759`）、`_process_inbound`（`:969`）覆写与 `docs/inbound-admission.md:15-18` 的「Discord 默认关闭群 ingestion」表述需一致；Slack 侧 `group_context` 开关由插件设置驱动。
- **必跑回归**：`pytest tests/channels/test_slack.py tests/channels/test_error_delivery.py`。

其余 11 个下游契约见 [`../index.md`](../index.md)，全仓错误码字典见 [`../../contracts/error-codes.md`](../../contracts/error-codes.md)。
