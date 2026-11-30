---
kind: workflow
scope: WF-03
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/push_routing.py, docs/inbound-admission.md]
symbols: [push_text, push_content, push_message, push_to_all, resolve_push_subject, strip_ephemeral_push_meta, alias_subject_fields, run_in_session]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/topology-and-mapping.md, contracts/configuration.md]
---

# WF-03 · 主动触达：定时/管理/Webhook 主动推送

`WF-03` 处理无用户上行触发的出站消息：`ChannelManager.push_*` → `BaseChannel.resolve_push_subject` 清洗一次性上行元数据 → 平台 `_send_*`。核心风险是「把回复态的 `msg_id`/`response_url`/`webhook_url` 带进定时任务」，由 `EPHEMERAL_PUSH_META` 冻结集合兜底。字段映射见 [`integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: 宿主 cron / admin / webhook
  ├─ manager.push_text(channel_id, subject, text)  src/octop_gateway/manager.py:343-353
  │    ├─ [guard: 通道不存在] raise ValueError(f"Channel not found: {channel_id}")  :350-352
  │    └─ channel.push_text(subject, text)
  ├─ manager.push_content(channel_id, subject, parts) -> channel.push_message  :355-365
  ├─ manager.push_to_all(channel_id, text)  :897-911
  │    └─ 遍历 list_subjects(channel_id) 逐个推送
  └─ manager.run_in_session(channel_id, session_key, operation)  :367-385
       ├─ [guard] channel_id 不存在 -> ValueError  :379-380
       ├─ [guard] session_key.strip() 为空 -> ValueError  :381-383
       └─ async with _session_lock(channel_id, key): await operation()  :384-385

channel.push_text / push_message  src/octop_gateway/channel.py:526-534 / :508-524
  ├─ [1] await _acquire_rate_slot()  :522 / :532（与 reply_* 共用限流槽）
  ├─ [2] resolved = resolve_push_subject(subject)  :523 / :533
  │    └─ resolve_push_subject  src/octop_gateway/channel.py:483-502
  │         ├─ meta = dict(subject.metadata)
  │         ├─ [if known := _known_subjects.get(id)] meta = {**meta, **known.metadata}  :490-492
  │         ├─ meta = _enrich_push_metadata(subject, meta)  :493
  │         │    └─ 平台覆写：alias_subject_fields 用 setdefault 只补缺失键  src/octop_gateway/push_routing.py:31-41
  │         ├─ strip_ephemeral_push_meta(meta)  :494
  │         │    └─ 对 EPHEMERAL_PUSH_META 17 个键逐个 pop(key, None)  src/octop_gateway/push_routing.py:50-54
  │         ├─ chat_type = subject.chat_type or known.chat_type  :495
  │         └─ return ChannelSubject(subject_id, chat_type, metadata, first_seen, last_seen)  :496-502
  └─ [3] await _send_text(resolved, text) / _send_content(resolved, parts)  :524 / :534
       └─ 平台原生字典组装（见 integrations/downstream/*.md）
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 通道查找 | `push_text`（`src/octop_gateway/manager.py:350-352`） | `self._channels.get(channel_id)` 为 `None` | 抛 `ValueError("Channel not found: <id>")` | 无写入 |
| 会话键校验 | `run_in_session`（`:379-383`） | `channel_id not in self._channels` 或 `session_key.strip()` 为空 | 抛 `ValueError` | 无写入 |
| 限流 | `_acquire_rate_slot`（`src/octop_gateway/channel.py:435-443`） | `self._rate_limiter` 存在 | 与回复共用一次 `acquire()`；`_send_*` 内部禁止再次调用（`:544-567`） | 消耗滑动窗口令牌 |
| 历史路由合并 | `resolve_push_subject`（`:489-492`） | `_known_subjects` 有该 `subject_id` 且 `known.metadata` 非空 | 用 `known.metadata` 覆盖显式 `subject.metadata` 的同名键 | 拿到最近一次上行的路由上下文 |
| 字段回填 | `alias_subject_fields`（`src/octop_gateway/push_routing.py:31-41`） | `subject_id` 非空且目标键缺失 | `meta.setdefault(name, subject_id)`，不覆盖已有值 | 稀疏 subject 补 `chat_id`/`to_handle`/`recipient_id` |
| 一次性键剥离 | `strip_ephemeral_push_meta`（`:50-54`） | 键属于 `EPHEMERAL_PUSH_META`（`:8-28`） | `pop(key, None)` 原地删除 | 防止过期引用进入被动回复路径 |
| 持久令牌保留 | `WEIXIN_CONTEXT_TOKEN_KEY`（`:46`） | 键名 `weixin_context_token` / `weixin_context_token_ms` 不在剥离集合 | cron 从会话行读取，iLink 主动推送仍可带上下文 | — |
| 全量广播 | `push_to_all`（`src/octop_gateway/manager.py:897-911`） | 遍历 `list_subjects(channel_id)` | 逐个 subject 推送，单条失败由适配器隔离 | 逐条消耗限流槽 |

`EPHEMERAL_PUSH_META`（`src/octop_gateway/push_routing.py:8-28`）精确包含 17 个键：`msg_id`、`msg_idx`、`ref_msg_idx`、`reply_to_bot`、`reply_quote_text`、`reply_to_sender_id`、`message_id`、`source_message_id`、`reply_to_message_id`、`reply_to_text`、`reply_to_is_own_bot`、`_frame`、`_ws_client`、`response_url`、`context_token`、`webhook_url`、`ts`。

## 3. 回复态与推送态元数据对照（不变量）

| 元数据键 | 回复态必需 | 推送态 | 依据 |
|---|---|---|---|
| `msg_id` / `message_id` / `_frame` / `_ws_client` | 是（被动回复定位） | 剥离 | `src/octop_gateway/push_routing.py:8-28` |
| `response_url` / `webhook_url` | 是（会话临时回复地址） | 剥离 | 同上；企微/钉钉推送改走主动 API |
| `context_token` / `reply_to_*` / `ts` | 是（引用与时序） | 剥离 | 同上 |
| `chat_id` / `to_handle` / `recipient_id` | 是 | 经 `alias_subject_fields` 回填 | `:31-41` |
| `weixin_context_token` | 否 | 保留 | `:44-47` 明确「cron reads this one from the session row」 |

- **不可违反的业务不变量**：`push_*` 与 `reply_*` 必须共用 `_acquire_rate_slot()` 且各取一次（`src/octop_gateway/channel.py:508-534`、`:435-443`）；主动推送不得绕过限流。`resolve_push_subject` 是唯一清洗入口，任何新平台 `_enrich_push_metadata` 覆写都不得跳过它。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 定时任务与上行消息交错 | `run_in_session` 复用 `_session_lock`（`src/octop_gateway/manager.py:384-385`） | 与入站共享同一把锁，防同会话交错 |
| 通道被移除后延迟推送 | `ChannelManager._admit` 的 dispatch 二次校验（`:745-750`） | 返回 `None` 拒绝；`push_*` 自身因 `get_channel` 为 `None` 抛 `ValueError` |
| manager 已停止 | `stop()` 清空 `_queues`/`_session_locks`（`:241-242`） | 推送入口仍可调用但底层适配器已 `stop()`，由各 `_send_*` 处理 |
| 稀疏 subject 缺路由键 | `alias_subject_fields` 的 `setdefault`（`src/octop_gateway/push_routing.py:39-40`） | 用 `subject_id` 兜底，不覆盖显式值 |
| 主动推送结果不确定 | `InboundReceipt` 只覆盖当前 dispatch（`docs/inbound-admission.md:64`） | 独立主动推送不构成回执，宿主不得据失败盲目重发 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增平台一次性元数据键**：必须同步 `src/octop_gateway/push_routing.py:8-28` 的 `EPHEMERAL_PUSH_META`，否则定时任务会携带过期引用；同时检查该平台 `_enrich_push_metadata` 覆写（`src/octop_gateway/channel.py:504-506` 为基类空实现）。
- **改 `alias_subject_fields` 语义**：`setdefault` 只补缺失键（`:40`），改成覆盖会破坏显式路由；同步 `tests/test_push_routing.py`。
- **改限流入口**：`push_message`/`push_text`（`:508-534`）与 `reply_*`（`:447-479`）必须成对修改，且 `_send_*` 抽象契约禁止回调公共入口（`:544-567`）。
- **改 iLink 上下文令牌**：`WEIXIN_CONTEXT_TOKEN_KEY`（`:46`）与 `WeixinAPIClient.send_items` 的 `msg.context_token`（`src/octop_gateway/channels/weixin/api.py:175`）联动。
- **必跑流程闭环回归**：`pytest tests/test_push_routing.py tests/channels/test_weixin.py tests/channels/test_wecom.py tests/channels/test_telegram.py`。

全流程总表见 [`index.md`](index.md)，字段级映射见 [`../integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)，配置键见 [`../contracts/configuration.md`](../contracts/configuration.md)。
