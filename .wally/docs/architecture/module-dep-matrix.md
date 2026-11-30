---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [src/octop_gateway/manager.py, src/octop_gateway/channel.py, src/octop_gateway/channels/__init__.py, AGENTS.md]
symbols: [ChannelManager, BaseChannel, _load_channel, registered_channel_kinds]
upstream: [architecture/index.md, overview/system-architecture.md]
downstream: [operations/pitfalls-and-adr.md, integrations/index.md]
---

# 仓内模块依赖矩阵与影响面图谱

刻画 `src/octop_gateway/` 各模块之间的真实 import 调用边、高扇入底座枢纽与分层红线，供 Agent 评估重构波及范围。分层约束的权威表述在 `AGENTS.md:131-138`：「Core 层平台无关，禁止 import 任何 `channels/*`；Channel adapters 可自由 import 核心层，但适配器之间永不互相 import」。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    Init["公共导出 __init__.py"]
    Mgr["调度 manager.py"]
    Core["引擎 channel.py"]
    Mod["模型 models.py"]
    Grp["群策略 group_context.py"]
    Con["约束 constraints.py"]
    Med["媒体 media.py"]
    Uti["工具 utils.py / format_tables.py"]
    Push["推送 push_routing.py"]
    Reg["注册中心 channels/__init__.py"]
    Ada["12 平台适配器 channels/*"]
    Ext["外部 IM 平台 SDK / REST / WS"]

    Init --> Mgr
    Init --> Core
    Init --> Mod
    Init --> Con
    Init --> Grp
    Init --> Med
    Init --> Uti
    Mgr --> Core
    Mgr --> Med
    Core --> Mod
    Core --> Grp
    Core --> Con
    Core --> Med
    Core --> Uti
    Core --> Push
    Grp --> Mod
    Ada --> Core
    Ada --> Mod
    Ada --> Uti
    Ada --> Push
    Ada --> Med
    Reg --> Ada
    Ada --> Ext
```

## 2. 模块×模块真实调用边明细

| 调用方模块（Caller） | 被调方模块（Callee） | 耦合介质（Import 调用 / 线程队列 / 子进程 / 共享表） | 契约符号 | 证据锚点（`路径:行号`） |
|---|---|---|---|---|
| `manager.py` | `channel.py` | 同步 import 与 `TYPE_CHECKING` 类型导入 | `BaseChannel`、`InboundReceipt`、`_inbound_receipt` | `src/octop_gateway/manager.py:11-13` |
| `manager.py` | `media.py` | 同步 import，默认后端注入 | `FileSystemMediaBackend`、`MediaBackend` | `src/octop_gateway/manager.py:12`、`:168-173` |
| `manager.py` | `channels/*` | **仅 `TYPE_CHECKING` 延迟导入**各 Config 类型，运行期由 `_config_class_for` 解析 | `FeishuConfig` 等 12 个 Config | `src/octop_gateway/manager.py:15-27`、`:47-74` |
| `channel.py` | `constraints.py` | 同步 import | `ChannelConstraints`、`RateLimiter`、`ReplyTimeoutGuard`、`TypingKeepalive`、`tool_hint_message` | `src/octop_gateway/channel.py:27-33` |
| `channel.py` | `group_context.py` | 同步 import，持有单例 | `GroupContextConfig`、`GroupContextManager` | `src/octop_gateway/channel.py:34`、`:363-366` |
| `channel.py` | `media.py` | 同步 import，`set_media_backend` 注入 | `MediaBackend` | `src/octop_gateway/channel.py:35`、`:391-399` |
| `channel.py` | `models.py` | 同步 import | `InboundMessage`、`MessageEvent`、`ContentPart`、`TextContent` | `src/octop_gateway/channel.py:36-47` |
| `channel.py` | `push_routing.py` | 同步 import | `strip_ephemeral_push_meta` | `src/octop_gateway/channel.py:48` |
| `channel.py` | `utils.py` | 同步 import | `Debouncer`、`close_event_stream`、`extract_media`、`merge_messages` | `src/octop_gateway/channel.py:49` |
| `group_context.py` | `models.py` | 同步 import | `GroupContext`、`GroupContextMessage`、`TextContent` | `src/octop_gateway/group_context.py:20` |
| `channels/__init__.py` | `channel.py` | **函数体内延迟 import**，规避注册中心与引擎的循环引用 | `BaseChannel`（`register_channel_kind` 内） | `src/octop_gateway/channels/__init__.py:149` |
| `channels/__init__.py` | 12 平台模块 | `importlib.import_module` 动态字符串导入 | `_load_channel` | `src/octop_gateway/channels/__init__.py:68-75` |
| 各适配器 `channels/*` | `channel.py` / `models.py` / `utils.py` / `push_routing.py` | 同步 import 核心层 | `BaseChannel`、`ChannelConfig`、`TextContent`、`alias_subject_fields` | `src/octop_gateway/channels/feishu.py:16-49`、`src/octop_gateway/channels/slack.py:232` |
| `__init__.py` | 8 个核心模块 + 3 个平台模块 | 顶层再导出 | `__all__` | `src/octop_gateway/__init__.py:16-46` |

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

- **高扇入核心底座（High Fan-In — 改签名必须全仓搜索调用点并跑全量单测）**：
  1. `models.py`（被 `channel.py`、`manager.py`、`group_context.py`、`utils.py`、`__init__.py` 及全部 12 个适配器依赖）：`ContentPart` 判别联合（`src/octop_gateway/models.py:116-119`）与 `MessageEventType`（`:127-139`）是全局契约，新增枚举值需联动事件分派与全部 `_send_*`。
  2. `channel.py`（被 `manager.py`、全部适配器、`__init__.py` 依赖）：`BaseChannel.handle_inbound`（`src/octop_gateway/channel.py:843-862`）与 `_send_*` 抽象签名（`:538-567`）是模板红线，改签名会同时打断 12 个子类与 7 个 `_process_inbound` 覆写。
  3. `utils.py` 的 `extract_text`/`extract_media`（`src/octop_gateway/utils.py:63-74`）：被所有 `_send_content` 复用，改拆分语义会影响每个平台的富文本投递。
- **循环依赖与函数内延迟导入（Lazy Import）记录**：
  - `src/octop_gateway/channels/__init__.py:149` 在 `register_channel_kind` 函数体内 `from octop_gateway.channel import BaseChannel`，原因是注册中心被 `__init__.py` 顶层导入，而引擎又 import 注册中心符号，函数内导入可打破环。
  - `src/octop_gateway/channels/__init__.py:70` 的 `import importlib` 与 `:89` 的 `import contextlib` 同样写在函数体内，服务于按需加载。
  - `src/octop_gateway/manager.py:15-27` 把 12 个 Config 放入 `if TYPE_CHECKING`，运行期不产生真实导入边，避免拖入平台 SDK。
  - 除上述位置外，未发现为规避循环引用而在函数体内 import 核心模块的情况。
- **内嵌子仓 / 跨进程边界约定**：本仓无 `vendor/` 内嵌引擎，也无同进程内嵌子仓；平台 SDK 均为 `pyproject.toml:26-42` 声明的第三方依赖，其回调线程经 `loop.call_soon_threadsafe` 重入事件循环（`src/octop_gateway/manager.py:275-295`），见 [`overview/callchain-panorama.md`](../overview/callchain-panorama.md)。`SUPPORTED_CHANNEL_KINDS` 与 `ChannelKind` 由 parity 测试守护一致性（`src/octop_gateway/channels/__init__.py:28-50`）。

## 4. 跨仓依赖矩阵（`repo_deps` · 多仓工作区适用）

单仓工作区，无仓到仓依赖边；外部下游平台依赖以「本仓适配器 → 平台 SDK/REST」形式登记，见 [`integrations/index.md`](../integrations/index.md) 的下游总表与 `integrations/downstream/<target>.md` 逐篇字典契约。相关开源协作仓（octop-harness / octop-memory / octop-browser / Octop）只在 `README.md:344-352` 作为关联项目列出，本仓不含其源码，不构成 `repo_deps` 边。

- **跨仓环检测结论**：单仓模式，未发现跨仓循环依赖；仓内模块拓扑为单向分层（Core 不反向依赖 adapters），无循环边。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `models.py` 判别联合 → 全仓搜索 `ContentPart`/`MessageEventType` → 更新 `src/octop_gateway/channel.py:996-1065` 事件分派 → 更新 12 个 `_send_content` → 跑 `pytest tests/`。
- 修改 `BaseChannel` 抽象方法 → 检查 `tests/test_manager.py:19-60` 的 `MockChannel` 与 `tests/test_channel_registration.py:14-27` 的 `_StubChannel` 是否需补实现。
- 新增平台模块 → 按 [`channel-adapters.md`](channel-adapters.md) §5 的五步清单同步 `_CHANNEL_MAP`/`_CLASS_NAMES`/`ChannelKind`/`add_*_channel`/parity 测试。
- 修改分层红线（让 Core import `channels/*`）→ 会破坏 `channels/__init__.py:68-75` 懒加载前提并可能形成环，必须先评估 `AGENTS.md:131-138` 约束。
- 必跑：`make lint typecheck` 与 `pytest tests/test_channel_registration.py tests/test_channel.py tests/test_manager.py`。

隐式耦合雷区与存量死代码见 [`operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md)，全量接口清单见 [`contracts/api-reference.md`](../contracts/api-reference.md)。
