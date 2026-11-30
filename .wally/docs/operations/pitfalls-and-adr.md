---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [src/octop_gateway/__init__.py, src/octop_gateway/channel.py, src/octop_gateway/push_routing.py, src/octop_gateway/utils.py, src/octop_gateway/channels/__init__.py, src/octop_gateway/channels/feishu_dedup.py, AGENTS.md]
symbols: [__all__, _clean_output, EPHEMERAL_PUSH_META, merge_messages, _LazyBuiltinDict, FeishuDedupStore, ChannelConfig]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/boundary.md]
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

汇总决定本仓代码结构的硬性设计权衡、Agent 修改时极易误踩的隐式耦合，以及源码中仍可 `grep` 到但**当前主链路已不挂载/未定义**的悬空符号。架构分层权威表述见 `AGENTS.md:131-138`；错误降级标识见 [`../contracts/error-codes.md`](../contracts/error-codes.md)。

## 1. 核心架构决策与不可违背的工程约束（Key ADRs）

| 编号 | 决策主题 | 核心实现机制与源码锚点 | Agent 修改时必须遵守的硬约束 |
|---|---|---|---|
| `ADR-01` | 扁平两层模块结构 | 核心层 9 个模块 + `channels/` 适配层，`AGENTS.md:83-104`、`:131-138` | 禁止引入复杂分层/打包构建；Core 层禁止 import 任何 `channels/*`，适配器之间禁止互相 import |
| `ADR-02` | 共享入站模板不可替换 | `BaseChannel.handle_inbound`（`src/octop_gateway/channel.py:843-862`），`_preprocess_inbound` 注释明确「should not replace the shared template」（`:878-885`） | 流式/协议专用适配器可覆写 `_process_inbound`（`:948`），但必须保留 preparation/finalization 生命周期 |
| `ADR-03` | 单一限流槽 | `_acquire_rate_slot`（`:435-443`）只在公共 `reply_*`/`push_*` 各取一次；`_send_*` 抽象契约禁止回调公共入口（`:544-567`） | 新增出站方法不得在 `_send_*` 内部再取令牌，否则一条可见消息重复消耗 |
| `ADR-04` | `ERROR` 终止与显式流闭合 | `close_event_stream`（`src/octop_gateway/utils.py:25-42`）带 `STREAM_CLOSE_TIMEOUT=5.0`，`_process_inbound` 的 `finally`（`src/octop_gateway/channel.py:1083-1090`） | 宿主清理逻辑必须放在生产者 `finally`；持久失败历史须在产出 `ERROR` 之前落盘 |
| `ADR-05` | 判别联合 + Pydantic v2 | `ContentPart` 用 `Field(discriminator="type")`（`src/octop_gateway/models.py:116-119`） | 新增内容类型必须同时扩展 5 个模型与 `ContentType` 枚举，否则反序列化报错 |
| `ADR-06` | 懒加载注册中心 | `_LazyBuiltinDict`（`src/octop_gateway/channels/__init__.py:78-132`）用 `importlib.import_module` 按需装载 | 导入 `octop_gateway` 不得拖入任何平台 SDK；`src/octop_gateway/manager.py:15-27` 的 Config 导入必须留在 `TYPE_CHECKING` 块 |
| `ADR-07` | 回复与推送元数据分离 | `resolve_push_subject` → `strip_ephemeral_push_meta`（`src/octop_gateway/channel.py:483-502`、`src/octop_gateway/push_routing.py:50-54`） | 新增一次性上行元数据键必须同步 `EPHEMERAL_PUSH_META`（`src/octop_gateway/push_routing.py:8-28`），否则定时任务携带过期引用 |
| `ADR-08` | 群可见性与激活分离 | `GroupContextConfig`（`src/octop_gateway/group_context.py:118-138`）与 `_effective_activation`（`:378-384`） | `always` 仅在 `visibility=all` 生效，否则降级并置 `capability_degraded=True` |
| `ADR-09` | 凭据不落盘 | QR 一次性密钥仅存 `_bind_keys` 内存（`src/octop_gateway/channels/qq/login_qr.py:74`、`:112-143`） | 凭据持久化由宿主负责（`README.md:238-240`）；`AGENTS.md:597-602` 要求密钥不回显、不写日志 |
| `ADR-10` | 无构建原生前端 / 纯 asyncio | `README.md:46`、`:203-218`，`pyproject.toml:11` | 禁止引入前端打包步骤；SDK 回调线程须 `call_soon_threadsafe` 重入事件循环 |

## 2. 修改高危雷区与隐式耦合表（Danger Zones & Hidden Couplings）

| 高危源码位置（`路径:行号`） | 涉及符号 | 隐蔽陷阱机制（为什么直接改会出 Bug） | 安全修改标准动作 |
|---|---|---|---|
| `src/octop_gateway/push_routing.py:8-28` | `EPHEMERAL_PUSH_META` | **一次性键清单**：漏加新键会让定时任务携带过期 `msg_id`/`response_url` 走被动回复路径；误加持久键（如 `weixin_context_token`）会让 iLink 主动推送失去上下文 | 新增平台 `_enrich_push_metadata` 时同步此集合，并跑 `tests/test_push_routing.py` |
| `src/octop_gateway/utils.py:103-124` | `merge_messages` | **工具天花板取交集**：`allowed_tools` 用 `set.intersection`，改成并集会放大非 owner 权限；`metadata` 只补缺失键（`:113-115`）、`timestamp` 取最早 | 改合并语义必须同步 `src/octop_gateway/group_context.py:314-319` 与 `tests/channels/test_qq_group_commands.py` |
| `src/octop_gateway/channel.py:1171-1227` | `_clean_output` | **遗留 `<think>` 标签正则**：现代处理器应产出 `THINKING_DELTA` 事件，本方法是兼容旧后端的 fallback；擅自删除会让裸 `<think>` 泄漏给用户 | 保留 fallback，新增事件类型走结构化枚举而非扩展正则 |
| `src/octop_gateway/channels/feishu_dedup.py:93-104` | `feishu_seen` DDL | **无 `ALTER TABLE` 迁移**：`CREATE TABLE IF NOT EXISTS` 对已有库不动结构，新增字段在旧库上查询失败 | 手工迁移现有 SQLite 文件，并回归 `tests/channels/test_feishu.py` |
| `src/octop_gateway/channel.py:132-180` | `ChannelConfig.from_dict` | **未知键静默忽略 + `field_aliases` 旧键映射**：拼错字段不报错而是回退默认值，配置「看似生效实则未生效」 | 新增字段同步 `field_aliases`（`:199`）与 `tests/test_channel_config.py`，用显式断言验证 |
| `src/octop_gateway/channels/__init__.py:78-132` | `_LazyBuiltinDict` | **按需装载 + `contextlib.suppress(Exception)`**：单个 SDK 缺失被静默吞掉，`keys()`/`values()` 才 `_ensure_loaded()` 全量装载（`:85-93`） | 不要凭 `BUILTIN_CHANNELS` 是否已加载判断 SDK 可用；parity 测试守护 `_CHANNEL_MAP`/`_CLASS_NAMES`/`ChannelKind` 三者一致 |
| `src/octop_gateway/group_context.py:27-64` | `_OCTOP_COMMANDS` | **34 项命令名注册表**：`README.md:297-301` 明确新增 Octop 命令须保持此集合对齐；漏登记会让 `owner_commands_only` 把新命令当普通消息放行 | 新增内置斜杠命令同步该冻结集合与 `tests/test_group_context.py` |
| `src/octop_gateway/channels/weixin/api.py:85-93` | `_headers` | **旧鉴权方案被服务端拒绝**：注释（`:3-13`）明确 `Authorization: ilink_bot_token <token>` 且无 `X-WECHAT-UIN` 会导致 `errcode=-14 session timeout` 无限循环 | 不得简化 header；`X-WECHAT-UIN` 由 `_wechat_uin()` 每次随机生成（`:58-60`） |
| `src/octop_gateway/channels/qq/channel.py:509-515` | Markdown 降级判定 | **仅两个明确拒绝码允许重试**：`status==400` 且 `code in (304036, 40034127)`；其他失败直接抛错，避免不确定送达下的重复消息 | 新增码前确认属「明确能力拒绝」，见 [`../integrations/downstream/qq-bot.md`](../integrations/downstream/qq-bot.md) |
| `src/octop_gateway/channel.py:447-479` / `:508-534` | `reply_*` / `push_*` | **回执与限流耦合**：`attempted` 在 `_send_*` 前置、`delivered` 在后置；跳过公共入口直接调 `_send_*` 会让回执与限流都失效 | 新增出站路径走公共入口，见 [`../contracts/api/channel-api.md`](../contracts/api/channel-api.md) |

## 3. 存量死路径与历史兼容保留代码警示（Legacy / Unmounted Code Traps）

> **极其重要**：以下符号在源码中仍可 `grep` 到，但**当前主链路未定义/未挂载**。防止 Agent 搜到同名后改错地方，导致修改在运行态完全不生效。

| 存量代码位置（`路径:行号`） | 符号 / 页签 / 配置名 | 当前真实状态（未挂载 / 仅旧版回退 / Alias 重定向） | 当前真正生效的主入口位置 |
|---|---|---|---|
| `src/octop_gateway/__init__.py:49` | `DASHBOARD_CHANNEL_ID` | **悬空导出**：列于 `__all__` 但本文件 `:16-46` 未 import，全仓 `src/` 无其它定义（`grep` 仅命中此行）；`from octop_gateway import *` 会触发 `AttributeError` | 当前无对应实现；公共导出面以 `:16-46` 实际 import 的符号为准 |
| `src/octop_gateway/__init__.py:62` | `DashboardChannel` | **悬空导出**：同上，列于 `__all__`（`:62`）但无 import 与定义 | 当前无对应实现；12 个内置通道见 `src/octop_gateway/channels/__init__.py:12-25` |
| `src/octop_gateway/channel.py:1171-1227` | `_clean_output` 的 `<think>` 正则 | **仅旧后端回退**：现代处理器应产出 `THINKING_DELTA`（`src/octop_gateway/models.py:133`、`:269-279`），注释明确「With proper MessageEventType usage, this method becomes a no-op」（`:1189-1191`） | 结构化事件分派在 `src/octop_gateway/channel.py:996-1065` |
| `src/octop_gateway/channels/qq/channel.py:1655-1656` | legacy `Bot <appId>.<token>` 鉴权头 | **仅无 OAuth token 时的兼容回退**；优先 `QQBot <access_token>`（`:1653-1654`） | `_fresh_auth_headers`（`:1658-1661`）与 `_auth_headers`（`:1648-1656`） |
| `src/octop_gateway/channels/feishu.py:172-196` | `_ws_domain` 自定义域名分支 | **仅非默认域名时生效**：`lower in ("", "feishu", "cn")` 返回 `None`（`:189-190`），默认走 SDK 内置域名 | `_api_base`（`:172-182`）与 `_start_ws_client`（`:208`） |
| `src/octop_gateway/channels/__init__.py:50` | `SUPPORTED_CHANNEL_KINDS` | **兼容快照**：冻结自 `_CHANNEL_MAP`，不含运行时插件 kind（注释 `:49` 明确是 builtin compatibility snapshot） | 含插件的当前集合用 `registered_channel_kinds()`（`:138-140`） |
| `src/octop_gateway/channels/weixin/api.py:11-13` 注释 | 旧 `AuthorizationType` 用法 | **已被服务端拒绝的历史方案**：仅作为「勿回退」警示保留在注释中 | 当前 `_headers`（`:85-93`） |
| `examples/backends/octop_harness.py:539-544` | `_build_request` 返回的 4 个键 | **未透传 `allowed_tools`**：库侧产出该字段（`src/octop_gateway/models.py:184-185`），`README.md:376` 要求宿主透传，但示例后端只返回 `messages`/`thread_id`/`user`/`source` | 端到端工具限制须由宿主运行时实现，见 [`boundary.md`](boundary.md) |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 清理悬空导出：若补齐 `DASHBOARD_CHANNEL_ID`/`DashboardChannel` 实现，须同步 `src/octop_gateway/__init__.py:16-46` import、`:48-96` `__all__` 与 `tests/` 的导出一致性断言；若判定为废弃，应从 `__all__` 移除而非留空。
- 改任意 ADR 约束：先核对 `AGENTS.md:131-138` 的两层红线与 `tests/test_channel_registration.py` 的 parity 守护。
- 改雷区清单：同步本页 §2、对应契约页与精准回归测试（见 [`dev-and-test.md`](dev-and-test.md) §2）。
- 必跑：`make all` + `pytest tests/test_models.py tests/test_utils.py tests/test_group_context.py tests/test_channel_registration.py`。

认知边界与外部黑盒见 [`boundary.md`](boundary.md)，全量接口清单见 [`../contracts/api-reference.md`](../contracts/api-reference.md)。
