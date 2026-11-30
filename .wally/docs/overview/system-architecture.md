---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [src/octop_gateway/__init__.py, src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/channels/__init__.py, src/octop_gateway/media.py, pyproject.toml, AGENTS.md]
symbols: [ChannelManager, BaseChannel, MessageProcessor, InboundMessage, MessageEvent, _CHANNEL_MAP, MediaBackend, ChannelConstraints]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md]
---

# 系统技术架构

`octop-gateway` 是纯 `asyncio` 的 Python 3.12+ 库（PyPI wheel），运行形态为「宿主进程内嵌库」：宿主写一个 `MessageProcessor` 异步生成器，`ChannelManager` 用队列与 worker 编排 12 个平台 `BaseChannel` 适配器，把各平台原生事件统一成 `InboundMessage` / `MessageEvent` 流。核心技术栈为 Pydantic v2 模型、`aiohttp`/平台 SDK、hatchling 构建（`pyproject.toml:1-42`）；**无 HTTP 服务、无 Dockerfile、无常驻端口**。分层红线：核心层平台无关、禁止 import `channels/*`（`AGENTS.md:131-138`）。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["接入与触发层"]
        SDK["平台 SDK / Webhook / 长轮询线程"]
        Host["宿主应用 / 定时任务 / 管理入口"]
    end
    subgraph app ["业务编排与转换层"]
        Mgr["ChannelManager 队列与会话锁"]
        Core["BaseChannel 共享入站模板"]
        Grp["GroupContextManager 群策略"]
    end
    subgraph core ["核心引擎层"]
        Mod["models 统一消息模型"]
        Proc["MessageProcessor 事件流"]
    end
    subgraph infra ["存储与外部下游层"]
        Med["MediaBackend 文件存储 / 去重 SQLite"]
        Wrap["12 平台适配器 _send_*"]
        Ext["外部 IM 平台 REST / WS / MQTT"]
    end

    SDK --> Mgr
    Host --> Mgr
    Mgr --> Core
    Core --> Grp
    Core --> Mod
    Core --> Proc
    Proc --> Core
    Core --> Med
    Core --> Wrap
    Wrap --> Ext
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令（Agent 修改红线） |
|---|---|---|---|
| 接入与触发层 | 各 `channels/*` 的 `start()` 与 SDK 回调；`ChannelManager.enqueue`（`src/octop_gateway/manager.py:275-295`） | 协议解析、鉴权、把原生事件重入事件循环 | 禁止跨线程直接操作 `asyncio.Queue`；须 `call_soon_threadsafe` |
| 业务编排层 | `src/octop_gateway/manager.py`、`channel.py`、`group_context.py` | 用例编排、会话锁、准入、群策略、上下游参数转换 | 禁止核心层 import 任何 `channels/*`（`AGENTS.md:135`） |
| 核心引擎层 | `src/octop_gateway/models.py`、`utils.py`、`format_tables.py` | 判别联合模型、事件枚举、内容检查与合并、表格降级 | 禁止耦合平台 SDK 对象；`ContentPart` 判别器不可去除（`src/octop_gateway/models.py:116-119`） |
| 存储与适配层 | `src/octop_gateway/media.py`、`push_routing.py`、`constraints.py`、`channels/feishu_dedup.py`、12 个适配器 | 参数化 SQL / 媒体字节 / 缓存与限流 / 下游协议发送 | 外部地址与凭据一律走 Config 字段，禁止硬编码（`AGENTS.md:597-602`） |

## 2. 进程启动装配与停机序列（Bootstrap Call Tree）

```text
宿主 ChannelManager(processor=..., ...)  src/octop_gateway/manager.py:100-137
  └─ await manager.start()  src/octop_gateway/manager.py:157-210
       ├─ [1. backend] 未注入则 FileSystemMediaBackend("/")（:168-169）
       ├─ [2. propagate] set_media_backend + _apply_constraints（:171-177）
       ├─ [3. queues] 每通道 asyncio.Queue(maxsize=1000) + enqueue 回调（:179-186）
       ├─ [4. adapters] 逐通道 await channel.start()，单通道失败仅记日志（:188-195）
       │    ├─ 飞书：_refresh_token -> _start_ws_client -> watchdog（src/octop_gateway/channels/feishu.py:202-213）
       │    ├─ 企微：ws_client.on("message", ...)（src/octop_gateway/channels/wecom.py:153）
       │    ├─ MQTT：paho 订阅 + 网络线程回调（src/octop_gateway/channels/mqtt.py:102-161、:225-232）
       │    └─ iLink：长轮询 get_updates（weixin/api.py:140-153）
       └─ [5. workers] 每通道 workers_per_channel=4 个 _worker_loop（:197-204）

await manager.stop()  src/octop_gateway/manager.py:212-243
  ├─ [1] _running=False
  ├─ [2] cancel workers + interrupt_tasks，gather(return_exceptions=True)
  ├─ [3] 逐通道 best-effort await channel.stop()（_close_http）
  └─ [4] _queues.clear() / _session_locks.clear()（内存态不恢复）
```

注意：本仓无 `subprocess`/外部 CLI 拉起，也无「启动期建表」之外的数据库迁移；`feishu_seen` 表由 `FeishuDedupStore._connect`（`src/octop_gateway/channels/feishu_dedup.py:93-104`）在首次连接时 `CREATE TABLE IF NOT EXISTS` 惰性创建。

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 认证鉴权与租户隔离 | `ChannelConfig.missing_credentials`（`src/octop_gateway/channel.py:182-193`）、各 `_get_auth_headers()` | 凭据由宿主经 Config 传入，库源码不读平台环境变量；`tenant_id` 隔离多租户（`src/octop_gateway/models.py:179`） |
| 并发、锁与线程卸载 | `_session_lock`（`src/octop_gateway/manager.py:835-838`）、`call_soon_threadsafe`（`:289`）、`_worker_loop`（`:772-833`） | 同会话串行；SDK 回调线程重入事件循环；每通道默认 4 worker |
| 缓存与指纹失效 | `_known_subjects`（`src/octop_gateway/channel.py:804-841`）、`GroupContextManager._buffers`（`src/octop_gateway/group_context.py:229`） | 均为进程内内存态，重启即清空；`mark_replied`（`:391-398`）与 `clear`（`:400-405`）显式淘汰 |
| 异常到协议状态映射 | `_process_inbound` 的 `except`（`src/octop_gateway/channel.py:1066-1082`）、`utils.close_event_stream`（`:25-42`） | 处理器异常降级为统一错误文案；`ERROR` 终止并 5 秒超时内 `aclose()`；全表见 [`../contracts/error-codes.md`](../contracts/error-codes.md) |
| 外部边界与默认降级 | `resolve_push_subject`（`src/octop_gateway/channel.py:483-502`）、`strip_ephemeral_push_meta`（`src/octop_gateway/push_routing.py:50-54`） | 主动推送剥离 17 个一次性上行键；媒体源不可用时降级为文本标记，见 [`../integrations/index.md`](../integrations/index.md) |
| 限流、超时与打字保活 | `RateLimiter`/`ReplyTimeoutGuard`/`TypingKeepalive`（`src/octop_gateway/constraints.py:128-282`） | 滑动窗口限流、`timeout*0.8` 占位符、周期打字；仅公共 `reply_*`/`push_*` 各取一次令牌 |
| 动态注册 | `_LazyBuiltinDict`（`src/octop_gateway/channels/__init__.py:78-132`）、`register_channel_kind`（`:143-164`） | 导入时不加载 SDK；宿主可在运行期注册自定义 kind，内置 kind 不可覆盖 |
| 公共导出面 | `src/octop_gateway/__init__.py:16-46`（再导出 import 块）、`:48-96`（`__all__` 共 49 个名字） | 宿主 `from octop_gateway import ...` 的唯一入口；悬空导出见 [`../operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md) §3 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 改分层红线（让 Core import `channels/*`）：会破坏 `channels/__init__.py:68-75` 的懒加载前提并形成环，须先评估 `AGENTS.md:131-138`。
- 改启动序列：`ChannelManager.start()`（`src/octop_gateway/manager.py:157-210`）与 `stop()`（`:212-243`）成对修改，并核对 12 个适配器 `start`/`stop`。
- 改运行形态（引入常驻服务/前端构建）：违背 `ADR-01`/`ADR-10`（见 [`../operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md)），需同步 `pyproject.toml` 与 `README.md:203-218`。
- 必跑：`make all` 与 `pytest tests/test_manager.py tests/test_channel.py`。

组件矩阵见 [`../architecture/index.md`](../architecture/index.md)，主干链路见 [`callchain-panorama.md`](callchain-panorama.md)，业务域全景见 [`business-architecture.md`](business-architecture.md)。
