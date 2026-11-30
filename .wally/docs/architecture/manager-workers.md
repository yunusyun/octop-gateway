---
kind: component
scope: manager-workers
status: draft
origin: generated
source_paths: [src/octop_gateway/manager.py, src/octop_gateway/channel.py, docs/inbound-admission.md]
symbols: [ChannelManager, InboundDispatch, _worker_loop, _admit, _session_lock, _drain_same_session, enqueue, _put_to_queue, _run_interrupt, push_text, push_content, run_in_session]
upstream: [architecture/index.md, architecture/core-engine.md]
downstream: [business/wf-inbound-processing.md, operations/runbook-and-observability.md]
---

# 异步调度组件：ChannelManager 队列、会话锁与 Worker 池

`ChannelManager`（`src/octop_gateway/manager.py:77`）承载全仓调度：每通道一条 `asyncio.Queue`、默认 4 个 worker、按会话键加 `asyncio.Lock` 防同会话交错，并在批处理前提供准入钩子与 `/stop` 前置中断通道。这是仓库内唯一的异步任务编排点；业务准入语义见 [`business/wf-group-admission.md`](../business/wf-group-admission.md)，队列诊断信号见 [`operations/runbook-and-observability.md`](../operations/runbook-and-observability.md)。

## 1. 后台任务类型全集（Job Registry）

| 任务标识（Kind） | 触发源 | 间隔 / 超时阈值（配置键） | 执行主函数（`路径:行号`） | 最终状态/产物落点 |
|---|---|---|---|---|
| `gateway-worker-<channel_id>-<i>` | `ChannelManager.start()` 按 `workers_per_channel` 派生 | `queue.get()` 带 `timeout=1.0` 轮询 | `_worker_loop`（`src/octop_gateway/manager.py:772-833`） | 逐条调用 `channel.handle_inbound(merged)`，异常仅记日志 |
| `gateway-interrupt-<channel_id>` | `_put_to_queue` 命中 `interrupt_message_predicate` | 立即，无锁 | `_run_interrupt`（`src/octop_gateway/manager.py:324-337`） | 紧急控制消息（如 `/stop`）绕过会话锁直接 `handle_inbound` |
| `run_in_session` 宿主定时任务 | 宿主显式调用 | 由宿主 `operation` 决定 | `run_in_session`（`src/octop_gateway/manager.py:367-385`） | 与入站共享同一 `_session_lock`，防定时任务与上行交错 |
| 主动推送 | `push_text` / `push_content` / `push_to_all` | 同步等待 | `src/octop_gateway/manager.py:343-365`、`:897-911` | 经 `channel.push_*` 走限流槽与 `resolve_push_subject` |

## 2. 执行流与并发控制调用树

```text
ChannelManager.start()  src/octop_gateway/manager.py:157-210
  ├─ [1. backend] 未注入则 FileSystemMediaBackend("/")（src/octop_gateway/manager.py:168-169）
  ├─ [2. propagate] 逐通道 set_media_backend + _apply_constraints（:171-177）
  ├─ [3. queues] 每通道 asyncio.Queue(maxsize=queue_maxsize=1000)，绑定 enqueue 回调（:179-186）
  ├─ [4. adapters] 逐通道 await channel.start()，单通道失败仅记录不阻断（:188-195）
  └─ [5. workers] 每通道 workers_per_channel=4 个 _worker_loop 任务（:197-204）

_worker_loop(channel_id)  src/octop_gateway/manager.py:772-833
  ├─ payload = await wait_for(queue.get(), timeout=1.0)（:782）
  ├─ receipt_token = _inbound_receipt.set(InboundReceipt())（:788）
  ├─ message = payload if InboundMessage else channel.parse_inbound(payload)（:791）
  ├─ [guard] group_context_manager.accepts(message) 否 -> continue（:792-793）
  ├─ [guard] await _admit(...) 为 True（宿主认领）-> continue（:795-796）
  ├─ [batch] 非控制消息且 should_batch_inbound -> _drain_same_session 追加同会话项（:800-804）
  ├─ merged = channel.merge_inbound(batch) if len>1（:807）
  ├─ [pre-lock] _on_pre_lock(channel_id, merged) 宿主可在锁前发 /stop（:811-816）
  ├─ [lock] async with _session_lock(channel_id, session_key)（:822）
  │    └─ await channel.handle_inbound(merged)（:825）
  └─ [finally] _inbound_receipt.reset(receipt_token)（:833）

enqueue(channel_id, payload)  src/octop_gateway/manager.py:275-295（线程安全）
  └─ [if loop.is_running()] loop.call_soon_threadsafe(_put_to_queue, ...)（:289）
       └─ _put_to_queue：命中 interrupt 谓词则 create_task(_run_interrupt) 并 return（:309-316）
```

## 3. 会话锁、准入与状态机契约

`_session_lock`（`src/octop_gateway/manager.py:835-838`）返回共享 `asyncio.Lock`；键由 `channel_id` + `session_key` 组成，注释明确原生 ID 只在单个注册通道内唯一，必须加通道前缀防止跨账号/跨平台碰撞（`src/octop_gateway/manager.py:818-821`）。锁在 `stop()` 时随 `_session_locks.clear()` 释放（`:241-242`），内存态任务重启即清空，无磁盘持久化恢复。

`_admit`（`src/octop_gateway/manager.py:737-770`）实现 `AdmissionHandler` 协议：无 handler 返回 `False` 保留原生路由；内部 `dispatch` 闭包在会话锁内二次校验 `self._channels.get(channel_id) is channel` 与 `self._running`（`:745-750`），拒绝已移除/已替换通道与已停止 manager。handler 返回非 `bool` 抛 `TypeError`（`:754-755`）；handler 异常时普通群消息 fail-closed（认领并丢弃），但原生命令、私聊与提及保留路由（`:756-764`）。认领成功后调用 `channel.on_inbound_claimed(message)`（`:765-769`）。回执与过滤回调语义见 `docs/inbound-admission.md:28-48`。

```mermaid
stateDiagram-v2
    [*] --> queued : enqueue 投递
    queued --> admitted : _admit 认领
    queued --> batched : 同会话合并
    admitted --> dropped : 宿主接管且不 dispatch
    batched --> locked : 取得会话锁
    locked --> processing : handle_inbound
    processing --> replied : _finalize_inbound 成功
    processing --> failed : 处理器异常或 ERROR 事件
    replied --> [*]
    failed --> [*]
```

| 状态存储与轮询机制 | 代码实现细节 | 源码锚点（`路径:行号`） |
|---|---|---|
| 通道与队列注册表 | `_channels`、`_queues`、`_workers`、`_interrupt_tasks`、`_session_locks` 全为内存字典/集合 | `src/octop_gateway/manager.py:113-137` |
| 入站回执 ContextVar | `_inbound_receipt` 在 worker 入口 set、`finally` reset，嵌套 dispatch 各自独立 | `src/octop_gateway/manager.py:788`、`:833`，`src/octop_gateway/channel.py:82-88` |
| 重启影响边界 | `stop()` 取消 worker、中断任务并清空队列/锁；无任务恢复与补偿重放 | `src/octop_gateway/manager.py:212-243` |
| 队列满时的降级 | `queue.put_nowait` 抛 `QueueFull` 记 error 并丢弃该 payload | `src/octop_gateway/manager.py:320-322`、`:293-295` |

## 4. 上下游调用关系

- **上游调用方**：宿主构造 `ChannelManager(processor=...)` 后调 `start()`，`add_*_channel`（`src/octop_gateway/manager.py:913-1151`）注入适配器；各适配器 SDK 回调线程通过 `set_enqueue_callback` 绑定的 `enqueue` 投递（`src/octop_gateway/channel.py:1362-1370`）。
- **下游被调模块**：`BaseChannel.handle_inbound` 共享模板见 [`architecture/core-engine.md`](core-engine.md)；群策略 `GroupContextManager.accepts/prepare` 见 [`business/wf-group-admission.md`](../business/wf-group-admission.md)；主动推送元数据剥离见 [`architecture/media-and-transport.md`](media-and-transport.md)。
- **便捷构造**：`_config_class_for`（`src/octop_gateway/manager.py:47-74`）按通道类解析 Config，`_instantiate_channel`/`_build_config`（`:550-600`）支持 dict/对象两种配置，`probe_channel`（`:602-657`）在注册前验证凭据连通性，`_register_channel`（`:659-707`）生成 `uuid4().hex` 通道 ID。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改 `workers_per_channel` / `queue_maxsize`**：核对 `ChannelManager.__init__`（`src/octop_gateway/manager.py:100-137`）默认值与 `start()` 队列创建（`:182`），评估会话锁竞争与内存占用，回归 `tests/test_manager.py`。
- **改批处理/合并规则**：同步 `get_debounce_key`、`should_batch_inbound`、`merge_inbound`（`src/octop_gateway/channel.py:1327-1360`）与 `_drain_same_session`（`src/octop_gateway/manager.py:840-884`），并注意 `utils.merge_messages` 对 `allowed_tools` 取交集（`src/octop_gateway/utils.py:103-124`），防止合并放大权限。
- **新增/修改准入钩子**：改 `set_inbound_handler`（`src/octop_gateway/manager.py:143-151`）与 `_admit`（`:737-770`）→ 核对 `BaseChannel._set_inbound_admission_enabled`（`src/octop_gateway/channel.py:373-378`）→ 更新 `docs/inbound-admission.md` 与 `tests/test_manager.py`。
- **改 `stop()` 停机序列**：注意 `asyncio.gather(..., return_exceptions=True)`（`:223`、`:229`）与逐通道 `stop()` 的 best-effort 隔离（`:232-239`），避免遗留守护线程。
- **必跑回归**：`pytest tests/test_manager.py tests/test_channel.py tests/test_channel_config.py tests/test_channel_registration.py`。

调度拓扑图与跨线程桥接见 [`overview/callchain-panorama.md`](../overview/callchain-panorama.md)，接口签名全表见 [`contracts/api/manager-api.md`](../contracts/api/manager-api.md)。
