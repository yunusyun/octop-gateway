---
kind: downstream-contract
scope: yuanbao-connmsg
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/yuanbao/protocol.py, src/octop_gateway/channels/yuanbao/channel.py, src/octop_gateway/channels/yuanbao/constants.py]
symbols: [encode_request, encode_push_ack, decode_conn_msg, encode_auth_bind_payload, encode_text_body, build_image_msg_body, build_file_msg_body, encode_c2c_message_payload, encode_group_message_payload, YuanbaoChannel]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：元宝 ConnMsg / TIM 二进制协议

`YuanbaoChannel`（`src/octop_gateway/channels/yuanbao/channel.py:61`）经 WebSocket 收发二进制 ConnMsg 帧；`yuanbao/protocol.py` 是本仓唯一的自研协议编码层，用 protobuf 风格 `_field`/`_varint` 手工拼字节，同时以 Python dict 描述 TIM 消息体元素。本页展开 ConnMsg 头字段、鉴权载荷、TIM 消息体字典与 C2C/群消息字段号；公共底座见 [`../index.md`](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_gateway/channels/yuanbao/protocol.py` + `channel.py` | 业务参数字典组装与返回解包层 |
| 底层传输 | `websockets` + 自研 `_encode_conn_msg`（`WT_VARINT`/`WT_LEN` 字段编码） | `src/octop_gateway/channels/yuanbao/protocol.py:114-143`、`:394-...` |
| 默认端点 | `DEFAULT_WS_URL` / `DEFAULT_API_DOMAIN` 常量 | `src/octop_gateway/channels/yuanbao/constants.py:8-61` 导入清单 |
| 鉴权载荷 | `AuthBindReq`：`ybBot` + `auth_info(bot_id/source/token)` + `device_info` + 可选 `route_env` | `src/octop_gateway/channels/yuanbao/protocol.py:146-181` |
| 公共请求信封 | ConnMsg 二进制帧，解码后为 `{"head": {...}, "data": ...}` | `:137-143`、`:425-428` |
| 下游成功判定 | `decode_status_response` 返回 `(code, message)`，`code == RET_SUCCESS`（0）为成功 | `:184-189` |
| 心跳 | `CMD_SEND_GROUP_HEARTBEAT` / `CMD_SEND_PRIVATE_HEARTBEAT`，`HEARTBEAT_RUNNING`/`HEARTBEAT_FINISH` | `constants.py` 导入清单、`src/octop_gateway/channels/yuanbao/protocol.py:315` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `encode_request` / `encode_push_ack` | `YuanbaoChannel` WS 发送循环 | [`business/wf-inbound-processing.md`](../../business/wf-inbound-processing.md) | `src/octop_gateway/channels/yuanbao/protocol.py:114-134` |
| `encode_c2c_message_payload` / `encode_group_message_payload` | `_send_text` / `_send_content` / `_send_media` | 出站消息 | `src/octop_gateway/channels/yuanbao/channel.py:149-166` |
| `decode_conn_msg` / `decode_status_response` | WS 收帧解析 | 入站与响应 | `src/octop_gateway/channels/yuanbao/protocol.py:137-143`、`:184-189` |
| `build_image_msg_body` / `build_file_msg_body` | 媒体上传后构造 TIM 元素 | 富媒体出站 | `src/octop_gateway/channels/yuanbao/protocol.py:196-247` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / 帧类型 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `encode_request(cmd, module, msg_id, seq_no, payload=b"")` | `CMD_TYPE_REQUEST` | 写 | 不重试 | `src/octop_gateway/channels/yuanbao/protocol.py:114-123` |
| 2 | `encode_push_ack(head, seq_no)` | `CMD_TYPE_PUSH_ACK` | 写 | 不重试 | `:126-134` |
| 3 | `decode_conn_msg(frame) -> dict` | 任意 ConnMsg | 读 | 无 | `:137-143` |
| 4 | `encode_auth_bind_payload(...)` | `CMD_AUTH_BIND` | 写 | 不重试 | `:146-181` |
| 5 | `decode_status_response(payload) -> (int, str)` | 状态响应 | 读 | 无 | `:184-189` |
| 6 | `encode_text_body(text)` / `build_image_msg_body(...)` / `build_file_msg_body(...)` | TIM 消息体元素 | 写 | 无 | `:192-247` |
| 7 | `encode_c2c_message_payload(...)` | `CMD_SEND_C2C_MESSAGE` | 写 | 不重试 | `:250-278` |
| 8 | `encode_group_message_payload(...)` | `CMD_SEND_GROUP_MESSAGE` | 写 | 不重试 | `:281-312` |
| 9 | `encode_private_heartbeat_payload(...)` | 私聊心跳 | 写 | 周期 | `:315` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 ConnMsg 头字段（`src/octop_gateway/channels/yuanbao/protocol.py:425-428`、`:114-134`）

#### A. 发往下游的组装字段表（Outbound Payload）

| 下游字段路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `cmd_type` | `int` | 必填 | `CMD_TYPE_REQUEST` / `CMD_TYPE_PUSH_ACK` / `CMD_TYPE_RESPONSE` | 常量 | `:117`、`:129` |
| `cmd` | `str` | 必填 | — | 入参 `cmd`；push_ack 取 `head.get("cmd")` | `:118`、`:130` |
| `seq_no` | `int` | 必填 | — | 入参 | `:119`、`:131` |
| `msg_id` | `str` | 必填 | — | 入参；push_ack 取 `head.get("msg_id")` | `:120`、`:132` |
| `module` | `str` | 必填 | `MODULE_BIZ` / `MODULE_CONN_ACCESS` | 入参；push_ack 取 `head.get("module")` | `:121`、`:133` |
| `payload` | `bytes` | 可选 | `b""` | 业务载荷 | `:122` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `head` / `data` | `dict` | `decode_conn_msg` 返回 `{"head": head, "data": data}` | `:137-143` |
| `code` / `message` | `int`/`str` | `decode_status_response`：空 payload 返回 `(RET_SUCCESS, "")`，否则 `_get_varint(fields, 1)` 与 `_get_string(fields, 2)` | `:184-189` |

### 4.2 `encode_auth_bind_payload`（`:146-181`）

| 下游字段路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| field 1 | `str` | 必填 | `"ybBot"` 固定值 | 常量 | `:175` |
| `auth_info.bot_id` / `source` / `token`（field 1/2/3） | `str` | 必填 | — | 入参，各用 `_string` + `_field(WT_LEN)` | `:160-162`、`:176` |
| `device_info.app_version`（field 1） | `str` | 有值才写 | `"1.0.0"` | 入参 `app_version` | `:165-166` |
| `device_info.operation_system`（field 2） | `str` | 有值才写 | `"linux"` | `app_operation_system or operation_system` | `:159`、`:167-168` |
| `device_info.instance_id`（field 10） | `str` | 有值才写 | `str(HERMES_INSTANCE_ID)` | 入参 | `:156`、`:169-170` |
| `device_info.bot_version`（field 24） | `str` | 有值才写 | `"1.0.0"` | 入参 | `:171-172` |
| `route_env`（field 5） | `str` | 非空才写 | — | 入参 | `:179-180` |

### 4.3 TIM 消息体元素字典（`:192-247`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `msg_type` | `int` | 必填 | `MSG_TYPE_TEXT`/`MSG_TYPE_IMAGE`/`MSG_TYPE_FILE` 常量 | `:193`、`:211`、`:239` |
| `msg_content.text` | `str` | 文本元素 | `encode_text_body` 入参 | `:193` |
| `msg_content.uuid` | `str` | 图片/文件 | `uuid or filename or "image"`（图片）/ `uuid or filename`（文件） | `:207`、`:241` |
| `msg_content.image_format` | `int` | 图片 | `_MIME_TO_IMAGE_FORMAT.get(mime_type.lower(), 255)`，无 mime 时 `255` | `:208`、`:214` |
| `msg_content.image_info_array[0]` | `dict` | 图片 | `type=1`、`size`/`width`/`height`/`url` 入参 | `:215-223` |
| `msg_content.file_name` / `file_size` / `url` | `str`/`int`/`str` | 文件 | 入参 | `:242-244` |

### 4.4 `encode_c2c_message_payload` / `encode_group_message_payload`（`:250-312`）

| 方法 | 字段号（protobuf wire） | 对应字典/参数键 | 必填条件 | 值来源 |
|---|---|---|---|---|
| C2C | 1 | `msg_id` | 非空才写 | 入参 |
| C2C | 2 | `to_account` | 必填 | `_string(to_account)` |
| C2C | 3 | `from_account` | 非空才写 | 入参 |
| C2C | 4 | `msg_random` | 非 0 才写 | `_varint(msg_random)` |
| C2C | 5 | `msg_body[]` | 逐元素 | `_message(_encode_msg_body_element(element))` |
| C2C | 6/7/8 | `group_code` / `msg_seq` / `trace_id` | 非空/非 None 才写 | 入参 |
| Group | 1/2/3 | `msg_id` / `group_code` / `from_account` | 2 必填 | 入参 |
| Group | 4/5 | `to_account` / `random` | 非空才写 | 入参 |
| Group | 6 | `msg_body[]` | 逐元素 | 同 C2C |
| Group | 7/8/9 | `ref_msg_id` / `msg_seq` / `trace_id` | 非空/非 None 才写 | 入参 |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `decode_status_response` 空 payload | 无显式状态 | 返回 `(RET_SUCCESS, "")` 视为成功 | `:186-187` |
| `TOKEN_EXPIRED_CODES` 命中 | token 过期 | 由 `YuanbaoChannel` 触发重新鉴权（常量在 `constants.py`） | `constants.py` 导入清单 |
| `RET_ALREADY_AUTH` | 已鉴权 | 常量登记于 `constants.py`，视为可继续状态 | `constants.py` 导入清单 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改字段号**：`_field(N, WT_LEN/WT_VARINT, ...)` 的字段号是远端硬约定（`:160-181`、`:262-311`、`:394-...`），改动必须与元宝服务端协议同步，否则整个 WS 会话解析错位；`_encode_msg_body_element`（`:339-353`）按 `msg_type` 选子字段集。
- **新增 TIM 元素类型**：同步 `src/octop_gateway/channels/yuanbao/protocol.py:339-353` 的 `_encode_msg_body_element` 分支、`constants.py` 的 `MSG_TYPE_*` 常量与 `build_*_msg_body` 构造器，并回归 `tests/channels/test_yuanbao.py`。
- **改鉴权载荷**：`encode_auth_bind_payload`（`:146-181`）的 `device_info` 字段号跳号（1/2/10/24）属远端约定，不可连续化；一次性密钥与 token 由 `config.py` 的 `_YuanbaoToken` 管理。
- **改心跳常量**：`HEARTBEAT_RUNNING`/`HEARTBEAT_FINISH` 与 `CMD_SEND_*_HEARTBEAT` 在 `constants.py`，`encode_private_heartbeat_payload`（`:315`）依赖之。
- **必跑回归**：`pytest tests/channels/test_yuanbao.py` 与 `make typecheck`（`pyproject.toml:123-131` 对第三方 SDK 的 mypy override 不含元宝自研模块，类型错误会直接暴露）。

其余 11 个下游契约见 [`../index.md`](../index.md)，全仓配置键见 [`../../contracts/configuration.md`](../../contracts/configuration.md)。
