---
kind: downstream-contract
scope: mqtt-broker
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/mqtt.py, src/octop_gateway/push_routing.py]
symbols: [MQTTChannel, MQTTConfig, _send_text, _send_content, _send_media, parse_inbound]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：MQTT Broker（paho-mqtt）

`MQTTChannel`（`src/octop_gateway/channels/mqtt.py:66`）经 `paho-mqtt` 订阅入站主题、向 `publish_topic` 发布出站文本，是全仓唯一**无结构化请求字典、无返回解包**的下游（MQTT publish 为 fire-and-forget）。本页如实记录主题模板、QoS 与载荷构造；公共底座见 [`../index.md`](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_gateway/channels/mqtt.py` | 主题与载荷组装层 |
| 底层传输 | `paho.mqtt.client`（`self._client`），回调在网络线程触发 | `src/octop_gateway/channels/mqtt.py:201-232` |
| 鉴权 | `MQTTConfig.username`/`password`、`tls_enabled`、`tls_ca_pem`/CA 文件 | `examples/mqtt_bot.py:43`、`:61-70` |
| 入站主题模板 | `subscribe_topic`（默认 `devices/+/in`） | `examples/mqtt_bot.py:65` |
| 出站主题模板 | `publish_topic.format(client_id=client_id)`（默认 `devices/{client_id}/out`） | `src/octop_gateway/channels/mqtt.py:237-238`、`examples/mqtt_bot.py:66` |
| 载荷 | 纯文本字符串，`qos=self._config.qos` | `src/octop_gateway/channels/mqtt.py:239` |
| 下游成功判定 | `publish()` 无返回码校验；`_connected` 为假或文本为空直接 return | `:236-240` |
| 线程重入 | 网络线程用 `loop.call_soon_threadsafe(self.enqueue, native)` 重入事件循环 | `:225-232` |
| 推送元数据清洗 | `EPHEMERAL_PUSH_META`（`src/octop_gateway/push_routing.py:8-28`）与 `alias_subject_fields`（`:31-41`）；MQTT 的 `client_id`/`topic` 属持久路由键，不在剥离集合 | `src/octop_gateway/push_routing.py:50-54` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `_send_text` | `BaseChannel.reply_text` / `push_text` | [`business/wf-inbound-processing.md`](../../business/wf-inbound-processing.md) | `src/octop_gateway/channel.py:447-457`、`:526-534` |
| `_send_content` | `reply_content` / `push_message` | 富媒体回复 | `src/octop_gateway/channel.py:461-469`、`:508-524` |
| `_send_media` | `_deliver_event` 的 `reply_media` | 媒体降级为文本标记 | `src/octop_gateway/channel.py:1286-1287` |
| `parse_inbound` | `ChannelManager._worker_loop` / `_prepare_inbound` | 入站解析 | `src/octop_gateway/manager.py:791`、`src/octop_gateway/channel.py:906` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / 方法 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `_send_text(subject, text)` | `self._client.publish(topic, text, qos=...)` | 写 | 不重试、无回执 | `src/octop_gateway/channels/mqtt.py:235-240` |
| 2 | `_send_content(subject, parts)` | 文本逐个 `_send_text` + 媒体逐个 `_send_media` | 写 | 媒体逐条 | `:243-248` |
| 3 | `_send_media(subject, media)` | 有 URL 发 `[label: url]` 文本，有内联数据发 `(local file, not deliverable on MQTT)` 标记 | 写 | 不上传二进制 | `:250-256` |
| 4 | `parse_inbound(raw_payload)` | 纯解析 | 读 | 无 | `:259-286` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `_send_text` → `publish`（`src/octop_gateway/channels/mqtt.py:235-240`）

#### A. 发往下游的组装参数表（Outbound Payload）

| 下游参数键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `topic` | `str` | 必填 | — | `self._config.publish_topic.format(client_id=client_id)`，`client_id = subject.metadata.get("client_id") or subject.subject_id` | `:236-238` |
| `payload` | `str` | 必填 | — | 原始文本（`text.strip()` 非空才发） | `:236`、`:239` |
| `qos` | `int` | 必填 | — | `self._config.qos` | `:239` |
| `_client` / `_connected` | 守卫 | 必填 | — | 任一为假/空直接 return | `:236` |

### 4.2 `parse_inbound` 入向字典（`:259-286`）

| 上游入向键路径 | 类型 | 转换逻辑 | 回填目标 | 组装行号 |
|---|---|---|---|---|
| `client_id` | `str` | `str(data.get("client_id") or "unknown-client")` | `ChannelSubject.subject_id`、`metadata.client_id` | `:261`、`:268` |
| `text` | `str` | `str(data.get("text") or "")` | `content=[TextContent(text=text)]`，空串也建空文本 | `:262`、`:283` |
| `topic` | `str` | `str(data.get("topic") or "")` | `metadata.topic` | `:263`、`:269` |
| `raw_payload` | `Any` | `data.get("raw_payload", "")` | `metadata.raw_payload` | `:270` |
| `chat_type` | `str` | 固定 `"direct"` | `ChannelSubject.chat_type` | `:275` |
| `channel_session_id` | `str` | `self._connection_session or f"{channel_id}-unconnected"` | `InboundMessage.channel_session_id` | `:279` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `publish()` 返回值 | `MQTTMessageInfo` | **本仓未消费**，不检查 `rc`、不等待 PUBACK | `:239` |
| Broker 响应 | — | [外部黑盒：本仓未包含服务端实现]，无返回字典可解包 | — |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `_connected == False` | 未连接 | `_send_text` 静默 return，不抛异常 | `:236` |
| `paho` 回调抛异常 | 消息处理失败 | 宽 `except Exception` 记 `logger.exception("MQTT message handler error")`，隔离网络线程 | `:230-232` |
| `_send_media` 内联数据 | MQTT 不可投递二进制 | 发送 `[label (local file, not deliverable on MQTT)]` 文本标记 | `:254-256` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改主题模板**：`publish_topic.format(client_id=...)`（`src/octop_gateway/channels/mqtt.py:237-238`）与 `subscribe_topic` 在 `examples/mqtt_bot.py:65-66` 成对配置；模板必须使用 `{client_id}` 占位符，否则 `format` 抛 `KeyError`。
- **改入向字典键**：`parse_inbound`（`:259-286`）的 `client_id`/`text`/`topic`/`raw_payload` 与 `_send_text` 读取的 `metadata["client_id"]` 必须一致；改名需同步 `tests/channels/test_mqtt.py`。
- **线程重入铁律**：paho 在网络线程回调，:225-232 必须保留 `loop.call_soon_threadsafe`（或 `enqueue` 直调），否则会跨线程操作 `asyncio.Queue` 破坏隔离，见 [`../../overview/callchain-panorama.md`](../../overview/callchain-panorama.md)。
- **改 TLS/凭据**：配置项在 `examples/mqtt_bot.py:43-70` 与 `.env.example` 的 `MQTT_*` 段，库源码不读这些环境变量，见 [`../../contracts/configuration.md`](../../contracts/configuration.md)。
- **必跑回归**：`pytest tests/channels/test_mqtt.py`。

其余 11 个下游契约见 [`../index.md`](../index.md)，运行期边界见 [`../../operations/deployment-and-runtime.md`](../../operations/deployment-and-runtime.md)。
