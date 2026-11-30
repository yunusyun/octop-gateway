---
kind: workflow
scope: WF-02
status: draft
origin: generated
source_paths: [src/octop_gateway/group_context.py, src/octop_gateway/channel.py, src/octop_gateway/manager.py, docs/inbound-admission.md]
symbols: [GroupContextManager, GroupContextConfig, GroupContextPolicy, accepts, prepare, should_persist_media, mark_replied, _effective_activation, _merge_messages, _append, _expire]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/group-policy.md, operations/runbook-and-observability.md]
---

# WF-02 · 群会话治理：激活、被动上下文与 owner 工具保护

`WF-02` 把「平台授予的可见性」与「机器人是否回复」分离，并在媒体下载、批处理、工具权限三处 fail-closed。策略核心在 `GroupContextManager`（`src/octop_gateway/group_context.py:224`），配置解析在 `GroupContextConfig.from_dict`（`:140-160`），宿主准入钩子在 `ChannelManager._admit`（`src/octop_gateway/manager.py:737-770`）。字段级精度见 [`business/domain-models/group-policy.md`](domain-models/group-policy.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
InboundMessage -> _worker_loop  src/octop_gateway/manager.py:791
  ├─ [guard 1] group_context_manager.accepts(message)  src/octop_gateway/manager.py:792
  │    └─ _is_group(msg)  src/octop_gateway/group_context.py:255-258
  │         └─ [if owner_commands_only and _is_octop_command(text)] _is_owner(sender_id)  :261-268
  │              └─ 非 owner 命令 -> logger.debug("non_owner_blocked_in_group") -> False -> continue
  ├─ [guard 2] _admit(...) 宿主 AdmissionHandler  src/octop_gateway/manager.py:737-770
  │    └─ [if handler 异常] 普通群消息 fail-closed，命令/DM/提及保留路由  :756-764
  └─ handle_inbound -> _prepare_inbound  src/octop_gateway/channel.py:898-941
       ├─ [guard 3] group_context.accepts(message)  :908-909
       ├─ [if force_activation] policy.enabled and visibility=="all"  :911-914
       ├─ [media] should_persist_media(message)  src/octop_gateway/group_context.py:275-302
       │    └─ 当前回合媒体恒保留；被动群媒体仅 visibility!=MENTION_ONLY 且 history=RECENT 且 limit>0 才下载
       ├─ group_context.prepare(message, force_activation)  :308-359
       │    ├─ [if owner_tools_only and not _is_owner] message.allowed_tools = []  :314-319
       │    ├─ [if not conversation_id] 返回 None 或原消息  :320-321
       │    ├─ [if not policy.enabled] group_context=None  :322-324
       │    ├─ _expire(conversation_id, policy, now)  :326、:462-473
       │    ├─ activation, capability_degraded = _effective_activation(policy)  :327、:378-384
       │    ├─ should_process = force_activation or ALWAYS or bot_mentioned  :330-332
       │    │    └─ [else] 非 MENTION_ONLY 且 RECENT -> _append 被动缓冲，返回 None  :333-336
       │    ├─ buffered = _merge_messages(platform_messages, _buffers[id])  :338-346、:361-376
       │    ├─ [filter] 丢弃非 owner 命令；history=NONE 或 MENTION_ONLY 清空  :347-350
       │    └─ message.group_context = GroupContext(..., messages=buffered[-limit:])  :352-358
       └─ [return] (message, subject)
  ... 处理器执行 ...
  └─ _finalize_inbound(succeeded) -> mark_replied  src/octop_gateway/channel.py:943-946、src/octop_gateway/group_context.py:391-398
       └─ [if enabled and clear_after_reply] _buffers.pop(conversation_id)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 内置命令识别 | `_is_octop_command`（`src/octop_gateway/group_context.py:270-273`） | `_OCTOP_COMMAND_RE = ^\s*/([a-zA-Z][\w-]*)(?:\s[\s\S]*)?$`（`:26`），且命令名在 `_OCTOP_COMMANDS` 34 项冻结集合（`:27-64`） | 仅行首斜杠命令命中；内联 `/model`、URL、路径、代码块、未知命令均视为普通消息 | 无写入 |
| owner 判定 | `_is_owner`（`:266-268`） | `sender_id` 是 `str`、非 `""`/`"unknown"`、且在 `policy.owner_ids` 中 | 非 owner 的内置命令在 `accepts` 阶段被静默丢弃（`README.md:303-304`） | 排除于被动上下文 |
| 配置解析 | `GroupContextConfig.from_dict`（`:140-160`） | `owner_commands_only` 默认 `True`、`owner_tools_only` 默认 `False`（`:157-158`）；`owner_ids` 需为非空字符串列表，`_owner_ids` 去重（`:73-76`） | 非法 bool 抛 `ValueError(f"{name} must be a boolean")`（`:67-70`） | 构造 `GroupContextConfig` |
| 策略叠加 | `resolve`（`:162-183`） | 先 `*` 通配覆盖，再 `conversation_id` 精确覆盖（`_overlay` `:200-214`） | `_policy_from_mapping` 对 `history_limit` 取 `max(0, ...)`、`ttl` 取 `max(0.0, ...)`（`:192-193`） | 得 `GroupContextPolicy` |
| 可见性/激活降级 | `_effective_activation`（`:378-384`） | `activation == ALWAYS and visibility != ALL` | 返回 `(MENTION, True)`，即降级为提及激活并置 `capability_degraded=True` | 写入 `GroupContext.capability_degraded`（`:357`） |
| 强制激活 | `prepare`（`:328-329`） | `force_activation and visibility != ALL` | 返回 `None`，不允许强制触发（`docs/inbound-admission.md:25-26`） | 无写入 |
| 被动上下文保留 | `should_persist_media`（`:275-302`） | 当前回合媒体恒 `True`；被动群媒体需 `visibility != MENTION_ONLY and history == RECENT and history_limit > 0` | 不满足则不下载媒体 | 省流量/避免陈旧上下文 |
| 缓冲条数与 TTL | `_append`（`:433-460`）、`_expire`（`:462-473`） | `history_limit` 默认 `10`、`history_ttl_seconds` 默认 `300.0`（`GroupContextPolicy` `:110-111`） | 超条数 `popleft()`；`timestamp < now - ttl` 逐条淘汰；`ttl<=0` 直接清空缓冲 | `deque[GroupContextMessage]` |
| 去重合并 | `_merge_messages`（`:361-376`） | key = `message_id` 或 `f"{sender_id}\0{text}\0{media}"`（`:371`） | `seen` 集合去重，平台上下文与本地缓冲合并 | 减少重复上下文 |
| 工具天花板 | `prepare`（`:314-319`） | `owner_tools_only and not _is_owner(...)` | `message.allowed_tools = []`，仍可聊天但禁用工具 | 运行时须透传该字段（`README.md:310-315`） |
| 权限降级清理 | `clear`（`:400-405`） | 删除 `conversation_id` 及其 `f"{id}:thread:"` 前缀的全部缓冲 | 立即丢弃旧内存缓冲（`README.md:318-322`） | `_buffers` 淘汰 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> observed : 群消息可见
    observed --> buffered : 未触发激活且 RECENT 且非 MENTION_ONLY
    observed --> activated : bot_mentioned 或 ALWAYS 或 force_activation(ALL)
    observed --> dropped : 非 owner 命令或准入拒绝
    buffered --> merged : 下回合触发时并入 GroupContext.messages
    activated --> replied : 处理器成功
    replied --> cleared : clear_after_reply 且 mark_replied
    replied --> retained : 失败回合保留缓冲
    retained --> [*]
    cleared --> [*]
```

- **不可违反的业务不变量**：`always` 激活仅在 `visibility=all` 时生效，否则被降级并标 `capability_degraded`（`src/octop_gateway/group_context.py:378-384`）；`owner_commands_only` 与 `owner_tools_only` 在 `enabled=false` 时**仍生效**（`README.md:305-306`），后者仅 `enabled` 控制激活/上下文处理，不控制权限保护。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 同一 `message_id` 重复投递 | `_append` 检查 `any(item.message_id == entry.message_id ...)`（`:456-457`） | 直接 return，不重复入缓冲 |
| 平台上下文与本地缓冲重复 | `_merge_messages` 的 `seen` 集合（`:368-375`） | 按 `message_id` 或 `sender/text/media` 组合键去重 |
| 合并消息放大工具权限 | `utils.merge_messages` 对 `allowed_tools` 取交集（`src/octop_gateway/utils.py:103-124`） | 天花板只收紧；`README.md:313-315` 要求保护组保持各发送者触发独立 |
| 准入钩子异常 | `_admit` 的 `except Exception`（`src/octop_gateway/manager.py:756-764`） | 普通群消息 fail-closed，命令/DM/提及保留路由 |
| 平台权限降级 | `clear(conversation_id)`（`src/octop_gateway/group_context.py:400-405`） | 立即清空旧缓冲，TTL 兜底防止陈旧上下文 |
| 无 `owner_ids` | `_is_owner` 恒为假（`:266-268`） | 所有内置群命令被拒；`README.md:293-294` 要求显式配置 owners |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增内置斜杠命令**：必须同步 `_OCTOP_COMMANDS` 冻结集合（`src/octop_gateway/group_context.py:27-64`）与 `README.md:297-301` 的「保持名称注册表对齐」约定，否则新命令会被 `owner_commands_only` 误放行。
- **改策略字段**：`GroupContextConfig`（`:118-138`）→ `GroupContextPolicy`（`:102-115`）→ `_policy_from_mapping`（`:186-198`）→ `_overlay`（`:200-214`）四处同步，并更新 `README.md:250-308` 的 JSON 示例与 `tests/test_group_context.py`。
- **改 `allowed_tools` 语义**：`prepare`（`:314-319`）与 `utils.merge_messages`（`src/octop_gateway/utils.py:103-124`）成对修改；`README.md:310-315` 明确宿主必须透传到实现回合级工具限制的运行时，单独升级网关不构成端到端权限生效。
- **改准入钩子**：`docs/inbound-admission.md:3-12`、`:50-62` 与 `ChannelManager.set_inbound_handler`（`src/octop_gateway/manager.py:143-151`）、`BaseChannel._set_inbound_admission_enabled`（`src/octop_gateway/channel.py:373-378`）联动。
- **必跑流程闭环回归**：`pytest tests/test_group_context.py tests/channels/test_qq_group_commands.py tests/channels/test_qq_group_info.py tests/test_manager.py`。

策略字段字典与读写归属见 [`domain-models/group-policy.md`](domain-models/group-policy.md)，全流程总表见 [`index.md`](index.md)。
