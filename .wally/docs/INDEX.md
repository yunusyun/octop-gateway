# octop-gateway · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:L起-L止`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，后续重跑知识库严禁覆盖。基准提交：`chore/wally-init-20261129-c89957` @ `5f627f6ca3c686188ec6a720184a51a7e6a44d74`（短 `5f627f6`）；本次为 `FULL` 全量生成，未发现受保护页面。
> 4. **SOP 外部权威页**：`apis/`、`sqls/`、`unittest/`、`integration_test/`、`devops/` 下 7 篇由 `wally-init` 维护，见文末「外部引用页」，本知识库只链接不改写。

**定性**：`octop-gateway` 是纯 `asyncio` 的 Python 3.12+ 库（PyPI wheel），宿主写一次 `MessageProcessor` 异步生成器，`ChannelManager` 用队列与 worker 编排 12 个平台 `BaseChannel` 适配器，把各平台原生事件统一为 `InboundMessage` / `MessageEvent` 流并按平台字典投递；**无 HTTP 服务、无 Dockerfile、无常驻端口**。本仓在 Octop 技术栈中承担「IM 平台 ↔ Agent 运行时」的协议与消息抽象层。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给下游**（高频网关/编排需求） | [参数组装与字段映射](integrations/topology-and-mapping.md) → `integrations/downstream/<目标下游>.md` → [入向接口参考](contracts/api-reference.md) |
| **新增/修改本仓对外接口或命令** | [入向接口参考](contracts/api-reference.md) → [适配器契约](contracts/api/channel-api.md) → [错误码字典](contracts/error-codes.md) |
| **对接新下游接口 / 修改下游返回解析** | [上下游集成总览](integrations/index.md) → `integrations/downstream/<目标下游>.md` → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转逻辑** | [业务能力总表](business/index.md) → [群准入流程](business/wf-group-admission.md) → [群策略模型](business/domain-models/group-policy.md) |
| **新增/修改定时任务或后台异步队列** | [调度与 Worker](architecture/manager-workers.md) → [配置与开关手册](contracts/configuration.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **定位报错 / 异常码 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **新增一个 IM 平台适配器** | [适配器总表](architecture/channel-adapters.md) → `integrations/downstream/<同类平台>.md` → [构建与单测映射](operations/dev-and-test.md) |
| **确认知识库覆盖边界 / 外部黑盒** | [认知边界声明](operations/boundary.md) → [组件总表](architecture/index.md) → [部署与运行时](operations/deployment-and-runtime.md) |

---

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

> 当用户直接指定修改某个源码目录或文件时，由此表 O(1) 反查对应知识文档：

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `src/octop_gateway/channel.py` | `Core Engine`（共享入站模板） | [`architecture/core-engine.md`](architecture/core-engine.md) | [`contracts/api/channel-api.md`](contracts/api/channel-api.md) |
| `src/octop_gateway/manager.py` | `Async Worker`（队列与会话锁） | [`architecture/manager-workers.md`](architecture/manager-workers.md) | [`contracts/api/manager-api.md`](contracts/api/manager-api.md) |
| `src/octop_gateway/models.py` | `Domain Model`（统一消息模型） | [`business/domain-models/message-models.md`](business/domain-models/message-models.md) | [`overview/glossary.md`](overview/glossary.md) |
| `src/octop_gateway/group_context.py` | `Group Policy`（群策略引擎） | [`business/wf-group-admission.md`](business/wf-group-admission.md) | [`business/domain-models/group-policy.md`](business/domain-models/group-policy.md) |
| `src/octop_gateway/media.py` / `push_routing.py` / `constraints.py` / `format_tables.py` / `utils.py` | `Data & Transport` | [`architecture/media-and-transport.md`](architecture/media-and-transport.md) | [`contracts/configuration.md`](contracts/configuration.md) |
| `src/octop_gateway/channels/__init__.py` | `Registration`（懒加载注册中心） | [`architecture/channel-adapters.md`](architecture/channel-adapters.md) | [`contracts/api/models-and-registration.md`](contracts/api/models-and-registration.md) |
| `src/octop_gateway/channels/feishu.py` | `Downstream Wrapper`（飞书） | [`integrations/downstream/feishu-lark.md`](integrations/downstream/feishu-lark.md) | [`integrations/topology-and-mapping.md`](integrations/topology-and-mapping.md) |
| `src/octop_gateway/channels/dingtalk.py` / `wecom.py` / `slack.py` / `whatsapp.py` / `discord.py` / `mqtt.py` | `Downstream Wrapper`（各平台） | [`integrations/index.md`](integrations/index.md) → 对应 `downstream/*.md` | [`contracts/error-codes.md`](contracts/error-codes.md) |
| `src/octop_gateway/channels/qq/` / `telegram/` / `weixin/` / `yuanbao/` / `xiaoyi/` | `Downstream Wrapper`（子包平台） | [`integrations/index.md`](integrations/index.md) → 对应 `downstream/*.md` | [`architecture/channel-adapters.md`](architecture/channel-adapters.md) |
| `src/octop_gateway/channels/feishu_dedup.py` | `SQLite 去重` | [`architecture/media-and-transport.md`](architecture/media-and-transport.md) | [`contracts/configuration.md`](contracts/configuration.md) |
| `src/octop_gateway/__init__.py` | `Public SDK`（49 个导出） | [`architecture/sdk-and-examples.md`](architecture/sdk-and-examples.md) | [`operations/pitfalls-and-adr.md`](operations/pitfalls-and-adr.md) |
| `examples/` / `docs/` / `assets/` | `Examples & Assets` | [`architecture/sdk-and-examples.md`](architecture/sdk-and-examples.md) | [`operations/boundary.md`](operations/boundary.md) |
| `tests/` | `Test Suite` | [`operations/dev-and-test.md`](operations/dev-and-test.md) | [`contracts/configuration.md`](contracts/configuration.md) |
| `pyproject.toml` / `Makefile` / `.github/workflows/` / `AGENTS.md` / `README.md` | `Build & Rules` | [`operations/dev-and-test.md`](operations/dev-and-test.md) | [`operations/deployment-and-runtime.md`](operations/deployment-and-runtime.md) |
| `.wally/config.json` / `.wally/profiles/` | `SOP Config`（外部权威） | [`devops/env.md`](devops/env.md) | [`operations/boundary.md`](operations/boundary.md) |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型（Archetype） | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `core-engine` | `Core Engine` | `src/octop_gateway/channel.py` | `BaseChannel.handle_inbound`（`src/octop_gateway/channel.py:843-862`） | `ChannelManager._worker_loop` | 群策略、媒体、约束 | [`architecture/core-engine.md`](architecture/core-engine.md) |
| `manager-workers` | `Async Worker` | `src/octop_gateway/manager.py` | `_worker_loop`（`src/octop_gateway/manager.py:772-833`） | SDK 回调 `enqueue` | `BaseChannel.handle_inbound` | [`architecture/manager-workers.md`](architecture/manager-workers.md) |
| `channel-adapters` | `API Service`（协议接入） | `src/octop_gateway/channels/` | `_CHANNEL_MAP`（`src/octop_gateway/channels/__init__.py:12-25`） | 外部 IM 平台 | 各平台 REST/WS | [`architecture/channel-adapters.md`](architecture/channel-adapters.md) |
| `media-and-transport` | `Data & Adapter` | `media.py` / `push_routing.py` / `constraints.py` | `MediaBackend`（`src/octop_gateway/media.py:19-47`） | 核心引擎与适配器 | 磁盘 / 外部 | [`architecture/media-and-transport.md`](architecture/media-and-transport.md) |
| `group-policy` | `Domain Policy` | `src/octop_gateway/group_context.py` | `prepare`（`src/octop_gateway/group_context.py:308-359`） | `_prepare_inbound` / `_worker_loop` | `InboundMessage.group_context` | [`business/wf-group-admission.md`](business/wf-group-admission.md) |
| `sdk-and-examples` | `UI & CLI`（公共导出面） | `src/octop_gateway/__init__.py` / `examples/` | `__all__`（`src/octop_gateway/__init__.py:48-96`） | 宿主应用 | 库公共 API | [`architecture/sdk-and-examples.md`](architecture/sdk-and-examples.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [入向接口参考](contracts/api-reference.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **12 篇下游字典契约**：[飞书](integrations/downstream/feishu-lark.md) · [企微](integrations/downstream/wecom.md) · [钉钉](integrations/downstream/dingtalk.md) · [QQ](integrations/downstream/qq-bot.md) · [微信 iLink](integrations/downstream/weixin-ilink.md) · [Telegram](integrations/downstream/telegram-bot-api.md) · [Slack](integrations/downstream/slack.md) · [WhatsApp](integrations/downstream/whatsapp.md) · [元宝](integrations/downstream/yuanbao.md) · [Discord](integrations/downstream/discord.md) · [MQTT](integrations/downstream/mqtt.md) · [小艺](integrations/downstream/xiaoyi.md)
- **业务与数据**：[业务流程总表](business/index.md) · [入站处理 WF-01](business/wf-inbound-processing.md) · [群准入 WF-02](business/wf-group-admission.md) · [主动推送 WF-03](business/wf-proactive-push.md) · [领域模型总览](business/domain-models/index.md) · [消息模型](business/domain-models/message-models.md) · [群策略模型](business/domain-models/group-policy.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

---

## 5. 外部引用页（SOP 专用 · 仅链接不改写）

依 `.wally/profiles/project.md` 的「Technical Docs」清单，以下 7 篇由 `wally-init` 维护，属外部权威页；本知识库不复制正文、不强加生成页 YAML 头、不计入 `pageOrder`/`pageCount`（排除理由：与 SOP 共用 `.wally/docs/`，自动改写会导致两套技能漂移）：

| 外部页 | 用途 |
|---|---|
| [`apis/index.md`](apis/index.md) / [`apis/_template.md`](apis/_template.md) | SOP API 索引与契约模板 |
| [`sqls/README.md`](sqls/README.md) | SOP 数据库与 SQL 规范 |
| [`unittest/unittest.md`](unittest/unittest.md) | SOP 单元测试规范 |
| [`integration_test/integration_test.md`](integration_test/integration_test.md) | SOP 集成测试规范 |
| [`devops/env.md`](devops/env.md) / [`devops/test-env-deploy.md`](devops/test-env-deploy.md) | SOP 环境与测试环境部署/回滚 |

全量页面清单与 `pageOrder` 1:1 对齐见 [`.wiki-meta.json`](.wiki-meta.json)，验收门禁结论见其 `verification` 段。
