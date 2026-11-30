---
kind: component
scope: sdk-and-examples
status: draft
origin: generated
source_paths: [src/octop_gateway/__init__.py, examples/all_channels.py, examples/backends/octop_harness.py, README.md]
symbols: [__all__, ChannelManager, BaseChannel, AgentBackend, create_processor]
upstream: [architecture/index.md, overview/glossary.md]
downstream: [contracts/api-reference.md, operations/dev-and-test.md]
---

# 公共 SDK 导出面与示例程序（UI/CLI 层替代形态）

本仓是 Python 库而非 Web 服务，没有 HTTP 路由、SPA 视图或 CLI 命令树；对外交互面是 `src/octop_gateway/__init__.py` 的 `__all__` 公共导出，以及 `examples/` 下可直接运行的示例 bot（宿主 CLI/集成样板）。本页归档这两类入口，确保顶层 `examples/`、`docs/`、`assets/` 目录 100% 纳入路由索引；接口签名全表见 [`contracts/api-reference.md`](../contracts/api-reference.md)。

## 1. 公共导出面与示例程序分发表

| 入口类别 | 挂载位置 / 文件 | 源码锚点（`路径:行号`） | 核心交互闭环 | 备注 |
|---|---|---|---|---|
| 顶层公共导出 | `octop_gateway.__all__` | `src/octop_gateway/__init__.py:48-96` | 宿主 `from octop_gateway import ChannelManager, InboundMessage, MessageEvent` 即可写处理器 | 49 个导出名；其中 `DASHBOARD_CHANNEL_ID`（`:49`）与 `DashboardChannel`（`:62`）未在本文件 import，见 [`operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md) |
| 顶层再导出 | `__init__.py` import 块 | `src/octop_gateway/__init__.py:16-46` | 从 `channel`/`channels`/`constraints`/`group_context`/`manager`/`media`/`models`/`utils` 汇总 | 仅 `DiscordConfig`/`SlackConfig`/`WhatsAppConfig` 与其 Channel 类被顶层直接导入（`:18-20`），其余平台 Config 需从子模块导入 |
| 最小 echo bot | `examples/telegram_bot.py` | `README.md:127-150` | `ChannelManager(processor=echo)` → `start()` → `add_telegram_channel` → `asyncio.Event().wait()` | README 内嵌可运行片段 |
| 多平台 bot | `examples/all_channels.py` | `README.md:164-186`、`examples/all_channels.py:38-72` | 同一 `unified_bot` 处理器挂 Feishu/QQ/DingTalk 等多通道 | 演示 `workers_per_channel=4` |
| 每平台样板 | `examples/<kind>_bot.py` | `examples/discord_bot.py:20-25`、`examples/mqtt_bot.py:61-70`、`examples/xiaoyi_bot.py:30-34` | 读环境变量构造 Config 并启动单通道 | 共 12 个平台样板 + `advanced/` 3 个进阶样板 |
| Agent 运行时后端 | `examples/backends/octop_harness.py` | `examples/backends/octop_harness.py:105`（`AgentBackend`）、`:174`（`processor`）、`:606`（`create_processor`） | 把 `octop-harness` 的 `HarnessAgent` 输出适配为 `AsyncIterator[MessageEvent]`；`_build_request` 构造 `messages`/`thread_id`/`user`/`source`（`:539-544`） | 依赖 `pyproject.toml:44-51` 的 `examples` 可选依赖 |
| 文档资产 | `docs/inbound-admission.md`、`assets/images/` | `docs/inbound-admission.md:1-64` | 准入钩子契约说明；`README.md:1-4` 引用 banner 图 | 非代码资产，见 [`operations/boundary.md`](../operations/boundary.md) |

## 2. 状态容器与动作委托机制

- **宿主侧状态**：`ChannelManager` 持有 `_channels`/`_queues`/`_workers`/`_session_locks`（`src/octop_gateway/manager.py:113-137`），`examples/` 不自建状态容器，仅通过 `ChannelManager` 公共方法交互。
- **动作委托**：无前端 `data-act` 分发表；宿主逻辑表现为 `MessageProcessor` 异步生成器，事件类型分派在 `BaseChannel._process_inbound`（`src/octop_gateway/channel.py:996-1065`）与 `_deliver_event`（`:1236-1287`），见 [`architecture/core-engine.md`](core-engine.md)。
- **跨模块通信协议**：`ContextVar` 承载 `InboundReceipt`（`src/octop_gateway/channel.py:82-88`），SDK 回调线程经 `loop.call_soon_threadsafe` 重入事件循环（`src/octop_gateway/manager.py:275-295`），见 [`overview/callchain-panorama.md`](../overview/callchain-panorama.md)。

## 3. 示例程序 → 后端 API 绑定矩阵

| 示例动作 | 处理函数（`路径:行号`） | 调用的库接口 | 异步反馈机制 |
|---|---|---|---|
| 启动管理器 | `examples/telegram_bot.py` 中 `main()`（`README.md:142-149`） | `ChannelManager(...)`、`await manager.start()` | 阻塞在 `asyncio.Event().wait()` |
| 注册通道 | `README.md:145`、`examples/all_channels.py:38-72` | `add_<kind>_channel(Config(...))` | 返回 `channel_id`，内部 `probe_channel` 校验凭据 |
| 产出回复 | `README.md:137-139` | `yield MessageEvent.text(...)`、`yield MessageEvent.completed()` | 事件流经 `handle_inbound` → `_deliver_event` → 平台 `_send_text` |
| 主动推送 | `examples/advanced/push_scheduler.py` | `manager.push_text(channel_id, subject, text)` | 经 `resolve_push_subject` 清洗元数据后发送，见 [`business/wf-proactive-push.md`](../business/wf-proactive-push.md) |
| 工具权限透传 | [仓库内未找到字面实现] | 库侧产出 `InboundMessage.allowed_tools`（`src/octop_gateway/models.py:184-185`），`README.md:376` 要求宿主透传给运行时；但 `examples/backends/octop_harness.py:539-544` 的 `_build_request` 只返回 `messages`/`thread_id`/`user`/`source` 四个键，未含 `allowed_tools` | 该示例不构成端到端权限限制的证据，见 [`operations/boundary.md`](../operations/boundary.md) 与 [`business/wf-group-admission.md`](../business/wf-group-admission.md) |

## 4. 运行环境与依赖边界

`pyproject.toml:44-51` 的 `examples` extras 提供 `openai`/`langchain-openai`/`langgraph`/`langchain-core`/`octop-harness`；`dev` extras（`:52-65`）额外含 `pytest`/`ruff`/`mypy`/`pre-commit` 并复用 examples 依赖。示例所需凭据由 `.env.example`（`README.md:188`）声明，`AGENTS.md:175-189` 列出按平台分组的环境变量；库源码自身只读取两个 `OCTOP_FEISHU_*` 环境变量（见 [`contracts/configuration.md`](../contracts/configuration.md)），其余环境变量仅被 `examples/` 消费。构建与运行命令见 [`operations/dev-and-test.md`](../operations/dev-and-test.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增公共符号：在 `src/octop_gateway/__init__.py:16-46` 补 import，并在 `:48-96` 的 `__all__` 登记；漏登记不会阻止显式导入，但会破坏 `from octop_gateway import *` 与文档一致性。
2. 新增平台通道：同步 `examples/<kind>_bot.py` 与 `examples/all_channels.py`，在 `.env.example` 补凭据模板，在 `README.md:70-80` 支持平台表补行。
3. 修改 `MessageProcessor` 契约：所有 `examples/*_bot.py` 处理器签名、[`business/wf-inbound-processing.md`](../business/wf-inbound-processing.md) 与 `tests/conftest.py:10-18` 的 `echo_processor`/`noop_processor` 必须同步。
4. 修改公共 Config 字段：`ChannelConfig.from_dict`（`src/octop_gateway/channel.py:132-180`）的 `field_aliases` 兼容旧键，新增字段需评估旧 JSON 配置回退。
5. 必跑：`pytest tests/test_models.py tests/test_octop_harness_backend.py` 与 `make lint typecheck`。

顶层源码目录零遗漏对账见 [`architecture/index.md`](index.md)，导出面的危险残留见 [`operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md)。
