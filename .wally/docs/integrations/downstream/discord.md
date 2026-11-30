---
kind: downstream-contract
scope: discord-gateway
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/discord.py, src/octop_gateway/push_routing.py]
symbols: [DiscordChannel, DiscordConfig, _target, _send_text, _send_content, _send_media, parse_inbound]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Discord Gateway 与 REST（discord.py）

`DiscordChannel`（`src/octop_gateway/channels/discord.py:73`）基于 `discord.py` Gateway WebSocket 收事件，出站经 `target.send(...)` SDK 方法。**本仓不手写 HTTP 请求字典**，出向载荷表现为 SDK 关键字参数；本页按方法级参数字典与返回解包键如实展开，不推测 discord.py 内部 HTTP 字段。公共底座见 [`../index.md`](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_gateway/channels/discord.py` | 业务参数组装与返回解包层 |
| 底层传输 | `discord.py` `Client` / `TextChannel` / `User` 对象方法 | `src/octop_gateway/channels/discord.py:340-380` |
| 鉴权 | `DiscordConfig.bot_token`（`:38`）由 discord.py 内部持有 | `src/octop_gateway/channels/discord.py:127-190` |
| 公共请求信封 | `target.send(chunk, allowed_mentions=AllowedMentions.none())` / `target.send(file=discord.File(...))` | `:351-359`、`:367-380` |
| 下游成功判定 | discord.py 正常返回即成功；异常向上传播 | `:359`、`:376-380` |
| 目标解析 | `_target(subject)`：`chat_id`/`channel_id_native` 或 DM `create_dm()`，`get_channel`/`fetch_channel` 兜底 | `:340-349` |
| 提及策略 | `allow_all_channels` 默认 `True`；DM 需 `allowed_user_ids`；guild 默认需直接 @bot | `README.md:84` |
| 推送元数据 | `chat_id` / `channel_id_native` 由 `parse_inbound` 写入 `metadata`（`:287`） | `src/octop_gateway/push_routing.py:31-41` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `_send_text` | `BaseChannel.reply_text` / `push_text` | [`business/wf-inbound-processing.md`](../../business/wf-inbound-processing.md) | `src/octop_gateway/channel.py:447-457`、`:526-534` |
| `_send_content` | `reply_content` / `push_message` | 富媒体回复 | `src/octop_gateway/channel.py:461-469`、`:508-524` |
| `_send_media` | `_deliver_event` 的 `reply_media` | 附件回复 | `src/octop_gateway/channel.py:1286-1287` |
| `parse_inbound` | `ChannelManager._worker_loop` / `_prepare_inbound` | 入站解析 | `src/octop_gateway/manager.py:791`、`src/octop_gateway/channel.py:906` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / SDK 方法 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `_target(subject)` | `get_channel` / `fetch_channel` / `create_dm` | 读 | 无 | `src/octop_gateway/channels/discord.py:340-349` |
| 2 | `_send_text(subject, text)` | `target.send(chunk, allowed_mentions=...)` | 写 | `split_discord_text` 逐 chunk，不自动重试 | `:351-359` |
| 3 | `_send_content(subject, parts)` | 文本逐个 `_send_text` + 媒体逐个 `_send_media` | 写 | 媒体逐条 | `:360-365` |
| 4 | `_send_media(subject, media)` | `target.send(file=discord.File(...), allowed_mentions=...)` | 写 | 上传后 `upload.close()` | `:367-380` |
| 5 | `parse_inbound(raw_payload)` | 纯解析 | 读 | 无 | `:261` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `_send_text` → `target.send`（`src/octop_gateway/channels/discord.py:351-359`）

#### A. 发往下游的组装参数表（Outbound Payload）

| 下游参数键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| 位置参数 `content` | `str` | 必填 | — | `split_discord_text(text)` 产出的单个 chunk；空文本直接 return | `:353-357` |
| `allowed_mentions` | `discord.AllowedMentions` | 必填 | `AllowedMentions.none()` 固定值 | 禁用所有提及，防误 @ | `:358` |
| `target` | `Messageable` | 必填 | — | `_target(subject)` 结果 | `:352` |

### 4.2 `_send_media` → `target.send(file=...)`（`:367-380`）

| 下游参数键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `file` | `discord.File` | 必填 | `discord.File(io.BytesIO(data), filename=filename)` | `:375` |
| `filename` | `str` | 必填 | `media.filename` 或 `alt_text`，`replace("\\","/").rsplit("/",1)[-1]`；缺省 `attachment + guess_extension(mime)` | `:369-373` |
| `data` | `bytes` | 必填 | `await self.load_media_bytes(media)` | `:368` |
| `allowed_mentions` | `AllowedMentions` | 必填 | `AllowedMentions.none()` | `:376` |
| `upload.close()` | — | finally 必执行 | `try/finally` 关闭文件句柄 | `:377-380` |

### 4.3 `parse_inbound` 入向字典（`src/octop_gateway/channels/discord.py:261-290`）

| 上游入向键路径 | 类型 | 转换逻辑 | 回填目标 | 组装行号 |
|---|---|---|---|---|
| `chat_id` | `str` | `str(data.get("chat_id") or ...)` | `InboundMessage.channel_subject.subject_id` / `metadata` | `:287` |
| `channel_id_native` | `str` | 平台原生频道 ID | `metadata` 供 `_target` 使用 | `:342` |
| `sender_id` / `chat_type` | `str` | 群策略归属与激活判定 | `metadata` | `src/octop_gateway/group_context.py:255-258` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `discord.Message`（`send` 返回） | 对象 | 本仓**不消费**返回值，仅靠异常传播判定失败 | `:358`、`:376` |
| `discord.DiscordException` | 异常 | 向上传播至 `BaseChannel._process_inbound` 的 `except` 分支统一降级 | `src/octop_gateway/channel.py:1066-1082` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `not self.is_connected` | 未连接 | `RuntimeError(self.runtime_error)`（`:341`） | `:341` |
| SDK `send` 抛异常 | 发送失败 | 不捕获，交由共享模板发送 `An error occurred while processing your message.` | `src/octop_gateway/channel.py:1066-1082` |
| `load_media_bytes` 异常 | 附件不可用 | 本仓未在此覆写单独兜底，走共享模板错误分支 | `:368` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改 `allowed_mentions` 策略**：`:358` 与 `:376` 两处均固定 `AllowedMentions.none()`，改动需同步 `tests/channels/test_discord.py`；`README.md:84` 的 `allow_all_channels`/`allowed_user_ids` 是入站准入配置，与出站提及设置是两件事。
- **改目标解析**：`_target`（`:340-349`）同时服务文本与媒体，DM 分支调用 `create_dm()`，guild 分支 `get_channel or fetch_channel`；`chat_id`/`channel_id_native` 由 `parse_inbound`（`:261`）写入，改名需同步。
- **改分块**：`split_discord_text`（`:357`）与 `README.md:84` 的 split replies 描述一致，阈值改动需回归 `tests/channels/test_discord.py`。
- **改推送元数据**：`src/octop_gateway/push_routing.py:8-28` 的 `EPHEMERAL_PUSH_META` 决定推送态保留哪些路由键；Discord 的持久 `chat_id` 不在剥离集合内。
- **必跑回归**：`pytest tests/channels/test_discord.py tests/channels/test_error_delivery.py`。

其余 11 个下游契约见 [`../index.md`](../index.md)，错误码全表见 [`../../contracts/error-codes.md`](../../contracts/error-codes.md)。
