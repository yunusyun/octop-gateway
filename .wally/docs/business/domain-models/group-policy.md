---
kind: domain-model
scope: group-policy
status: draft
origin: generated
source_paths: [src/octop_gateway/group_context.py, src/octop_gateway/models.py, src/octop_gateway/channel.py]
symbols: [GroupVisibility, GroupActivation, GroupHistoryMode, GroupContextPolicy, GroupContextConfig, GroupContextManager, GroupContext, GroupContextMessage, prepare, resolve, _overlay]
upstream: [business/domain-models/index.md, business/wf-group-admission.md]
downstream: [architecture/core-engine.md, contracts/configuration.md]
---

# 聚合实体：群会话策略与被动上下文（group-policy）

`GroupContextConfig`（可序列化默认策略 + `groups` 覆盖）经 `resolve()` 折叠为冻结的 `GroupContextPolicy`，`GroupContextManager` 用内存 `deque` 维护被动群聊缓冲，并把结果注入 `InboundMessage.group_context` 与 `allowed_tools`。业务流程见 [`../wf-group-admission.md`](../wf-group-admission.md)，枚举字面量见 [`../../contracts/configuration.md`](../../contracts/configuration.md)。

## 1. 实体关系图

```mermaid
erDiagram
    GROUP_CONTEXT_CONFIG ||--o{ GROUP_OVERRIDE : "groups"
    GROUP_CONTEXT_CONFIG ||--|| GROUP_CONTEXT_POLICY : "resolve"
    GROUP_CONTEXT_MANAGER ||--o{ GROUP_BUFFER : "_buffers"
    GROUP_BUFFER ||--o{ GROUP_CONTEXT_MESSAGE : "deque"
    INBOUND_MESSAGE ||--o| GROUP_CONTEXT : "group_context"
    GROUP_CONTEXT ||--o{ GROUP_CONTEXT_MESSAGE : "messages"
    GROUP_CONTEXT_CONFIG {
        bool enabled
        str visibility
        str activation
        str history
        int history_limit
        float history_ttl_seconds
        bool clear_after_reply
        bool owner_commands_only
        bool owner_tools_only
        list owner_ids
    }
    GROUP_CONTEXT_POLICY {
        bool enabled
        GroupVisibility visibility
        GroupActivation activation
        GroupHistoryMode history
        int history_limit
        float history_ttl_seconds
        bool clear_after_reply
        bool owner_commands_only
        tuple owner_ids
        bool owner_tools_only
        bool capability_degraded
    }
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `GroupVisibility` | `StrEnum` | `AUTO` | `auto`/`all`/`mention_recent`/`mention_only` | `src/octop_gateway/group_context.py:79-85` |
| `GroupActivation` | `StrEnum` | `MENTION` | `mention`/`always`；`always` 仅在 `visibility=all` 生效 | `:88-92`、`:378-384` |
| `GroupHistoryMode` | `StrEnum` | `RECENT` | `recent`/`none` | `:95-99` |
| `GroupContextPolicy.enabled` | `bool` | `False` | 关闭时 `prepare` 把 `group_context` 置 `None`（`:322-324`） | `:106` |
| `GroupContextPolicy.visibility` | `GroupVisibility` | `AUTO` | 平台授予的可见性，与激活分离 | `:107`、`:122-125` |
| `GroupContextPolicy.activation` | `GroupActivation` | `MENTION` | 机器人自身回复行为 | `:108` |
| `GroupContextPolicy.history` | `GroupHistoryMode` | `RECENT` | 是否把被动群聊附加到下一回合 | `:109` |
| `GroupContextPolicy.history_limit` | `int` | `10` | `max(0, ...)`；`buffered[-limit:]` 截断（`:356`） | `:110`、`:192` |
| `GroupContextPolicy.history_ttl_seconds` | `float` | `300.0` | `max(0.0, ...)`；`<=0` 直接清空缓冲（`:463-465`） | `:111`、`:193` |
| `GroupContextPolicy.clear_after_reply` | `bool` | `True` | 成功回复后 `mark_replied` 清空缓冲 | `:112`、`:391-398` |
| `GroupContextPolicy.owner_commands_only` | `bool` | `True` | 旧 JSON/Python 配置缺省即开启（`README.md:282-285`） | `:113`、`:157` |
| `GroupContextPolicy.owner_ids` | `tuple[str, ...]` | `()` | `_owner_ids` 去重且拒绝空串/非字符串（`:73-76`） | `:114`、`:159` |
| `GroupContextPolicy.owner_tools_only` | `bool` | `False` | 兼容默认关闭；`enabled=false` 时仍生效 | `:115`、`:158` |
| `GroupContextConfig.groups` | `dict[str, dict]` | `{}` | 支持 `"*"` 通配与 `conversation_id` 精确覆盖（`:177-182`） | `:135` |
| `GroupContextConfig.plugin_group_settings` | `dict[str, bool]` | `{}` | 由 `ChannelConfig.from_dict` 从非策略字段提取布尔插件开关（`src/octop_gateway/channel.py:170-176`） | `src/octop_gateway/channel.py:130` |
| `GroupContext.conversation_id` / `visibility` / `activation` | `str` | 必填 | 写入 `InboundMessage.group_context`（`:352-358`） | `src/octop_gateway/models.py:161-163` |
| `GroupContext.messages` | `list[GroupContextMessage]` | `[]` | `buffered[-history_limit:]` | `src/octop_gateway/models.py:164` |
| `GroupContext.capability_degraded` | `bool` | `False` | `_effective_activation` 降级时置 `True` | `src/octop_gateway/models.py:165`、`:357` |
| `_OCTOP_COMMANDS` | `frozenset[str]` | 34 项 | 内置斜杠命令名注册表（`README.md:297-301`） | `src/octop_gateway/group_context.py:27-64` |
| `_OCTOP_COMMAND_RE` | `re.Pattern` | `^\s*/([a-zA-Z][\w-]*)(?:\s[\s\S]*)?$` | 仅行首命令命中 | `:26` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| `GroupContextConfig` | 内存 dataclass，来自宿主 dict/JSON | `GroupContextConfig.from_dict`（`src/octop_gateway/group_context.py:140-160`）、`ChannelConfig.from_dict`（`src/octop_gateway/channel.py:166-176`） | `GroupContextManager.__init__`（`:227-229`）、`resolve`（`:162-183`） | 构造期一次性；`groups` 覆盖在 `resolve` 内叠加 |
| `GroupContextPolicy` | 冻结 dataclass | `_policy_from_mapping`（`:186-198`）、`_overlay`（`:200-214`） | `accepts`/`prepare`/`should_persist_media`/`policy_for` | `frozen=True` 不可变（`:102`） |
| `_buffers` | `dict[str, deque[GroupContextMessage]]` | `_append`（`:433-460`） | `_merge_messages`（`:361-376`）、`prepare`（`:338-346`）、`clear`（`:400-405`） | 纯内存；`deque` 按 `history_limit` 与 TTL 淘汰；**重启即清空** |
| `InboundMessage.group_context` | 内存 Pydantic 字段 | `prepare`（`:352-358`） | 宿主 `MessageProcessor`、`should_persist_media`（`:282-287`） | 单次 dispatch 有效 |
| `InboundMessage.allowed_tools` | 内存字段 | `prepare` 非 owner 置 `[]`（`:314-319`） | 宿主运行时（须自行透传，见 `README.md:310-315`） | `merge_messages` 取交集（`src/octop_gateway/utils.py:103-124`） |
| `_known_subjects` | 内存字典 | `_track_subject`（`src/octop_gateway/channel.py:804-841`） | `resolve_push_subject`（`:483-502`） | 跨回合持久（进程内） |

## 4. 策略解析优先级与覆盖规则

```text
GroupContextConfig.from_dict(data)  src/octop_gateway/group_context.py:140-160
  ├─ enabled/visibility/activation/history 取 data 或默认值
  ├─ history_limit = int(str(data.get("history_limit", 10)))
  ├─ history_ttl_seconds = float(str(data.get("history_ttl_seconds", 300.0)))
  ├─ owner_commands_only/owner_tools_only 经 _owner_only 校验 bool  src/octop_gateway/group_context.py:67-70
  ├─ owner_ids 经 _owner_ids 去重并校验非空字符串  :73-76
  └─ groups：仅接受 str conversation_id + dict override  :142-147

resolve(conversation_id)  :162-183
  ├─ _policy_from_mapping(默认字段) -> base policy
  ├─ [if groups.get("*") is dict] _overlay(base, wildcard)
  └─ [if groups.get(conversation_id) is dict] _overlay(base, specific)

_resolve_policy(message)  :407-415
  ├─ policy_id = metadata["group_policy_id"] or conversation_id  :417-422
  ├─ policy = config.resolve(policy_id)
  └─ [if context_id != policy_id and groups.get(context_id)] 再叠加一次精确覆盖
```

`README.md:250-308` 给出完整 JSON 示例：`visibility` 取 `auto`/`all`/`mention_recent`/`mention_only`，`activation` 取 `mention`/`always`，`history` 取 `recent`/`none`，`groups` 可对每个原生群 ID 覆盖；`owner_ids` 对 QQ 群须用 `author.member_openid` 而非 QQ 号或群 ID（`README.md:291-293`）。

## 5. 字段增删改共变清单（Schema Change Playbook）

- 新增策略字段：同步 `GroupContextConfig`（`:118-138`）→ `GroupContextPolicy`（`:102-115`）→ `_policy_from_mapping`（`:186-198`）→ `_overlay`（`:200-214`）→ `README.md:250-308` JSON 示例 → `tests/test_group_context.py`；漏一处会让 `groups` 覆盖失效。
- 新增内置命令：同步 `_OCTOP_COMMANDS`（`:27-64`）与 `README.md:297-301` 的注册表对齐约定，否则 `owner_commands_only` 会把新命令当普通消息放行。
- 改 `owner_ids` 校验：`_owner_ids`（`:73-76`）拒绝空串与非字符串并 `dict.fromkeys` 去重；`_is_owner`（`:266-268`）额外排除 `""`/`"unknown"`。
- 改 `allowed_tools` 语义：`prepare`（`:314-319`）与 `utils.merge_messages`（`src/octop_gateway/utils.py:103-124`）成对修改；`examples/backends/octop_harness.py:539-544` 当前**未透传**该字段，端到端工具限制由宿主运行时负责（`README.md:310-315`、`:376`）。
- 必跑：`pytest tests/test_group_context.py tests/test_channel_config.py tests/channels/test_qq_group_commands.py`。

策略执行流程见 [`../wf-group-admission.md`](../wf-group-admission.md)，全量配置键见 [`../../contracts/configuration.md`](../../contracts/configuration.md)。
