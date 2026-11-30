---
kind: downstream-contract
scope: xiaoyi-openclaw
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/xiaoyi/channel.py, src/octop_gateway/channels/xiaoyi/auth.py, src/octop_gateway/channels/xiaoyi/constants.py]
symbols: [XiaoyiChannel, XiaoyiConfig, _build_artifact_msg, _send_text_chunk, _send_reasoning_chunk, _send_media_artifact, _send_final_message, _chunk_text, _send_to_session]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：小艺 / 华为 OpenClaw WebSocket

`XiaoyiChannel`（`src/octop_gateway/channels/xiaoyi/channel.py:224`）经 WebSocket 收发 `agent_response` 帧，出站以 `msgDetail` 内嵌 JSON-RPC 2.0 的 artifact 流推送文本、思考与媒体。本页展开帧字典键、artifact 结构与状态更新字典；公共底座见 [`../index.md`](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_gateway/channels/xiaoyi/channel.py` + `auth.py`/`constants.py` | 业务参数字典组装与返回解包层 |
| 底层传输 | `websockets` + `_XiaoyiConnection`（`:82`），`_connected` 守卫 | `src/octop_gateway/channels/xiaoyi/channel.py:82`、`:587` |
| 鉴权 | `XiaoyiConfig.ak`/`sk`/`agent_id`（`:60`），`generate_auth_headers`（`src/octop_gateway/channels/xiaoyi/auth.py:18-26`）用 HMAC-SHA256 生成 `x-sign`/`x-ts`/`x-agent-id` | `src/octop_gateway/channels/xiaoyi/auth.py:10-26` |
| 公共请求信封 | `{"msgType": "agent_response", "agentId": ..., "sessionId": ..., "taskId": ..., "msgDetail": <JSON 字符串>}`（`_build_artifact_msg` 返回） | `src/octop_gateway/channels/xiaoyi/channel.py:572-578`、`:655-675` |
| 下游成功判定 | WS 发送无响应码；`_connected` 为假直接 return，回执由 `_mark_receipt_attempted/delivered` 记账 | `:587`、`:596-598` |
| 文本分块 | `_chunk_text` 按 `TEXT_CHUNK_LIMIT=4000` 切片 | `src/octop_gateway/channels/xiaoyi/channel.py:716-719` |
| 状态常量 | `agent_response`、`status-update`、`completed`/`failed`/`cleared`/`canceled` | `:656-675`、`:689-714` |
| 协议常量与鉴权 | `src/octop_gateway/channels/xiaoyi/constants.py:1-12` 定义 `DEFAULT_WS_URL`/`HEARTBEAT_INTERVAL`/`TEXT_CHUNK_LIMIT` 等；`src/octop_gateway/channels/xiaoyi/auth.py:18-26` 生成握手头 | `src/octop_gateway/channels/xiaoyi/constants.py:12`（`TEXT_CHUNK_LIMIT = 4000`） |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `_send_text` | `BaseChannel.reply_text` / `push_text` | [`business/wf-inbound-processing.md`](../../business/wf-inbound-processing.md) | `src/octop_gateway/channel.py:447-457`、`:526-534` |
| `_send_text_chunk` | `_send_text` | 文本出站 | `src/octop_gateway/channels/xiaoyi/channel.py:725` |
| `_send_media_artifact` | `_send_media` | 媒体出站 | `:738` |
| `_process_inbound` 覆写 | `BaseChannel.handle_inbound` | 流式编排 | `src/octop_gateway/channel.py:948`、`:423` |
| `_send_final_message` | 回合收尾 | 状态收尾 | `:650-684` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / 帧类型 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `_build_artifact_msg(session_id, task_id, message_id, parts, *, final=False)` | artifact 帧构造 | 写 | 无 | `src/octop_gateway/channels/xiaoyi/channel.py:550-578` |
| 2 | `_send_text_chunk(session_id, task_id, message_id, text)` | `agent_response` 文本 artifact | 写 | 按 `TEXT_CHUNK_LIMIT` 分块，逐块 `attempted`/`delivered` | `:580-598` |
| 3 | `_send_reasoning_chunk(...)` | `reasoningText` artifact | 写 | 同上 | `:600-618` |
| 4 | `_send_media_artifact(...)` | `file` artifact（`final=True`） | 写 | 无内联数据时降级文本 | `:620-648` |
| 5 | `_send_final_message(..., *, failed=False)` | `status-update` + 空 artifact（double send） | 写 | 收尾固定两帧 | `:650-684` |
| 6 | `_send_clear_context_response` / `_send_tasks_cancel_response` | `cleared` / `canceled` 状态帧 | 写 | 无 | `:686-714` |
| 7 | `_send_text` / `_send_content` / `_send_media` | `BaseChannel` 抽象实现 | 写 | 逐 part 分发 | `:721-738` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 公共帧字典（`:575-578`、`:655-675`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `msgType` | `str` | 必填 | `"agent_response"` 固定值 | 常量 | `:656`、`:690`、`:702` |
| `agentId` | `str` | 必填 | — | `self._config.agent_id` | `:657` |
| `sessionId` | `str` | 必填 | — | `subject.metadata["session_id"] or subject.subject_id`（`:722`） | `:658`、`:575` |
| `taskId` | `str` | 必填 | — | `subject.metadata["task_id"] or _session_task_map[session_id]`（`:723`） | `:659`、`:576` |
| `msgDetail` | `str`（JSON 编码） | 必填 | — | `json.dumps(json_rpc)`，内含 `jsonrpc`/`id`/`result` | `:577`、`:660-674` |
| `message_id`（`id`） | `str` | 必填 | — | `subject.metadata["message_id"] or str(uuid.uuid4())`（`:724`） | `:663` |

### 4.2 artifact 元素字典（`:594`、`:614`、`:633-644`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `kind` | `str` | 必填 | `"text"` / `"reasoningText"` / `"file"` | `:594`、`:614`、`:633` |
| `text` | `str` | 文本 artifact | 单个 `_chunk_text` 切片 | `:594` |
| `reasoningText` | `str` | 思考 artifact | 单个切片 | `:614` |
| `file.name` | `str` | file artifact | 图片固定 `"image"`、视频 `"video"`、`FileContent` 用 `filename or "file"` | `:633`、`:635`、`:640` |
| `file.mimeType` | `str` | file artifact | 图片 `image/png`、视频 `video/mp4`、文件 `mime_type or "application/octet-stream"` | `:633`、`:635`、`:641` |
| `file.uri` | `str` | file artifact | `self._get_media_url(media)`；无 URL 时降级文本 | `:627-631`、`:633` |

### 4.3 `status-update` 状态字典（`:660-674`、`:689-714`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `jsonrpc` | `str` | 必填 | `"2.0"` 固定值 | `:662`、`:694`、`:708` |
| `id` | `str` | 必填 | `message_id` / `request_id` | `:663`、`:694`、`:708` |
| `result.kind` | `str` | 状态帧必填 | `"status-update"` | `:666` |
| `result.final` | `bool` | 状态帧必填 | `False` 固定值 | `:667` |
| `result.status.state` | `str` | 状态帧必填 | `"failed"`（failed=True）否则 `"completed"` | `:670` |
| `result.status.message.role` | `str` | 状态帧必填 | `"agent"` 固定值 | `:669` |
| `result.status.message.parts` | `list` | 状态帧必填 | `[{"kind": "text", "text": ""}]` 空文本 | `:669` |
| `cleared` / `canceled` | 状态字面量 | 清空/取消响应 | `{"status": {"state": "cleared"}}` / `{"id": request_id, "status": {"state": "canceled"}}` | `:694`、`:710` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| WS 帧返回 | — | **本仓未消费**，`_send_to_session` 发送后由 `InboundReceipt` 记账 | `:597-598`、`src/octop_gateway/channel.py:1094-1103` |
| 入向 `agent_request` | `dict` | `parse_inbound`（`:740`）把 `sessionId`/`taskId`/`messageId` 写入 `metadata` 供出站复用 | `:722-724` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `_connected == False` 或 `text` 为空 | 未连接/空文本 | `_send_text_chunk` 静默 return | `:587-588` |
| `task_id` 为空 | 无任务上下文 | `_send_final_message` 静默 return | `:653-654` |
| 内联媒体无 URL | 上传不可用 | 发送 `[label (upload failed)]` 文本 | `:627-631` |
| 回合失败 | 处理器失败 | `_send_final_message(..., failed=True)` 写 `state="failed"` | `:650-670` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改帧字典键**：`msgDetail` 是 JSON **字符串**（`json.dumps`），`msgType`/`agentId`/`sessionId`/`taskId` 为顶层键；改动须同步 `_build_artifact_msg`（`src/octop_gateway/channels/xiaoyi/channel.py:550-578`）、`_send_final_message`（`:655-675`）与 `parse_inbound`（`:740`）写入的 `metadata` 键名。
- **改 artifact `kind`**：`:594`/`:614`/`:633` 三处字面量与远端 A2A 协议约定绑定，新增类型需同步 `tests/channels/test_xiaoyi.py`。
- **改分块上限**：`TEXT_CHUNK_LIMIT = 4000`（`src/octop_gateway/channels/xiaoyi/constants.py:12`）与 `_chunk_text`（`src/octop_gateway/channels/xiaoyi/channel.py:716-719`）联动，`_send_text_chunk`/`_send_reasoning_chunk` 共用。
- **改状态机**：`completed`/`failed`/`cleared`/`canceled` 分布在 `:670`、`:694`、`:710`，`_process_inbound` 覆写（`:423`）决定何时调用 `_send_final_message`。
- **回执记账**：`_mark_receipt_attempted`/`_mark_receipt_delivered`（`:596-598`）与共享模板的 `InboundReceipt`（`src/octop_gateway/channel.py:1094-1103`）一一对应，删除会破坏「失败不等于未送达」语义。
- **必跑回归**：`pytest tests/channels/test_xiaoyi.py`。

其余 11 个下游契约见 [`../index.md`](../index.md)，全仓错误码字典见 [`../../contracts/error-codes.md`](../../contracts/error-codes.md)。
