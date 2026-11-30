---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/push_routing.py, src/octop_gateway/channels/feishu.py, src/octop_gateway/channels/weixin/api.py, src/octop_gateway/channels/whatsapp.py]
symbols: [resolve_push_subject, _enrich_push_metadata, _deliver, build_post_content, send_items, _send_cloud_text]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/feishu-lark.md, integrations/downstream/weixin-ilink.md]
---

# 上下游参数组装与字段映射矩阵

专为「上游入参 DTO → 中间转换函数 → 下游请求字典键 → 下游返回回填」需求设计。本仓没有 HTTP 入向接口，入向 DTO 即 `InboundMessage` 与 `ChannelSubject.metadata`；出向字典由 12 个适配器的 `_send_*` 就地拼装。字段映射精确到键路径与组装行号，逐系统完整字典见 [`integrations/downstream/`](index.md) 各篇。

## 1. 上游入口 → 下游扇出编排顺序表（Fan-Out Sequence）

| 上游入口（Action / 路由 / 任务） | 主编排函数（`路径:行号`） | 按序调用的下游封装方法链（含条件分支） | 短路 / 聚合规则 |
|---|---|---|---|
| 平台原生入站（回复态） | `BaseChannel.handle_inbound`（`src/octop_gateway/channel.py:843-862`） | `_prepare_inbound` → `_process_inbound` → `_deliver_event` → `reply_text` → 平台 `_send_text` | `group_context.accepts` 或 `input_filter` 任一失败即返回 `None`，不产生任何出向调用 |
| 主动推送（cron / webhook / admin） | `BaseChannel.push_text`（`src/octop_gateway/channel.py:526-534`） | `_acquire_rate_slot` → `resolve_push_subject` → `strip_ephemeral_push_meta` → 平台 `_send_text` | 通道不存在抛 `ValueError`（`src/octop_gateway/manager.py:350-352`） |
| 飞书线程回复 | `FeishuChannel._deliver`（`src/octop_gateway/channels/feishu.py:848-876`） | `1. [if thread_id and reply_to] _reply_message` → `2. [if code != 0] _send_message` | 线程回复 `code != 0` 才降级为普通 chat send（`:860-868`） |
| 企微回复三级降级 | `WeComChannel._send_text`（`src/octop_gateway/channels/wecom.py:174-245`） | `1. [if ws_client and frame] reply_stream` → `2. [if response_url] HTTP webhook` → `3. send_message` 主动发送 | 每级异常才进入下一级；第三级无 `ws_client`/`chat_id` 抛 `RuntimeError`（`:225-234`） |
| QQ Markdown 优先再降级 | `QQChannel._send_text`（`src/octop_gateway/channels/qq/channel.py:465-522`） | `1. markdown（msg_type=2）` → `2. [if status==400 and code in (304036,40034127)] plain（msg_type=0）` | 仅明确能力拒绝才重试，其他失败直接抛错，避免不确定送达重复消息（`:509-515`） |
| WhatsApp 三模式路由 | `_send_text`（`src/octop_gateway/channels/whatsapp.py:1627-1642`） | `[if provider=="waha"] _send_waha_text` / `[elif "evolution"] _send_evolution_text` / `[else] _send_cloud_text` | 按 `mode` 单选，不聚合 |

## 2. 核心场景入向 → 出向字段级映射矩阵（Field-Level Mapping）

### 场景 A：统一入站消息 → 平台出向请求字典

#### A. 上游入参字段 → 下游请求字典键映射

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `MessageEvent.text`（`str`） | `_build_post_content` 用正则在代码围栏前补换行，空文本写 `[empty]` | 飞书 `_send_message` | `content`（JSON 字符串，`{"zh_cn":{"content":[[{"tag":"md","text":...}]]}}`） + `msg_type="post"` + `receive_id` | `src/octop_gateway/channels/feishu.py:772-788`、`:927-931` |
| `subject.metadata["to_handle"]`（`str`） | `_enrich_push_metadata` 用 `alias_subject_fields` 从 `chat_id` 或 `subject_id` 回填 | 飞书 `_deliver` | `receive_id`、`receive_id_type`（`open_id`/`chat_id`/`user_id`/`union_id`） | `src/octop_gateway/channels/feishu.py:748-755`、`:870-876` |
| `subject.metadata["thread_id"]` + `["message_id"]`（`str`） | 两者同时存在才走回复 API | 飞书 `_reply_message` | `msg_type`、`content`、`reply_in_thread=True` | `src/octop_gateway/channels/feishu.py:860-887` |
| `text`（`str`，≤3500） | 超长改 `sampleText`，否则 `sampleMarkdown`；`msgParam` 为 JSON 字符串 | 钉钉 `_send_via_openapi` | `robotCode`、`userIds[]`、`msgKey`、`msgParam` | `src/octop_gateway/channels/dingtalk.py:416-428` |
| `text`（`str`） | `msgtype` 二选一：`text.content` 或 `markdown.{title,text}` | 钉钉 webhook | `msgtype`、`text.content` / `markdown.title` + `markdown.text` | `src/octop_gateway/channels/dingtalk.py:380-392` |
| `to_user_id`（`str`） | `_client_id()` 生成 `hg-weixin-<uuid>`，`message_type=2`、`message_state=2` | 微信 iLink `send_items` | `msg.from_user_id`、`msg.to_user_id`、`msg.client_id`、`msg.message_type`、`msg.message_state`、`msg.context_token`、`msg.item_list[]`、`base_info.channel_version` | `src/octop_gateway/channels/weixin/api.py:168-179` |
| `text`（`str`） | `normalize_whatsapp_identifier`（非 `@g.us` 群号），`preview_url=False` | WhatsApp Cloud `_send_cloud_text` | `messaging_product`、`recipient_type`、`to`、`type`、`text.preview_url`、`text.body`、`context.message_id`（仅首块） | `src/octop_gateway/channels/whatsapp.py:1650-1659` |
| `chat_id` / `thread_ts` | 分块 `split_slack_text`；首块可加 `reply_broadcast` | Slack `_send_text` | `channel`、`text`、`thread_ts`、`reply_broadcast` | `src/octop_gateway/channels/slack.py:1214-1226` |
| *(上下文隐式注入)* | 各 `_get_auth_headers()` 刷新 token 并注入 | 全部 HTTP 下游 | `Authorization: Bearer ...`（飞书/钉钉/Slack/WhatsApp）、`QQBot ...`（QQ）、`AuthorizationType`/`X-WECHAT-UIN`（iLink） | `src/octop_gateway/channels/feishu.py:925`、`src/octop_gateway/channels/weixin/api.py:85-93`、`src/octop_gateway/channels/qq/channel.py:1648-1656` |

#### B. 下游返回字典 → 本仓对象 / 上游出参回填映射

| 下游返回键路径（类型） | 判空 / 兜底 / 格式转换逻辑 | 回填目标字段路径（类型） | 解包源码锚点（`路径:行号`） |
|---|---|---|---|
| `data["tenant_access_token"]` | `code != 0` 抛 `RuntimeError`；`expire` 默认 `7200`，提前 300 秒刷新 | `FeishuChannel._tenant_token` / `_token_expires_at` | `src/octop_gateway/channels/feishu.py:266-275` |
| `data["image_key"]` / `data["file_key"]` | `code != 0` 抛错；取出后 JSON 序列化为 `content` | 飞书 `image`/`file` 消息的 `content` | `src/octop_gateway/channels/feishu.py:989-993`、`:1030-1034` |
| `ret` / `errcode`（iLink） | 任一非 `0` 抛 `WeixinAPIError`；成功返回整包 `payload` | `SendMessageResponse`/`GetUpdatesResponse` Pydantic 模型 | `src/octop_gateway/channels/weixin/api.py:119-138` |
| `getUpdatesBuf` / `msgs[]`（iLink） | `GetUpdatesResponse` 用 camelCase alias 反序列化，缺省 `get_updates_buf=""` | 下一轮 `get_updates(sync_cursor)` 入参 | `src/octop_gateway/channels/weixin/types.py:77-84`、`src/octop_gateway/channels/weixin/api.py:140-151` |
| `processQueryKey` / `requestId`（钉钉） | 两者均缺失判为发送失败 | 仅记日志，不回填对象 | `src/octop_gateway/channels/dingtalk.py:433-434` |
| `ok` / `error`（Slack） | `ok` 非真抛 `RuntimeError(f"Slack ... failed: {err}")` | 无回填 | `src/octop_gateway/channels/slack.py:1230-1233` |
| `code`（QQ Markdown 拒绝） | `json.loads(body).get("code")`，仅 `304036`/`40034127` 触发纯文本降级 | 目标加入 `_markdown_unsupported` 集合 | `src/octop_gateway/channels/qq/channel.py:509-518` |

### 场景 B：主动推送元数据清洗（入向 → 出向反例）

`EPHEMERAL_PUSH_META`（`src/octop_gateway/push_routing.py:8-28`）列出的 17 个键在回复态是必需路由信息，在推送态必须删除：`msg_id`、`msg_idx`、`ref_msg_idx`、`reply_to_bot`、`reply_quote_text`、`reply_to_sender_id`、`message_id`、`source_message_id`、`reply_to_message_id`、`reply_to_text`、`reply_to_is_own_bot`、`_frame`、`_ws_client`、`response_url`、`context_token`、`webhook_url`、`ts`。`resolve_push_subject`（`src/octop_gateway/channel.py:483-502`）先合并 `_known_subjects` 历史元数据（`alias_subject_fields` 用 `setdefault` 只补缺失键，不覆盖显式值），再调 `strip_ephemeral_push_meta` 用 `pop(key, None)` 原地删除（`src/octop_gateway/push_routing.py:50-54`）。iLink 持久令牌另存 `weixin_context_token`（`:46`），不被剥离。

## 3. 通用字典拼装模式与共变修改清单（Co-Change Checklist）

- **公共信封构造器**：iLink 的 `{"msg": {...}, "base_info": {"channel_version": "2.2.0"}}`（`src/octop_gateway/channels/weixin/api.py:168-179`、`:44`）；飞书 post 的 `{"zh_cn": {"content": [[{"tag": "md", "text": ...}]]}}`（`src/octop_gateway/channels/feishu.py:772-788`）；钉钉 `msgParam` 必须 `json.dumps` 成字符串而非 dict（`:427`）。
- **分块/批量汇聚器**：Slack `split_slack_text`（`src/octop_gateway/channels/slack.py:1208`）、Telegram 相册单批 `10`（`src/octop_gateway/channels/telegram/channel.py:648`）、小艺 `_chunk_text`（`src/octop_gateway/channels/xiaoyi/channel.py:716-719`）、QQ Markdown `msg_seq` 由 `_get_next_msg_seq(msg_id)` 生成（`src/octop_gateway/channels/qq/channel.py:1562-1566`）。
- **新增透传字段标准改动链**：
  1. 入向模型定义字段与校验：`src/octop_gateway/models.py:168-201`（`InboundMessage`）或 `ChannelSubject.metadata`（`:314-334`）。
  2. 中间转换函数提取并映射键名/类型：`_enrich_push_metadata`（`src/octop_gateway/channel.py:504-506` 基类空实现）与各平台覆写。
  3. 下游封装方法写入请求 `dict`：对应 `downstream/<target>.md` 的「组装字典表」。
  4. 如需回显，更新响应解包 Pydantic 模型与 `_deliver_event`（`src/octop_gateway/channel.py:1236-1287`）。
  5. 更新 Mock 夹具并运行 `pytest tests/channels/test_<kind>.py`。
- **隐式陷阱**：推送态若漏把新的一次性键加入 `EPHEMERAL_PUSH_META`，定时任务会携带过期 `msg_id`/`response_url` 走被动回复路径而失败；反之若误删持久键（如 `weixin_context_token`）会导致 iLink 主动推送失去上下文令牌。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增透传字段：按本页 §3 的五步链依次改入向模型、转换函数、下游封装字典、响应解包与 Mock 单测，并同步 [`../contracts/api-reference.md`](../contracts/api-reference.md) 与对应 `downstream/<target>.md`。
- 改推送清洗集合：`src/octop_gateway/push_routing.py:8-28` 的 `EPHEMERAL_PUSH_META` 与各平台 `_enrich_push_metadata` 联动，见 [`../business/wf-proactive-push.md`](../business/wf-proactive-push.md)。
- 改分块/批量阈值：Slack、Telegram、QQ、小艺的分块器与 `src/octop_gateway/utils.py:103-124` 的 `allowed_tools` 交集语义分别回归对应 `tests/channels/`。
- 改返回解包模型：iLink 的 `src/octop_gateway/channels/weixin/types.py:15-102` camelCase alias 与请求 snake_case 键必须双向一致。
- 必跑：`pytest tests/test_push_routing.py tests/channels/test_feishu.py tests/channels/test_weixin.py tests/test_format_tables.py`。

逐系统完整请求/返回字典见 [`downstream/feishu-lark.md`](downstream/feishu-lark.md) 与 [`downstream/weixin-ilink.md`](downstream/weixin-ilink.md)，12 个下游总表见 [`index.md`](index.md)，公共配置键见 [`../contracts/configuration.md`](../contracts/configuration.md)。
