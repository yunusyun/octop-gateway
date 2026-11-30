---
kind: downstream-contract
scope: telegram-bot-api
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/telegram/channel.py, src/octop_gateway/channels/telegram/delivery.py, src/octop_gateway/channels/telegram/policy.py, src/octop_gateway/channels/telegram/interaction.py]
symbols: [TelegramChannel, _send_text, _send_rich_table, _send_content, _media_source, RequestScheduler, request, formatting_error, Interactions, should_accept_message]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Telegram Bot API（PTB SDK）

`TelegramChannel`（`src/octop_gateway/channels/telegram/channel.py:115`）基于 `python-telegram-bot` 长轮询收消息，出站主要走 PTB `Bot` 方法，**本仓不手写 HTTP 请求字典**，而是以关键字参数形式组装 SDK 调用；唯一的自定义字典是原生富表的 `do_api_request` 载荷。本页展开全部方法级参数字典与返回解包键；公共底座见 [`../index.md`](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_gateway/channels/telegram/channel.py` + `delivery.py`/`policy.py`/`interaction.py` | 业务参数组装与返回解包层 |
| 底层传输 | `python-telegram-bot` `Bot.*`，统一经 `delivery.request` 包装 | `src/octop_gateway/channels/telegram/delivery.py:87-119` |
| 鉴权 | PTB `Application` 持有 bot_token，`RequestScheduler` 不管鉴权 | `src/octop_gateway/channels/telegram/channel.py:169-218` |
| 公共请求信封 | SDK kwargs；`send_message` 用 `chat_id`/`text`/`parse_mode="HTML"` | `:575-581` |
| 下游成功判定 | SDK 正常返回即成功；`BadRequest` 仅在 `formatting_error` 为真时降级纯文本重发 | `:582-595`、`src/octop_gateway/channels/telegram/delivery.py:122-127` |
| 速率调度 | `RequestScheduler` 每 bot 30 req/s、每会话 1 req/s，`max_chats=1000` | `src/octop_gateway/channels/telegram/delivery.py:18-56` |
| 入站准入纯函数 | `should_accept_message`（`src/octop_gateway/channels/telegram/policy.py:42-115`）、`parse_id_list`（`:10-39`）、`strip_own_mention`（`:118-125`） | 媒体下载前判定 allowlist 与激活 |
| 一次性回调能力 | `Callback` / `Interactions`（`src/octop_gateway/channels/telegram/interaction.py:13-72`），TTL 300 秒、`pending` 上限 1000 | 选择按钮与 Stop 控制 |
| 文件上限 | `_TELEGRAM_MAX_FILE_SIZE_BYTES` 50 MB；相册单批 10 个 | `src/octop_gateway/channels/telegram/channel.py:715`、`:648` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `_send_text` | `BaseChannel.reply_text` / `push_text` | [`business/wf-inbound-processing.md`](../../business/wf-inbound-processing.md) | `src/octop_gateway/channel.py:447-457`、`:526-534` |
| `_send_rich_table` | `_send_text`（`has_gfm_table(text)` 为真） | 表格富文本 | `src/octop_gateway/channels/telegram/channel.py:564-565` |
| `_send_content` | `reply_content` / `push_message` | 富媒体回复 | `src/octop_gateway/channel.py:461-469`、`:508-524` |
| `Interactions.register` / `invoke` | 选择按钮与 Stop 控制 | 交互回调 | `src/octop_gateway/channels/telegram/interaction.py:32-47`、`:49-72` |
| `should_accept_message` | 入站准入（媒体下载前） | [`business/wf-group-admission.md`](../../business/wf-group-admission.md) | `src/octop_gateway/channels/telegram/policy.py:42-115` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / SDK 方法 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `_send_text(subject, text)` | `Bot.send_message` | 写 | `formatting_error` 时纯文本重发一次 | `src/octop_gateway/channels/telegram/channel.py:557-599` |
| 2 | `_send_rich_table(subject, text, state)` | `Bot.do_api_request("sendRichMessage"/"editMessageText")` | 写 | 仅显式 `BadRequest`/`EndPointNotFound`/`InvalidToken` 回退，网络失败不重发 | `:601-636` |
| 3 | `_send_content(subject, parts)` | `Bot.send_media_group` / `_send_media` | 写 | 相册单批 10，组发送结果不明确不回退 | `:638-705` |
| 4 | `_send_media(subject, media)` | `send_photo`/`send_video`/`send_document`/`_send_audio` | 写 | 无源时发 `[label (upload unavailable)]` | `:724-742` |
| 5 | `request(method, *, scheduler, **kwargs)` | 任意 PTB 方法 | — | 仅 `RetryAfter` 最多 3 次，`seconds > 30` 或不可恢复立即抛 | `src/octop_gateway/channels/telegram/delivery.py:87-119` |
| 6 | `should_accept_message(message, ...)` | 纯函数准入 | 读 | 无 | `src/octop_gateway/channels/telegram/policy.py:42-115` |
| 7 | `Interactions.register/invoke` | 一次性回调能力 | 读/写 | TTL 300 秒、`pending` 上限 1000 | `src/octop_gateway/channels/telegram/interaction.py:32-72` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `_send_text` → `Bot.send_message`（`src/octop_gateway/channels/telegram/channel.py:573-595`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `chat_id` | `int` | 必填 | — | `int(subject.metadata.get("chat_id") or subject.subject_id)` | `:560`、`:577` |
| `text` | `str` | 必填 | — | `split_telegram_html(markdown_to_telegram_html(text), limit=4000)` 产出的 HTML 片段 | `:573`、`:578` |
| `parse_mode` | `str` | HTML 分支必填 | `"HTML"` 固定值 | 常量 | `:579` |
| `**self._send_options(subject, text=True)` | `dict` | 必填 | — | 含话题/引用/静默/保护内容等平台选项 | `:580` |
| `text`（纯文本降级） | `str` | `formatting_error(BadRequest)` 为真 | — | `split_telegram_html` 的 `plain` 配对值，不带 `parse_mode` | `:586-591` |
| `state.delivery_failed`（本地状态） | `bool` | — | — | `NetworkError` 时置 `True` 阻止后续发送 | `:592-599` |

### 4.2 `_send_rich_table` 自定义字典（`:601-621`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `chat_id` | `int` | 必填 | `int(subject.metadata.get("chat_id") or subject.subject_id)` | `:603`、`:608` |
| `rich_message.markdown` | `str` | 必填 | 原始含 GFM 表格文本 | `:608` |
| `message_id` | `int` | 仅 `in_place` 编辑分支 | `state["message_id"]` | `:609-610` |
| `reply_markup` | `InlineKeyboardMarkup([])` | 仅 `in_place` | 空键盘收起旧按钮 | `:611` |
| `endpoint` | `str` | 必填 | `in_place` 为 `"editMessageText"`，否则 `"sendRichMessage"` | `:612-615` |
| `**self._send_options(subject)` | `dict` | 非 `in_place` | 平台选项经 `data.update` 合并 | `:614` |

### 4.3 `_send_content` 相册与 `_media_source`（`:638-722`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `media` | `list[InputMedia*]` | 相册必填 | `InputMediaPhoto`/`Video`/`Audio`/`Document` 按 `ContentPart` 类型选，`media=source` | `:664-673` |
| `chat_id` | `int` | 必填 | 同 §4.1 | `:679` |
| `**self._send_options(subject)` | `dict` | 必填 | 平台选项 | `:681` |
| `source`（`_media_source` 返回） | `BytesIO` 或 `str` | 必填 | 有 `data`/`local_path`/`telegram-file://` 时 `load_media_bytes` → `BytesIO(data)`，`stream.name` 取 `filename`；否则返回 URL（补 `https:`） | `:707-722` |
| `_TELEGRAM_MAX_FILE_SIZE_BYTES` | 常量 | — | `len(data) > 上限` 抛 `ValueError("Telegram upload exceeds 50 MB")` | `:715-716` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `RetryAfter.retry_after` | `timedelta \| float` | `seconds > 30` 或 `attempt == 2` 或 `not recoverable` 直接抛；否则 `stream.seek(position)` 复位上传流后 `sleep` 重试 | `src/octop_gateway/channels/telegram/delivery.py:107-118` |
| `TelegramError.message` | `str` | `sanitized_errors` 用正则把 URL 替换为 `[redacted URL]`、长 token 替换为 `[redacted token]` 后原类型重抛 | `src/octop_gateway/channels/telegram/delivery.py:60-68` |
| `BadRequest` 文本 | `str` | `formatting_error` 匹配 `parse entities`/`unsupported start tag`/`can't find end`/`entity byte offset` 才允许纯文本重发 | `src/octop_gateway/channels/telegram/delivery.py:122-127` |
| `step["ok"]` / `error`（Slack/PTB 通用） | — | 本仓 PTB 路径主要靠异常类型判定，无统一 `ok` 解包 | `src/octop_gateway/channels/telegram/delivery.py:87-119` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `RetryAfter`（429） | 限流 | 最多 3 次、总延迟 ≤30 秒、需上传流可 `seek` 复位才重试，否则原异常抛 | `src/octop_gateway/channels/telegram/delivery.py:101-118` |
| `NetworkError` | 网络不确定 | 置 `state["delivery_failed"]=True` 并抛，**不重发**避免重复消息 | `src/octop_gateway/channels/telegram/channel.py:592-599`、`:625-628` |
| `BadRequest` 且 `formatting_error` | HTML 解析失败 | 去掉 `parse_mode` 用 `plain` 重发一次 | `:582-591` |
| `BadRequest`/`EndPointNotFound`/`InvalidToken`（富表） | 端点不支持 | `_send_rich_table` 返回 `False`，交回 `_send_text` 走对齐文本 | `:622-624` |
| `ValueError`/`RuntimeError`/`OSError`（媒体源） | 附件不可用 | 发送 `[label (upload unavailable)]` 文本标记 | `:732-734` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改 `_send_options` 返回键**：影响 `send_message`、`send_media_group`、`_send_media` 与富表 `data.update`，必须同步 `tests/channels/test_telegram_presentation.py` 与 `test_telegram_integration.py`。
- **改 4000/50MB/10 阈值**：分别位于 `src/octop_gateway/channels/telegram/channel.py:573`、`:715`、`:648`，改动需回归 `tests/channels/test_telegram_photo_mime.py` 与 `test_telegram_formatting.py`。
- **改重试策略**：`src/octop_gateway/channels/telegram/delivery.py:87-119` 是唯一重试点；`README.md:88` 明确「模糊网络失败不重发」，新增重试必须保持「仅显式拒绝」边界。
- **改回调 TTL/上限**：`Interactions.register`（`src/octop_gateway/channels/telegram/interaction.py:32-47`）默认 `ttl=300`、`pending` 上限 1000；`settle=False` 用于流式 Stop 控制，清理由流式生命周期负责（`README.md:92`）。
- **准入纯函数**：`should_accept_message`（`src/octop_gateway/channels/telegram/policy.py:42-115`）在媒体下载前运行，改 allowlist/激活规则需同步 `docs/inbound-admission.md:50-62` 与 `tests/channels/test_telegram_activation.py`。
- **必跑回归**：`pytest tests/channels/test_telegram.py tests/channels/test_telegram_formatting.py tests/channels/test_error_delivery.py`。

其余 11 个下游契约见 [`../index.md`](../index.md)，调度器与限流细节见 [`../../architecture/media-and-transport.md`](../../architecture/media-and-transport.md)。
