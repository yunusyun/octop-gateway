---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/models.py, src/octop_gateway/constraints.py, src/octop_gateway/group_context.py, src/octop_gateway/media.py, src/octop_gateway/push_routing.py, src/octop_gateway/utils.py, src/octop_gateway/format_tables.py, src/octop_gateway/channels/__init__.py, src/octop_gateway/__init__.py]
symbols: [BaseChannel, ChannelManager, InboundMessage, MessageEvent, GroupContextManager, MediaBackend, ChannelKind]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md, architecture/core-engine.md]
---

# 组件技术架构总表

按运行时框架模型（Archetype）汇总 `src/octop_gateway/` 全部 9 个核心模块、12 个平台适配子包与全部轻量辅助文件，确保仓库顶层与二级源码目录 100% 纳入路由索引。核心模型 `InboundMessage`/`MessageEvent`/`ContentPart` 定义于 `src/octop_gateway/models.py:116-201`，平台约束默认值 `ChannelConstraints` 定义于 `src/octop_gateway/constraints.py:28-95`。分层红线见 [`overview/system-architecture.md`](../overview/system-architecture.md)，模块间调用边见 [`architecture/module-dep-matrix.md`](module-dep-matrix.md)。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型（Archetype） | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `core-engine` | `Core Engine` | `src/octop_gateway/channel.py`、`models.py` | `BaseChannel.handle_inbound`（`src/octop_gateway/channel.py:843-862`） | 共享入站模板、事件流分派、判别联合模型、回执记账 | 平台适配器 `_process_inbound` | 媒体底座、群策略、约束 | [`core-engine.md`](core-engine.md) |
| `manager-workers` | `Async/Cron Worker` | `src/octop_gateway/manager.py` | `ChannelManager._worker_loop`（`src/octop_gateway/manager.py:772-833`） | 每通道队列 + 4 worker、会话锁、准入钩子、主动推送 | 宿主 `start()` / SDK 回调 `enqueue` | `BaseChannel.handle_inbound` | [`manager-workers.md`](manager-workers.md) |
| `channel-adapters` | `API Service`（协议接入层） | `src/octop_gateway/channels/` | `_CHANNEL_MAP`（`src/octop_gateway/channels/__init__.py:12-25`） | 12 平台原生事件解析、出向字典组装、懒加载注册 | 外部 IM 平台 SDK/webhook | 各平台 REST/WS 下游 | [`channel-adapters.md`](channel-adapters.md) |
| `media-and-transport` | `Data & Adapter` | `media.py`、`push_routing.py`、`constraints.py`、`feishu_dedup.py`、`format_tables.py` | `MediaBackend`（`src/octop_gateway/media.py:19-47`） | 二进制存储、推送元数据清洗、限流/超时/打字保活、SQLite 去重、表格降级 | 核心引擎与适配器 | 磁盘 / 外部 | [`media-and-transport.md`](media-and-transport.md) |
| `group-policy` | `Core Engine`（领域策略） | `src/octop_gateway/group_context.py` | `GroupContextManager.prepare`（`src/octop_gateway/group_context.py:308-359`） | 群激活、可见性降级、被动上下文缓冲、owner 命令/工具保护 | `_prepare_inbound` / `_worker_loop` | `InboundMessage.group_context` | [`../business/wf-group-admission.md`](../business/wf-group-admission.md) |
| `sdk-and-examples` | `UI & CLI`（公共导出面） | `src/octop_gateway/__init__.py`、`examples/`、`docs/` | `__all__`（`src/octop_gateway/__init__.py:48-96`） | 49 个公共导出、12 个示例 bot、Agent 运行时后端样板 | 宿主应用 | 库公共 API | [`sdk-and-examples.md`](sdk-and-examples.md) |

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

| 源码文件路径 | 核心导出函数 / 类 / 常量 | 调用方模块 | 具体职责说明 |
|---|---|---|---|
| `src/octop_gateway/utils.py` | `has_text`、`has_media`、`extract_text`、`extract_media`、`get_media_url`、`merge_messages`、`Debouncer`、`close_event_stream` | `channel.py`、全部适配器 `_send_content` | 内容检查与合并；`STREAM_CLOSE_TIMEOUT=5.0`（`src/octop_gateway/utils.py:22`） |
| `src/octop_gateway/format_tables.py` | `convert_markdown_tables`（`src/octop_gateway/format_tables.py:80-119`）、`convert_tables_to_plain`（`:122-124`）、`has_gfm_table`（`:127-129`） | QQ（出站表格转列表）、Telegram（原生富表判定） | `_FENCE`（`:10`）保护代码围栏内表格，不满足规则时原样返回 |
| `src/octop_gateway/push_routing.py` | `EPHEMERAL_PUSH_META`（`src/octop_gateway/push_routing.py:8-28`）、`strip_ephemeral_push_meta`（`:50-54`）、`alias_subject_fields`（`:31-41`）、`WEIXIN_CONTEXT_TOKEN_KEY`（`:46`） | `BaseChannel.resolve_push_subject`（`src/octop_gateway/channel.py:483-502`）、Weixin/Feishu/DingTalk 等 `_enrich_push_metadata` | 主动推送前剥离 17 个一次性上行键 |
| `src/octop_gateway/channels/feishu_dedup.py` | `resolve_dedup_db_path`、`max_message_age_seconds`、`message_create_time_seconds`、`FeishuDedupStore`、`open_dedup_store` | `FeishuChannel.__init__`（`src/octop_gateway/channels/feishu.py:169-170`） | 24 小时 SQLite 去重 + 180 秒陈旧事件门禁 |
| `src/octop_gateway/channels/telegram/delivery.py` | `RequestScheduler`、`sanitized_errors`、`request`、`formatting_error` | `TelegramChannel._request` | 30 req/s 全局 + 1 req/s 每会话调度；仅显式 429 重试最多 3 次 |
| `src/octop_gateway/channels/telegram/policy.py` | `parse_id_list`、`should_accept_message`、`strip_own_mention` | `TelegramChannel` 入站准入 | 纯函数 allowlist/激活判定，不触碰 I/O |
| `src/octop_gateway/channels/telegram/interaction.py` | `Callback`、`Interactions` | Telegram 选择按钮/Stop 控制 | 身份绑定、300 秒 TTL、`pending` 上限 1000 的一次性回调 |
| `src/octop_gateway/channels/telegram/format_html.py` | `_HTMLRuns` | Telegram HTML 格式化 | `HTMLParser` 子类，把 Markdown 转 Telegram HTML |
| `src/octop_gateway/channels/weixin/types.py` | `WeixinMessage`、`GetUpdatesResponse`、`SendMessageResponse`、`GetConfigResponse`、`WeixinAPIError` | `WeixinAPIClient` | 请求用 snake_case、响应 camelCase，Pydantic `populate_by_name=True` 双向解析 |
| `src/octop_gateway/channels/weixin/api.py` | `WeixinAPIClient` | `WeixinChannel` | iLink 5 个端点的瘦 HTTP 客户端，见 [`../integrations/downstream/weixin-ilink.md`](../integrations/downstream/weixin-ilink.md) |
| `src/octop_gateway/channels/qq/login_qr.py` | `QQBotQRLogin` | 宿主绑定流程（`README.md:220-240`） | 两阶段扫码绑定、AES-GCM 解密 AppSecret，见 [`../integrations/downstream/qq-bot.md`](../integrations/downstream/qq-bot.md) |
| `src/octop_gateway/channels/weixin/login_qr.py` | `WeixinQRLogin` | 宿主绑定流程 | iLink 扫码登录，结构对齐 QQ QR 流程 |
| `src/octop_gateway/channels/yuanbao/protocol.py` | `encode_request`、`encode_c2c_message_payload`、`encode_group_message_payload`、`decode_conn_msg` | `YuanbaoChannel` | 二进制 ConnMsg 编解码与 TIM 消息体构造，见 [`../integrations/downstream/yuanbao.md`](../integrations/downstream/yuanbao.md) |
| `src/octop_gateway/channels/qq/stream.py`、`stream_blocks.py` | `StreamFrame`、`StreamSession` | `QQChannel` 流式回复 | QQ 流式消息帧与分块组装 |
| `src/octop_gateway/channels/weixin/media.py`、`text.py`、`api.py` | iLink 媒体上传/文本构造/CDN 解密 | `WeixinChannel` | 平台私有媒体编解码 |
| `src/octop_gateway/channels/yuanbao/constants.py`、`config.py`、`utils.py` | 协议常量、token 槽位、签名工具 | `YuanbaoChannel` | 二进制协议常量与鉴权 |
| `src/octop_gateway/channels/xiaoyi/auth.py`、`constants.py` | 华为 OpenClaw 鉴权与常量 | `XiaoyiChannel` | WebSocket 握手鉴权 |
| `src/octop_gateway/channels/telegram/__init__.py`、`qq/__init__.py` 等子包初始化文件 | 再导出 Config/Channel | 宿主 import | 子包公共面，行数均 ≤ 26 |
| `src/octop_gateway/py.typed` | PEP 561 标记 | 类型检查器 | 声明包内嵌类型信息 |

## 3. 源码目录覆盖对账

| 仓库目录（相对仓库根） | 归档位置 | 状态 |
|---|---|---|
| `src/octop_gateway/`（9 个顶层模块） | 本页 §1 + §2 全部登记 | 已映射 |
| `src/octop_gateway/channels/`（注册中心 + 6 个单文件平台） | [`channel-adapters.md`](channel-adapters.md) §2 | 已映射 |
| `src/octop_gateway/channels/qq/`、`telegram/`、`weixin/`、`xiaoyi/`、`yuanbao/` | 本页 §2 + 各 [`../integrations/downstream/`](../integrations/index.md) 契约页 | 已映射 |
| `tests/`（42 个测试文件） | [`../operations/dev-and-test.md`](../operations/dev-and-test.md) §2 | 已映射 |
| `examples/`（含 `advanced/`、`backends/`） | [`sdk-and-examples.md`](sdk-and-examples.md) §1 | 已映射 |
| `docs/`、`assets/`、`README.md`、`AGENTS.md`、`pyproject.toml`、`Makefile`、`.github/workflows/` | [`../operations/boundary.md`](../operations/boundary.md)、[`../operations/dev-and-test.md`](../operations/dev-and-test.md) | 已映射（外部权威资产） |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增源码目录：必须在本页 §2（Tier 3 归档）或 §3（覆盖对账）登记，并在 [`module-dep-matrix.md`](module-dep-matrix.md) 补调用边；未映射目录必须为 `0`。
- 新增平台适配器：按 [`channel-adapters.md`](channel-adapters.md) §5 的五步清单同步注册中心、便捷方法、契约页与测试。
- 改核心模块分层：核对 `AGENTS.md:131-138` 的两层红线与 `tests/test_channel_registration.py` 的 parity 守护。
- 改公共导出面：`src/octop_gateway/__init__.py:16-46` 与 `:48-96` 成对修改，并核对悬空导出（见 [`../operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md) §3）。
- 必跑：`make all` 与 `pytest tests/test_models.py tests/test_manager.py tests/test_channel_registration.py`。

未映射源码目录为 `0`。运行期目录树契约见 [`../operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md)，组件多态分类规则见 [`../overview/system-architecture.md`](../overview/system-architecture.md)。
