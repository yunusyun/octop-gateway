---
kind: downstream-contract
scope: whatsapp-cloud-waha-evolution
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/whatsapp.py, src/octop_gateway/push_routing.py]
symbols: [WhatsAppChannel, _send_text, _send_cloud_text, _send_waha_text, _send_evolution_text, _bridge_headers, _resolve_target]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：WhatsApp Cloud API / WAHA / Evolution

`WhatsAppChannel`（`src/octop_gateway/channels/whatsapp.py:453`）支持三种 provider：`cloud`（Meta Cloud API）、`waha`（WAHA QR Bridge）、`evolution`（Evolution API），由 `self.provider` 在 `_send_text` 单选分支（`:1632-1641`）。本页展开三种模式各自的完整请求字典键；公共底座见 [`../index.md`](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_gateway/channels/whatsapp.py` | 业务参数字典组装与返回解包层 |
| 底层传输 | `BaseChannel._ensure_http()` 的 `aiohttp`，可走 `_proxy()` | `src/octop_gateway/channel.py:408-433`、`src/octop_gateway/channels/whatsapp.py:1664` |
| Cloud 鉴权 | `Authorization: Bearer <access_token>`、`Content-Type: application/json` | `:1646-1649` |
| Bridge 鉴权 | `_bridge_headers("waha"/"evolution", bridge_api_key)` | `:1672`、`:1694` |
| Cloud 端点 | `self._cloud_url(f"{phone_number_id}/messages")` | `:1661` |
| WAHA 端点 | `self._bridge_url("api/sendText")` | `:1681` |
| Evolution 端点 | `self._bridge_url(f"message/sendText/{session}")` | `:1703` |
| 下游成功判定 | `resp.status >= 400` 抛 `RuntimeError(f"... failed (HTTP {status}): {body[:200]}")` | `:1666-1668`、`:1686-1688`、`:1708-1710` |
| 推送元数据回填 | `_enrich_push_metadata` 用 `alias_subject_fields(meta, subject_id, "chat_id", "recipient_id")` | `:496-497`、`src/octop_gateway/push_routing.py:31-41` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `_send_text` | `BaseChannel.reply_text` / `push_text` | [`business/wf-inbound-processing.md`](../../business/wf-inbound-processing.md) | `src/octop_gateway/channel.py:447-457`、`:526-534` |
| `_send_cloud_text` / `_send_waha_text` / `_send_evolution_text` | `_send_text` 按 `mode` 单选 | 出站路由 | `src/octop_gateway/channels/whatsapp.py:1636-1641` |
| `_send_content` | `reply_content` / `push_message` | 富媒体回复 | `src/octop_gateway/channel.py:461-469`、`:508-524` |
| `_preprocess_inbound` / `_process_inbound` 覆写 | `BaseChannel.handle_inbound` | 流式与准入 | `src/octop_gateway/channel.py:878-885`、`:948` |
| `_enrich_push_metadata` | `resolve_push_subject` | [`business/wf-proactive-push.md`](../../business/wf-proactive-push.md) | `src/octop_gateway/channel.py:493` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / `METHOD Path` | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `_send_text(subject, text)` | 三模式单选 | 写 | 按 `split_whatsapp_text` 逐 chunk，仅首块带引用 | `src/octop_gateway/channels/whatsapp.py:1627-1642` |
| 2 | `_send_cloud_text(recipient, text, *, reply_to=None)` | `POST /{phone_number_id}/messages` | 写 | 不自动重试 | `:1644-1668` |
| 3 | `_send_waha_text(chat_id, text, *, reply_to=None)` | `POST api/sendText` | 写 | 不自动重试；成功后 `_remember_sent_message_ids` | `:1670-1690` |
| 4 | `_send_evolution_text(chat_id, text, *, reply_to=None)` | `POST message/sendText/{session}` | 写 | 不自动重试 | `:1692-1710` |
| 5 | `_send_content(subject, parts)` | 文本 + 逐个 `_send_media` | 写 | 媒体逐条 | `:1712-1718` |
| 6 | 会话创建（启动期） | `POST /api/sessions/...` `create_payload` / `{"name","start":True}` | 写 | 启动期幂等 | `:305`、`:340` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `_send_cloud_text`（`src/octop_gateway/channels/whatsapp.py:1644-1668`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `messaging_product` | `str` | 必填 | `"whatsapp"` 固定值 | 常量字面量 | `:1652` |
| `recipient_type` | `str` | 必填 | `"individual"` 固定值 | 常量字面量 | `:1653` |
| `to` | `str` | 必填 | — | `normalize_whatsapp_identifier(recipient)`；群号 `@g.us` 结尾时原样保留 | `:1650`、`:1654` |
| `type` | `str` | 必填 | `"text"` 固定值 | 常量 | `:1655` |
| `text.preview_url` | `bool` | 必填 | `False` 固定值 | 关闭链接预览 | `:1656` |
| `text.body` | `str` | 必填 | — | 单个 `split_whatsapp_text` chunk | `:1656` |
| `context.message_id` | `str` | 仅首块且 `reply_to` 非空 | — | `_resolve_target` 返回的 `reply_msg_id` | `:1658-1659` |
| `Authorization` / `Content-Type`（header） | `str` | 必填 | — | `Bearer <access_token>` / `application/json` | `:1646-1649` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| HTTP `status` | `int` | `>= 400` 读 body 前 200 字并抛 `RuntimeError`；成功不解析 body | `:1666-1668` |

### 4.2 `_send_waha_text`（`:1670-1690`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `session` | `str` | 必填 | `self._config.session_name.strip() or "default"` | `:1674` |
| `chatId` | `str` | 必填 | `self._to_waha_chat_id(chat_id)` | `:1675` |
| `text` | `str` | 必填 | 单个 chunk | `:1676` |
| `reply_to` | `str` | 可选 | `reply_to` 非空时写入 | `:1678-1679` |
| 返回 JSON | `dict` | — | 成功时 `contextlib.suppress(Exception)` 包裹 `_remember_sent_message_ids(await resp.json())` | `:1689-1690` |

### 4.3 `_send_evolution_text`（`:1692-1710`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `number` | `str` | 必填 | `chat_id` 原样 | `:1697` |
| `text` | `str` | 必填 | 单个 chunk | `:1698` |
| `quoted.key.id` | `str` | 可选，`reply_to` 非空 | 嵌套引用结构 | `:1700-1701` |
| `session`（URL path） | `str` | 必填 | `session_name.strip() or "default"` | `:1695`、`:1703` |

### 4.4 启动期会话创建（`:305`、`:340`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `instanceName` | `str` | 创建实例必填 | `session` | `:305` |
| `qrcode` | `bool` | 创建实例必填 | `True` | `:305` |
| `integration` | `str` | 创建实例必填 | `"WHATSAPP-BAILEYS"` 固定值 | `:305` |
| `name` / `start`（start 请求） | `str`/`bool` | 启动会话必填 | `{"name": session, "start": True}` | `:340` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `status >= 400`（Cloud） | Cloud API 拒绝 | `RuntimeError(f"WhatsApp Cloud API send text failed (HTTP {status}): {body[:200]}")` | `:1666-1668` |
| `status >= 400`（WAHA） | Bridge 拒绝 | `RuntimeError(f"WAHA sendText failed (HTTP {status}): {body[:200]}")` | `:1686-1688` |
| `status >= 400`（Evolution） | Bridge 拒绝 | `RuntimeError(f"Evolution API sendText failed (HTTP {status}): {body[:200]}")` | `:1708-1710` |
| 启动期 `restart`/`start` 失败 | 会话未就绪 | 按分支重试 `start`（`:350-360`），不抛到调用方 | `:350-360` |
| `resp.json()` 解析异常（WAHA 成功态） | 回执解析失败 | `contextlib.suppress(Exception)` 静默，不影响发送 | `:1689-1690` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改某模式字典**：同步 `src/octop_gateway/channels/whatsapp.py:1651-1659`/`:1673-1679`/`:1696-1701` 对应分支，并更新 [`../topology-and-mapping.md`](../topology-and-mapping.md) 场景 A；三种模式的「引用」键名分别是 `context.message_id`/`reply_to`/`quoted.key.id`，不可互用。
- **改 provider 路由**：`_send_text` 的 `mode == "waha"/"evolution"/else`（`:1636-1641`）与 `WhatsAppConfig.provider` 默认值（`examples/whatsapp_bot.py:19`）需一致。
- **改号码规范化**：`normalize_whatsapp_identifier`（`:1650`）只作用于非 `@g.us` 群号，改动需回归 `tests/channels/test_whatsapp.py`。
- **改推送元数据**：`chat_id`/`recipient_id` 由 `alias_subject_fields` 回填（`src/octop_gateway/push_routing.py:31-41`），`webhook_url` 等一次性键在 `EPHEMERAL_PUSH_META`（`:8-28`）中登记。
- **必跑回归**：`pytest tests/channels/test_whatsapp.py tests/channels/test_error_delivery.py`。

其余 11 个下游契约见 [`../index.md`](../index.md)，配置键与 provider 环境变量见 [`../../contracts/configuration.md`](../../contracts/configuration.md)。
