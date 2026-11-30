---
kind: downstream-contract
scope: feishu-lark
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/feishu.py, src/octop_gateway/channels/feishu_dedup.py, src/octop_gateway/push_routing.py]
symbols: [FeishuChannel, _refresh_token, _build_post_content, _deliver, _reply_message, _send_message, _upload_image_to_feishu, _upload_file_to_feishu, FeishuDedupStore]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：飞书 / Lark OpenAPI

`FeishuChannel`（`src/octop_gateway/channels/feishu.py:117`）经 lark-oapi 长连接 WebSocket 收事件，经飞书 OpenAPI REST 发消息；域名由 `FeishuConfig.domain`（`:110`）在飞书与国际 Lark 间切换（`_api_base` `:172-182`）。成功判定统一为响应 `code == 0`。本页展开本仓业务封装层组装的完整请求字典键与返回解包键；公共传输底座见 [`../index.md`](../index.md)，字段映射见 [`../topology-and-mapping.md`](../topology-and-mapping.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_gateway/channels/feishu.py` | 业务参数字典组装与返回解包层 |
| 底层传输 | `BaseChannel._ensure_http()` 共享 `aiohttp.ClientSession` | `src/octop_gateway/channel.py:408-433` |
| API 基址 | `_API_BASE` / `_LARK_API_BASE`，`domain` 为 `lark`/`larksuite`/`international`/`global` 或 `http(s)://` 自定义时切换 | `src/octop_gateway/channels/feishu.py:172-196` |
| 鉴权 | `tenant_access_token` 经 `/auth/v3/tenant_access_token/internal` 获取，`Authorization: Bearer <token>` | `src/octop_gateway/channels/feishu.py:248-275`、`:978`、`:1019` |
| 公共请求信封 | `POST JSON`，消息体为 `{"receive_id": ..., "msg_type": ..., "content": <JSON 字符串>}` | `src/octop_gateway/channels/feishu.py:927-931` |
| 下游成功判定 | `data.get("code") == 0`，非 0 记 error 但不抛异常 | `src/octop_gateway/channels/feishu.py:936-947` |
| 去重 | `FeishuDedupStore` 24 小时 SQLite `feishu_seen` 表 + 180 秒陈旧事件门禁 | `src/octop_gateway/channels/feishu_dedup.py:80-127` |
| 推送元数据清洗 | `EPHEMERAL_PUSH_META` 17 键（`src/octop_gateway/push_routing.py:8-28`）与 `strip_ephemeral_push_meta`（`:50-54`），`_enrich_push_metadata`（`src/octop_gateway/channels/feishu.py:748-755`）用 `alias_subject_fields` 回填 `to_handle` | `src/octop_gateway/push_routing.py:31-41` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `_send_text` | `BaseChannel._deliver_event` → `reply_text` | [`business/wf-inbound-processing.md`](../../business/wf-inbound-processing.md) | `src/octop_gateway/channel.py:1283-1284` |
| `_deliver` | `_send_text` / `_send_media` | 回复态与推送态共用 | `src/octop_gateway/channels/feishu.py:770`、`:825`、`:830` |
| `push_message` → `resolve_push_subject` | `ChannelManager.push_content` | [`business/wf-proactive-push.md`](../../business/wf-proactive-push.md) | `src/octop_gateway/manager.py:355-365` |
| `_refresh_token` | `start()`、`_ensure_bot_open_id`、上传/发送前 | 生命周期与每次鉴权 | `src/octop_gateway/channels/feishu.py:206`、`:961`、`:976`、`:1017` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / `METHOD Path` | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `_refresh_token(self) -> str` | `POST /auth/v3/tenant_access_token/internal` | 读 | 锁内复用未过期 token，`min(expire-300, interval)` 提前刷新 | `src/octop_gateway/channels/feishu.py:248-278` |
| 2 | `_ensure_bot_open_id(self) -> str \| None` | `GET /bot/v3/info` | 读 | 失败仅告警 | `src/octop_gateway/channels/feishu.py:223-242` |
| 3 | `_reply_message(message_id, *, msg_type, content) -> dict` | `POST /im/v1/messages/{message_id}/reply` | 写 | 不自动重试；`code != 0` 由 `_deliver` 降级 | `src/octop_gateway/channels/feishu.py:878-904` |
| 4 | `_send_message(receive_id, receive_id_type, msg_type, content) -> dict` | `POST /im/v1/messages?receive_id_type=<type>` | 写 | 不自动重试 | `src/octop_gateway/channels/feishu.py:906-950` |
| 5 | `_upload_image_to_feishu(media) -> str` | `POST /im/v1/images` multipart | 写 | 不自动重试 | `src/octop_gateway/channels/feishu.py:968-997` |
| 6 | `_upload_file_to_feishu(media) -> str` | `POST /im/v1/files` multipart | 写 | 不自动重试 | `src/octop_gateway/channels/feishu.py:999-1038` |
| 7 | `fetch_remote_media(url) -> tuple[bytes, str]` | `GET <url>`（飞书 API 域名注入 Bearer） | 读 | `resp.raise_for_status()` | `src/octop_gateway/channels/feishu.py:956-966` |
| 8 | `_send_media(subject, media)` | 组合 4/5/6 后投递 | 写 | 异常时降级为 URL 文本或本地失败标记 | `src/octop_gateway/channels/feishu.py:814-846` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `_send_message` → `POST /im/v1/messages`（`src/octop_gateway/channels/feishu.py:906-950`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `receive_id` | `str` | 必填 | — | `meta["to_handle"]` 或 `subject.subject_id`，由 `_enrich_push_metadata` 的 `alias_subject_fields` 回填 | `:870`、`:928` |
| `receive_id_type` | `str` | URL query 必填 | — | `_resolve_receive_id_type(receive_id, meta)` 返回 `open_id`/`chat_id`/`user_id`/`union_id` | `:873`、`:926` |
| `msg_type` | `str` | 必填 | `"post"`（文本）/ `"image"` / `"file"` | `_send_text` 固定 `post`；媒体按类型定 | `:770`、`:825`、`:830`、`:929` |
| `content` | `str`（JSON 编码） | 必填 | `{"zh_cn":{"content":[[{"tag":"md","text":...}]]}}` | `_build_post_content` 正则补换行后 `json.dumps(ensure_ascii=False)` | `:769`、`:772-788`、`:930` |
| `Authorization`（header） | `str` | 必填 | — | `Bearer <tenant_access_token>` | `:925` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `code` | `int` | `!= 0` 记 `logger.error`；缺省 `get("code", -1)` | `:936-943` |
| `msg` | `str` | 仅用于错误日志，缺省 `"unknown"` | `:941` |
| `data` | `dict` | `_send_message` 不消费 `data`，仅返回整包供 `_deliver` 判 `code` | `:947` |

### 4.2 `_reply_message` → `POST /im/v1/messages/{id}/reply`（`src/octop_gateway/channels/feishu.py:878-904`）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `msg_type` | `str` | 必填 | — | 由 `_deliver` 透传 `post`/`image`/`file` | `:884` |
| `content` | `str` | 必填 | — | 由 `_deliver` 透传 JSON 字符串 | `:885` |
| `reply_in_thread` | `bool` | 必填 | `True` 固定值 | 保证回复落在原话题 | `:886` |
| `code`（返回） | `int` | — | — | `== 0` 时 `_deliver` 直接 return；非 0 记日志并降级 chat send | `:892-900`、`:862-868` |

### 4.3 `_refresh_token` → `POST /auth/v3/tenant_access_token/internal`（`src/octop_gateway/channels/feishu.py:248-278`）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `app_id` | `str` | 必填 | — | `self._config.app_id` | `:261` |
| `app_secret` | `str` | 必填 | — | `self._config.app_secret` | `:262` |
| `code`（返回） | `int` | — | — | `!= 0` 抛 `RuntimeError` | `:268-269` |
| `tenant_access_token`（返回） | `str` | — | — | `data["tenant_access_token"]` | `:270` |
| `expire`（返回） | `int` | — | `7200` | `min(expire-300, _TOKEN_REFRESH_INTERVAL)` 计算过期时间 | `:271-273` |

### 4.4 媒体上传字典（`src/octop_gateway/channels/feishu.py:980-986`、`:1021-1027`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `image_type`（form field） | `str` | 图片上传必填 | 固定 `"message"` | `:981` |
| `image`（form file） | `bytes` | 图片上传必填 | `load_media_bytes(media)`，文件名 `image.png`，`content_type` 来自 mime | `:980-986` |
| `file_type`（form field） | `str` | 文件上传必填 | `_guess_feishu_file_type(filename, content_type)`（`:1040-1044`） | `:1022` |
| `file_name`（form field） | `str` | 文件上传必填 | `media.filename or "file"`；音频固定 `audio.opus` | `:1008-1013` |
| `file`（form file） | `bytes` | 文件上传必填 | `load_media_bytes` | `:1023-1027` |
| `data.image_key`（返回） | `str` | — | `result["data"]["image_key"]`，`code != 0` 抛 `RuntimeError` | `:991-993` |
| `data.file_key`（返回） | `str` | — | `result["data"]["file_key"]` | `:1032-1034` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| 任意 `code != 0` | 业务失败 | `_send_message` 仅记日志返回整包；`_upload_*` 抛 `RuntimeError(f"Feishu ... failed: {msg}")` | `:937-943`、`:991-992`、`:1032-1033` |
| `aiohttp.ClientError` / `TimeoutError` / `JSONDecodeError` | 网络或解析失败 | 捕获后记 `logger.exception`，返回 `{"code": -1, "msg": "http_error"}` 或抛 `RuntimeError` | `:948-950`、`:902-904`、`:996-997` |
| `bot/v3/info` 返回 `code != 0` | 机器人信息获取失败 | 记 warning 返回 `None`，`_bot_open_id` 保持空 | `:232-234` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **给 `_send_message` 新增入参键**：改 `src/octop_gateway/channels/feishu.py:927-931` 字典拼装 → 核对第 2 节全部调用点（`_deliver` `:860-876`、`_send_media` `:825`/`:830`）→ 更新 [`../topology-and-mapping.md`](../topology-and-mapping.md) 场景 A → 更新 `tests/channels/test_feishu.py` 桩并执行 `pytest tests/channels/test_feishu.py`。
- **改 post 内容结构**：`_build_post_content`（`:772-788`）被 `_send_text`（`:769`）直接 `json.dumps`，飞书对 `zh_cn.content` 二维数组与 `tag=md` 有硬解析要求，擅自改名会导致富文本渲染为空。
- **改域名/鉴权**：`_api_base`/`_ws_domain`（`:172-196`）联动 `_refresh_token` 的 URL（`:259`），且 `dedup_db_path` 与 `OCTOP_FEISHU_DEDUP_DB` 见 [`../../contracts/configuration.md`](../../contracts/configuration.md)。
- **特殊协议陷阱**：`content` 必须是 JSON **字符串**而非 dict；`receive_id_type` 走 URL query 而非 body；线程回复需 `thread_id` 与 `message_id` 同时存在；媒体上传使用 multipart `FormData` 而非 JSON；音频 `file_type` 固定 `opus`。
- **必跑回归**：`pytest tests/channels/test_feishu.py tests/test_push_routing.py` 与 `make typecheck`。

其余 11 个下游契约见 [`../index.md`](../index.md)，全仓错误码字典见 [`../../contracts/error-codes.md`](../../contracts/error-codes.md)。
