---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/utils.py, src/octop_gateway/group_context.py, src/octop_gateway/channels/weixin/types.py, src/octop_gateway/channels/qq/channel.py]
symbols: [ChannelCredentialsError, WeixinAPIError, InboundReceipt, capability_degraded, _filter_outbound_text, _effective_activation]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md]
---

# 错误码、异常传播与降级标识字典

全量归档本仓真实存在的错误类型、异常字面量、下游错误翻译规则与降级标识。**本仓无数字错误码体系，也无 HTTP 状态码映射**；错误以 Python 异常 + 日志 + 布尔降级标记表达，只记录源码字面存在的类型与字符串，严禁虚构编号。排障决策树见 [`../operations/runbook-and-observability.md`](../operations/runbook-and-observability.md)。

## 1. 异常捕获与协议状态映射规则

| 边界位置（`路径:行号`） | 捕获的内部异常类型 | 映射后的对外状态 / 错误结构 | 是否阻断写盘或重试 |
|---|---|---|---|
| `src/octop_gateway/channel.py:1066-1082` | 宿主 `MessageProcessor` 抛任意 `Exception` | 冲刷缓冲后发送固定文案 `An error occurred while processing your message.`（`:1079-1082`） | 阻断该回合；单条坏消息不终止 worker |
| `src/octop_gateway/channel.py:1116-1137` | `text_filter` 抛异常或返回非 `str` | 返回 `None` 抑制原文，记 `inbound text filter failed; reply suppressed`（`:1135`） | Fail-Closed，不消耗限流槽 |
| `src/octop_gateway/channel.py:1139-1156` | `text_filter_finish` 抛异常或返回非 `str` | 返回 `None`，记 `inbound text filter finish failed; reply suppressed`（`:1154`） | Fail-Closed |
| `src/octop_gateway/manager.py:752-764` | `AdmissionHandler` 抛异常或返回非 `bool` | 非 `bool` 抛 `TypeError("admission handlers must return bool")`；异常时普通群消息 fail-closed 认领丢弃 | 命令/私聊/提及保留路由 |
| `src/octop_gateway/manager.py:829-831` | worker 内任意 `Exception` | 记 `logger.exception("Worker error: channel=%s")` 并继续下一轮 | 不终止 worker |
| `src/octop_gateway/utils.py:25-42` | 事件流 `aclose()` 超时/异常 | `Event stream cleanup timed out` / `Event stream cleanup failed` 日志 | 5 秒超时后取消，不阻塞 worker |
| `src/octop_gateway/channels/weixin/api.py:107-125` | HTTP 非 200 / JSON 解析失败 / `errcode`/`ret` 非 0 | 抛 `WeixinAPIError(ret=..., errcode=..., errmsg=...)` | 阻断发送，不自动重试 |
| `src/octop_gateway/channels/telegram/delivery.py:101-118` | `RetryAfter`（429） | 最多 3 次、总延迟 ≤30 秒、需上传流可 `seek`；否则原异常抛 | 仅显式拒绝才重试 |

## 2. 对外接口与领域层错误全表

| 错误码 / 异常类型 / 关键错误前缀 | 状态码 | 产出函数与精确源码行（`路径:行号`） | 精确触发条件 | 调用方或排障处置动作 |
|---|---|---|---|---|
| `ChannelCredentialsError`（`ValueError` 子类，带 `kind`/`missing`） | 无 | `src/octop_gateway/channel.py:203-213`；`src/octop_gateway/manager.py:538`、`:643` | `missing_credentials()` 返回非空 | 补齐 `required_credentials` 字段后重建 Config |
| `ValueError("Channel not found: <id>")` | 无 | `src/octop_gateway/manager.py:352`、`:364`、`:380`、`:901` | `push_*`/`run_in_session`/`push_to_all` 的 `channel_id` 不存在 | 先 `get_channel` 确认已注册 |
| `ValueError("session_key must not be empty")` | 无 | `src/octop_gateway/manager.py:383` | `run_in_session` 的 `session_key.strip()` 为空 | 传入非空会话键 |
| `ValueError("Channel already exists: <id>")` | 无 | `src/octop_gateway/manager.py:663` | `_register_channel` 时 `channel_id` 冲突 | 换 ID 或先 `remove_channel` |
| `ValueError("Unknown channel_type '<kind>'. Available: ...")` | 无 | `src/octop_gateway/manager.py:532`、`:569`、`:630` | 传入未注册 kind | 核对 `registered_channel_kinds()` |
| `ValueError("Cannot merge empty message list")` | 无 | `src/octop_gateway/utils.py:95-96` | `merge_messages([])` | 调用方保证至少 1 条 |
| `ValueError("load_media_bytes called on TextContent")` | 无 | `src/octop_gateway/channel.py:622` | 对纯文本 part 取字节 | 先用 `extract_media` 过滤 |
| `ValueError(f"Invalid base64 in ContentPart.data: {exc}")` | 无 | `src/octop_gateway/channel.py:631` | `data` 非合法 base64 | 修正内联载荷编码 |
| `ValueError(f"ContentPart has no data/local_path/url: {part}")` | 无 | `src/octop_gateway/channel.py:650` | 三源全空 | 补齐媒体来源或降级文本 |
| `ValueError(f"{name} must be a boolean")` / `owner_ids must be a list of non-empty sender IDs` | 无 | `src/octop_gateway/group_context.py:69`、`:75` | 群策略配置类型非法 | 按 `GroupContextConfig.from_dict` 约束填值 |
| `TypeError("admission handlers must return bool")` | 无 | `src/octop_gateway/manager.py:755` | 钩子返回非 bool | 钩子显式返回 `True`/`False` |
| `TypeError("inbound text filter must return str")` / `... finish must return str` | 无 | `src/octop_gateway/channel.py:1133`、`:1152` | 过滤器返回非 str | 被上层捕获并抑制原文 |
| `FileNotFoundError(f"Media not found: {key}")` | 无 | `src/octop_gateway/media.py:68` | `FileSystemMediaBackend.read` 键不存在 | 确认 `save` 已写入且 key 一致 |
| `WeixinAPIError`（带 `ret`/`errcode`/`errmsg`） | 无 | `src/octop_gateway/channels/weixin/types.py:105-117` | iLink `ret`/`errcode` 非 0 或 HTTP 非 200 | 按 `errmsg` 排查 token/会话/权限 |
| `ValueError("bridge_url is required")` / `must be a valid http:// or https:// URL` | 无 | `src/octop_gateway/channels/whatsapp.py:258`、`:261` | WAHA/Evolution 配置缺 bridge_url 或协议非法 | 补齐合法 URL |
| `ValueError("protobuf varint too long")` / `truncated protobuf varint` / `unsupported protobuf wire type N` | 无 | `src/octop_gateway/channels/yuanbao/protocol.py:476-496` | 元宝二进制帧畸形 | 核对协议字段号与服务端版本 |

## 3. 下游错误码 → 本仓错误翻译矩阵（Downstream Error Translation）

| 下游系统 | 下游原始错误码 / HTTP 状态 | 本仓拦截位置（`路径:行号`） | 翻译后的本仓错误码 / 降级返回值 |
|---|---|---|---|
| 飞书 | `code != 0` | `src/octop_gateway/channels/feishu.py:936-943`（发送）、`:991-992`（图片上传）、`:1032-1033`（文件上传） | 发送仅记 `logger.error` 返回整包；上传抛 `RuntimeError("Feishu ... failed: <msg>")` |
| 钉钉 | webhook `errcode != 0`；OpenAPI 缺 `processQueryKey`/`requestId` | `src/octop_gateway/channels/dingtalk.py:397-403`、`:433-434`、`:497-498` | 记 `logger.error`；群媒体路径抛 `RuntimeError` |
| 企业微信 | webhook `status != 200` | `src/octop_gateway/channels/wecom.py:209-215` | `RuntimeError("WeCom response_url failed: HTTP <status>")` |
| QQ v2 | `status` 非 `(200,201,202,204)`；Markdown 拒绝码 `304036`/`40034127` | `src/octop_gateway/channels/qq/channel.py:1576-1584`、`:510-515` | 一般失败抛 `RuntimeError`；仅两个明确拒绝码降级为 `msg_type=0` 纯文本重发一次 |
| 微信 iLink | `ret`/`errcode` 非 0、HTTP 非 200 | `src/octop_gateway/channels/weixin/api.py:107-137` | `WeixinAPIError(ret=..., errcode=..., errmsg=...)` |
| Telegram | `RetryAfter`（429）、`BadRequest`、`NetworkError` | `src/octop_gateway/channels/telegram/delivery.py:101-127`、`src/octop_gateway/channels/telegram/channel.py:582-599` | 429 有限重试；`formatting_error` 纯文本重发；`NetworkError` 置 `delivery_failed` 不重发 |
| Slack | `ok` 非真 | `src/octop_gateway/channels/slack.py:1231-1233`、`:1299-1300`、`:1335-1336` | `RuntimeError(f"Slack ... failed: {error}")` |
| WhatsApp | `status >= 400` | `src/octop_gateway/channels/whatsapp.py:1666-1668`、`:1686-1688`、`:1708-1710` | `RuntimeError(f"... send text failed (HTTP {status}): {body[:200]}")` |
| 元宝 | `genUploadInfo` / COS 凭据 / 资源下载异常 | `src/octop_gateway/channels/yuanbao/channel.py:332-415` | `RuntimeError("Yuanbao ...")` 系列 |
| QQ 扫码绑定 | `retcode != 0`、`status==3`、解密失败 | `src/octop_gateway/channels/qq/login_qr.py:155-171` | `RuntimeError` / `connected=False, message="QR code expired"` |

## 4. 后台异步任务失败与优雅降级标识表（degraded / reason Literals）

> **诚实声明**：本仓**没有** `degraded:*` 字符串前缀或 `llm_unavailable` 之类的降级字面量；降级以布尔字段、结构化标记文本与日志信号表达。以下为源码真实存在的全部降级标识。

| 标识字符串字面量 / 字段 | 产出位置（`路径:行号`） | 触发条件 | 系统自动兜底行为 |
|---|---|---|---|
| `capability_degraded=True`（`GroupContext` 字段） | `src/octop_gateway/models.py:165`、`src/octop_gateway/group_context.py:357`、`:378-384` | `activation=always` 但 `visibility != all` | 激活降级为 `mention`，并在 `GroupContext` 标记供宿主感知 |
| `non_owner_blocked_in_group:`（debug 日志前缀） | `src/octop_gateway/group_context.py:251` | 非 owner 的内置群命令被 `accepts` 拒绝 | 静默丢弃，不进入处理器、不下载媒体 |
| `Inbound filter failed; message skipped` | `src/octop_gateway/channel.py:895` | `receipt.input_filter` 抛异常 | 吞掉该消息（fail-closed） |
| `inbound admission handler failed: channel=%s` | `src/octop_gateway/manager.py:757` | `AdmissionHandler` 抛异常 | 普通群消息 fail-closed；命令/DM/提及保留路由 |
| `An error occurred while processing your message.` | `src/octop_gateway/channel.py:1079-1082` | 处理器异常或 `ERROR` 事件 | 冲刷缓冲后发统一错误文案，`_finalize_inbound` 不清空群上下文 |
| `[label (upload unavailable)]` / `[label (local upload failed)]` / `[label (native upload failed)]` | `src/octop_gateway/channels/telegram/channel.py:733`、`src/octop_gateway/channels/dingtalk.py:371`、`src/octop_gateway/channels/wecom.py:289` | 媒体源不可用或平台上传失败 | 降级为纯文本标记，不写残缺媒体 |
| `delivery_failed=True`（Telegram 本地状态） | `src/octop_gateway/channels/telegram/channel.py:570`、`:594`、`:627` | `NetworkError` 或最终化失败 | 阻止该回合后续发送，避免重复消息 |
| `ERROR`（`MessageEventType.ERROR`） | `src/octop_gateway/models.py:138`、`:303-305` | 宿主主动产出 | 终止事件，消费者立即停止读流并 `aclose()` |
| `WeComChannel ... no ws_client available` | `src/octop_gateway/channels/wecom.py:226`、`:262` | 主动发送但无 WS 客户端 | `RuntimeError`，不静默吞掉 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增异常类型：同步 [`../operations/runbook-and-observability.md`](../operations/runbook-and-observability.md) 的症状决策树与本页 §2 全表，并补 `tests/channels/test_error_delivery.py`。
- 改错误文案：`src/octop_gateway/channel.py:1079-1082` 的统一处理失败文案被 README/测试引用，改动需回归全量 `pytest tests/`。
- 改下游拒绝码集合：`src/octop_gateway/channels/qq/channel.py:514` 的 `(304036, 40034127)` 是唯一允许重试的 Markdown 降级条件，新增码须确认属「明确能力拒绝」。
- 改 `capability_degraded` 语义：`src/octop_gateway/group_context.py:378-384` 与 `src/octop_gateway/models.py:165` 成对修改，宿主依赖该字段判断是否降级。
- 必跑：`pytest tests/channels/test_error_delivery.py tests/test_group_context.py tests/test_manager.py`。

接口错误分支全表见 [`../api-reference.md`](api-reference.md)，配置键与环境变量见 [`configuration.md`](configuration.md)。
