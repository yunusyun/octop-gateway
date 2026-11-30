---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [src/octop_gateway/manager.py, src/octop_gateway/channel.py, src/octop_gateway/group_context.py, src/octop_gateway/channels/mqtt.py, src/octop_gateway/push_routing.py]
symbols: [enqueue, _put_to_queue, _run_interrupt, _worker_loop, handle_inbound, _prepare_inbound, _process_inbound, _deliver_event, resolve_push_subject, load_media_bytes]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

提炼贯穿全仓的 3 条主干执行链路：`CC-01` 同步入站请求链、`CC-02` 主动推送链、`CC-03` 中断控制链，以符号级条件调用树与跨线程/队列/SDK 桥接表供 Agent 追踪执行流。业务规则精度见 [`../business/wf-inbound-processing.md`](../business/wf-inbound-processing.md)，字段映射见 [`../integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号（`路径:行号`） | 终点落点（存储 / 下游 / 产物） | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 平台原生入站 → 统一回复 | 异步队列 + 会话锁 | `ChannelManager.enqueue`（`src/octop_gateway/manager.py:275-295`） | 平台 `_send_*` 出向字典 / 媒体文件 / `InboundReceipt` | [`../business/wf-inbound-processing.md`](../business/wf-inbound-processing.md) |
| `CC-02` | 定时/管理主动推送 | 宿主直接调用 | `ChannelManager.push_text`（`src/octop_gateway/manager.py:343-353`） | 平台 `_send_*`（经 `strip_ephemeral_push_meta` 清洗） | [`../business/wf-proactive-push.md`](../business/wf-proactive-push.md) |
| `CC-03` | 紧急控制消息（`/stop` 等） | 绕过会话锁 | `_put_to_queue` 命中 `interrupt_message_predicate`（`src/octop_gateway/manager.py:309-316`） | `_run_interrupt → handle_inbound`（`:324-337`） | [`../architecture/manager-workers.md`](../architecture/manager-workers.md) |
| `CC-04` | 媒体字节装载 | 三源优先级 | `BaseChannel.load_media_bytes`（`src/octop_gateway/channel.py:607-669`） | `MediaBackend.read` / `fetch_remote_media` / base64 解码 | [`../architecture/media-and-transport.md`](../architecture/media-and-transport.md) |

---

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Traces）

### `CC-01`：平台原生入站 → 统一回复

```text
平台 SDK 回调线程 -> manager.enqueue(channel_id, native)  src/octop_gateway/manager.py:275-295
  ├─ [bridge: loop.is_running()] call_soon_threadsafe(_put_to_queue, ...)  :289
  └─ [else 同线程] queue.put_nowait(payload)  :293
       └─ _put_to_queue  src/octop_gateway/manager.py:297-322
            ├─ [if interrupt_message_predicate] create_task(_run_interrupt) -> return  :309-316
            └─ [else] queue.put_nowait(queued_payload)  :320
                 └─ _worker_loop  src/octop_gateway/manager.py:772-833
                      ├─ [guard] group_context_manager.accepts(message) 否 -> continue  :792-793
                      ├─ [guard] await _admit(...) True -> continue  :795-796
                      ├─ [batch] _drain_same_session + merge_inbound  :800-807
                      ├─ [pre-lock] _on_pre_lock(channel_id, merged)  :811-816
                      └─ [lock] _session_lock -> channel.handle_inbound(merged)  :822-825
                           └─ handle_inbound  src/octop_gateway/channel.py:843-862
                                ├─ [transform] _prepare_inbound  :898-941
                                │    ├─ parse_inbound(raw) -> InboundMessage
                                │    ├─ _preprocess_inbound(msg) 平台富化  :907
                                │    ├─ [guard] group_context.accepts -> None  :908-909
                                │    ├─ _track_subject(msg) 更新 _known_subjects  :919
                                │    ├─ [if media_backend and should_persist_media] _persist_media  :923-924
                                │    ├─ group_context.prepare(msg) -> GroupContext  :926-929
                                │    └─ [guard] _accept_filtered_inbound -> None  :930-931
                                ├─ [engine] _process_inbound  :948-1091
                                │    ├─ [if reply_timeout>0] ReplyTimeoutGuard.start  :978-982
                                │    ├─ [if typing_keepalive_interval>0] TypingKeepalive.start  :985-990
                                │    ├─ async for event in _processor(msg)  :995-996
                                │    │    ├─ DELTA/THINKING_DELTA -> buffer
                                │    │    ├─ FLUSH/COMPLETED -> 冲刷缓冲
                                │    │    ├─ MESSAGE -> _deliver_event  :1040-1056
                                │    │    └─ ERROR -> 投递错误 + break  :1057-1062
                                │    └─ [except] 统一错误文案  :1066-1082
                                ├─ [tail] _finish_outbound_text_filter -> reply_text  :857-861
                                └─ [finally] _finalize_inbound：成功才 mark_replied  :862、:943-946
                                     └─ _deliver_event -> _rate_limited_send -> reply_text -> 平台 _send_text  :1236-1287、:1158-1169
```

### `CC-02`：主动推送

```text
宿主 cron / admin -> manager.push_text(channel_id, subject, text)  src/octop_gateway/manager.py:343-353
  ├─ [guard: 通道不存在] raise ValueError("Channel not found: ...")  :350-352
  └─ channel.push_text(subject, text)  src/octop_gateway/channel.py:526-534
       ├─ [1] _acquire_rate_slot()  :532
       ├─ [2] resolve_push_subject(subject)  :533、:483-502
       │    ├─ meta = dict(subject.metadata)
       │    ├─ [if known := _known_subjects.get(id)] meta = {**meta, **known.metadata}  :490-492
       │    ├─ _enrich_push_metadata(subject, meta)  平台 alias_subject_fields  :493
       │    ├─ strip_ephemeral_push_meta(meta)  :494、src/octop_gateway/push_routing.py:50-54
       │    └─ return ChannelSubject(subject_id, chat_type, metadata, ...)  :496-502
       └─ [3] _send_text(resolved, text) -> 平台原生字典  :534
```

### `CC-03`：中断控制消息

```text
_put_to_queue  src/octop_gateway/manager.py:297-322
  ├─ [guard] group_context_manager.accepts(message) 否 -> return  :307-308
  ├─ [if interrupt_message_predicate(message)]  :309
  │    └─ create_task(_run_interrupt(channel_id, channel, message))  :310-315
  │         └─ await channel.handle_inbound(message)  :332
  └─ [else] queue.put_nowait(message)  :320
```

---

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表（Static-Jump Bridges）

静态搜索在线程投递、队列、SDK 回调与动态分发处会断链；下表显式连接投递点与消费入口：

| 投递方符号（`路径:行号`） | 桥接机制（Thread / Queue / Subprocess / 动态路由表） | 实际接收执行入口（`路径:行号`） | 载荷结构 |
|---|---|---|---|
| `ChannelManager.enqueue`（`src/octop_gateway/manager.py:275-295`） | `loop.call_soon_threadsafe`（跨线程重入事件循环） | `_put_to_queue`（`:297-322`） | `payload: Any`（原生 dict 或 `InboundMessage`） |
| `_put_to_queue`（`:320`） | `asyncio.Queue(maxsize=1000)` | `_worker_loop`（`:772-833`）的 `queue.get()` | `InboundMessage` / 原生 payload |
| `BaseChannel.set_enqueue_callback`（`src/octop_gateway/channel.py:1362-1370`） | 回调绑定（各适配器 SDK 线程调用 `self.enqueue`） | `ChannelManager.enqueue`（`src/octop_gateway/manager.py:275`） | 平台原生事件 dict |
| MQTT 网络线程回调（`src/octop_gateway/channels/mqtt.py:225-232`） | `loop.call_soon_threadsafe(self.enqueue, native)` 或直调 | `_worker_loop`（`src/octop_gateway/manager.py:772`） | `native` dict（`client_id`/`text`/`topic`/`raw_payload`，`src/octop_gateway/channels/mqtt.py:259-286`） |
| 飞书 lark-oapi WS 线程（`src/octop_gateway/channels/feishu.py:202-213`） | SDK 回调 → `enqueue` | `_worker_loop`（`src/octop_gateway/manager.py:772`） | 事件 dict → `parse_inbound`（`src/octop_gateway/channels/feishu.py:1108`） |
| 企微 `ws_client.on("message", ...)`（`src/octop_gateway/channels/wecom.py:153`） | SDK 回调 → `enqueue` | `_worker_loop` | frame dict → `parse_inbound`（`:641`） |
| `_put_to_queue` 中断分支（`src/octop_gateway/manager.py:309-316`） | `asyncio.create_task`（新任务，绕过会话锁） | `_run_interrupt`（`:324-337`） | `InboundMessage` |
| `_CHANNEL_MAP` → `_load_channel`（`src/octop_gateway/channels/__init__.py:68-75`） | `importlib.import_module` 动态字符串导入 | 各平台 `Channel` 类 | kind 字符串 → 模块路径 / 类名 |
| `_config_class_for` / `_build_config`（`src/octop_gateway/manager.py:47-74`、`:589-600`） | 运行期类型解析 + `from_dict` | 各平台 `*Config` dataclass | dict 或 Config 对象 |
| `GroupContextConfig.resolve`（`src/octop_gateway/group_context.py:162-183`） | `"*"` 通配 + `conversation_id` 精确覆盖叠加 | `GroupContextPolicy` | `groups` dict 覆盖项 |
| `MessageProcessor`（`src/octop_gateway/channel.py:65-66`、`src/octop_gateway/manager.py:118`） | `AsyncIterator[MessageEvent]` 异步生成器 | `_process_inbound` 的 `async for`（`:996`） | `MessageEvent` 流 |

**子进程边界**：[仓库内未找到字面实现] —— 本仓不拉起 `subprocess`/外部 CLI，也无跨仓 RPC 桥接；所有跨进程通信均通过外部 IM 平台 SDK/REST 完成，见 [`../operations/boundary.md`](../operations/boundary.md)。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 改线程重入：`src/octop_gateway/manager.py:286-295` 与 `src/octop_gateway/channels/mqtt.py:225-232` 的 `call_soon_threadsafe` 是 SDK 回调线程唯一合法入队路径，删除会跨线程操作 `asyncio.Queue`。
- 改队列与会话锁：`_put_to_queue`（`:297-322`）、`_worker_loop`（`:772-833`）、`_session_lock`（`:835-838`）三处联动，并回归 `tests/test_manager.py`。
- 改动态注册：`channels/__init__.py:68-75` 的两张映射表与 parity 测试同步，见 [`../architecture/module-dep-matrix.md`](../architecture/module-dep-matrix.md)。
- 改推送链：`resolve_push_subject`（`src/octop_gateway/channel.py:483-502`）与 `src/octop_gateway/push_routing.py:8-54` 的 `EPHEMERAL_PUSH_META` / `strip_ephemeral_push_meta` 联动，见 [`../business/wf-proactive-push.md`](../business/wf-proactive-push.md)。
- 必跑：`pytest tests/test_manager.py tests/test_channel.py tests/channels/test_mqtt.py tests/test_push_routing.py`。

分层拓扑见 [`system-architecture.md`](system-architecture.md)，业务域全景见 [`business-architecture.md`](business-architecture.md)。
