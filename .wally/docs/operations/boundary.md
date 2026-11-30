---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/__init__.py, src/octop_gateway/manager.py, src/octop_gateway/channel.py, README.md, .wally/profiles/project.md]
symbols: [_LazyBuiltinDict, _config_class_for, register_channel_kind, ChannelConfig.from_dict, __all__]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: []
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

界定本套 `.wally/docs/` 已核验的源码快照边界、仓库外不可见的黑盒服务、静态分析局限与生成物可信度等级，防止 Agent 脑补仓外实现或把弱命中当字面证据。生成物一律 `status: draft`，除 `origin: human`/`status: verified` 的人工页外均需按 `path:line` 回读源码核验。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`chore/wally-init-20261129-c89957` @ `5f627f6ca3c686188ec6a720184a51a7e6a44d74`（短 `5f627f6`）；工作树干净（`git status --porcelain` 为空）。
- **生成模式与语言**：`FULL`（无有效 `.wiki-meta.json` 基线，全量生成）· `TARGET_LANG = zh-CN`（继承用户提问语言）。
- **已完整扫描并建档的源码目录**：`src/octop_gateway/`（9 个顶层模块）、`src/octop_gateway/channels/`（注册中心 + 12 个平台适配包 `qq/`、`telegram/`、`weixin/`、`xiaoyi/`、`yuanbao/`）、`tests/`（42 个测试文件）、`examples/`（含 `advanced/`、`backends/`）、`docs/`、`assets/`、根级构建与文档文件（`pyproject.toml`、`Makefile`、`AGENTS.md`、`README.md`、`README_CN.md`、`CHANGELOG.md`、`CONTRIBUTING.md`、`SECURITY.md`、`LICENSE`、`.env.example`、`.gitignore`、`.pre-commit-config.yaml`、`mise.toml`、`uv.lock`）与 `.github/workflows/`。未映射源码目录为 `0`（对账见 [`../architecture/index.md`](../architecture/index.md) §3）。
- **生成物可信度声明**：本套 codewiki 管理页均为 `status: draft`、`origin: generated`；`source_paths` 与正文 `path:line` 均来自当前工作树的字面读取（`git ls-files` 核对），Agent 改动核心逻辑前必须回读源码复核字面实现。
- **人工页保护**：本次扫描未发现任何 `origin: human` 或 `status: verified` 页面；2 个 `wally-init` 薄占位页（`overview/system-architecture.md`、`integrations/index.md`）为 `status: draft`/`origin: generated` 且自述可被增量覆盖，已按正文页补全，不计入保护跳过。
- **外部权威页（SOP 专用，仅链接不改写）**：依 `.wally/profiles/project.md` 的「Technical Docs」清单，`apis/index.md`、`apis/_template.md`、`sqls/README.md`、`unittest/unittest.md`、`integration_test/integration_test.md`、`devops/env.md`、`devops/test-env-deploy.md` 属外部引用页，由 `wally-init` 维护；本知识库在 [`../INDEX.md`](../INDEX.md) 链接它们，不复制正文、不强加生成页 YAML 头，也不计入 `pageOrder`/`pageCount`（排除理由：与 SOP 共用目录，改写会导致两套技能漂移）。

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes）

以下目标仅在本仓存在出向调用封装或 SDK 依赖，其**服务端内部实现不在本仓库内**；出向请求/返回字典契约按本仓代码记录于 [`../integrations/downstream/`](../integrations/index.md)，但远端内部逻辑、真实线上限流配额与外部环境配置值严禁猜测：

| 外部黑盒目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| 飞书 / Lark OpenAPI | `src/octop_gateway/channels/feishu.py:906-1038` | 请求字典键、token 刷新、媒体上传、返回 `code` 解包 | 服务端限流、事件投递语义、线上 `domain` 配置值 |
| 钉钉 Stream + Robot OpenAPI | `src/octop_gateway/channels/dingtalk.py:373-589` | webhook/OpenAPI 字典、`downloadCode` 解析 | Stream 服务端重装行为、线上 robotCode |
| 企业微信 AIBot SDK | `src/octop_gateway/channels/wecom.py:174-289` | `reply_stream`/`response_url`/`send_message` 三级字典 | SDK 内部异常层级（注释 `:199-200` 明确不暴露稳定层级） |
| QQ Bot OpenAPI / q.qq.com | `src/octop_gateway/channels/qq/channel.py:1541-1646`、`qq/login_qr.py:76-171` | 4 种端点、Markdown 拒绝码、QR 绑定 AES-GCM 解密 | 服务端限流、绑定任务状态机、真实凭据 |
| 微信 iLink Bot API | `src/octop_gateway/channels/weixin/api.py:95-230` | 5 个端点请求/返回字典、`WeixinAPIError` | 长轮询服务端实现、`errcode=-14` 内部成因 |
| Telegram Bot API | `src/octop_gateway/channels/telegram/channel.py:557-742`、`src/octop_gateway/channels/telegram/delivery.py:87-127` | SDK 方法参数、429 重试、富表端点 | Bot API 限流配额、`sendRichMessage` 服务端支持范围 |
| Slack Web API | `src/octop_gateway/channels/slack.py:1203-1339` | `chat.postMessage`、files v2 三步 | `ok`/`error` 全量枚举、Socket Mode 服务端 |
| WhatsApp Cloud / WAHA / Evolution | `src/octop_gateway/channels/whatsapp.py:1627-1710` | 三模式请求字典、会话创建 | Bridge 服务端实现、QR 会话生命周期 |
| 元宝 ConnMsg / COS | `src/octop_gateway/channels/yuanbao/protocol.py:114-312` | 二进制字段号、TIM 元素字典、鉴权载荷 | 远端 protobuf schema、COS 凭据下发逻辑 |
| 小艺 / 华为 OpenClaw | `src/octop_gateway/channels/xiaoyi/channel.py:575-714` | `agent_response` 帧与 JSON-RPC artifact | 远端 A2A 协议完整状态机 |
| Discord Gateway | `src/octop_gateway/channels/discord.py:340-380` | `target.send` 参数 | discord.py 内部 HTTP 字段、Gateway 事件集 |
| MQTT Broker | `src/octop_gateway/channels/mqtt.py:235-286` | `publish(topic, text, qos)` 载荷 | Broker PUBACK / 持久化策略 |
| `octop-harness` / LLM 提供方 | `examples/backends/octop_harness.py:129-164`、`README.md:344-352` | 示例后端把 `HarnessAgent` 适配为 `MessageProcessor` | 运行时内部实现、`allowed_tools` 回合级限制（示例未透传，见 [`pitfalls-and-adr.md`](pitfalls-and-adr.md) §3） |
| `octop-memory` / `octop-browser` / `Octop` | `README.md:344-352` | 仅作为关联项目列出 | 本仓不含其源码，不构成 `repo_deps` 边 |

## 3. 动态分发与运行期注入边界

| 动态机制位置（`路径:行号`） | 机制说明 | Agent 注意事项 |
|---|---|---|
| `src/octop_gateway/channels/__init__.py:68-75` | `_load_channel` 用 `importlib.import_module(_CHANNEL_MAP[kind])` 动态装载适配器类 | 静态 `grep` 看不到 `BUILTIN_CHANNELS[kind]` 的类定义，需按 `_CHANNEL_MAP`/`_CLASS_NAMES` 两张表反查；`contextlib.suppress(Exception)`（`:92`）会静默吞掉单个 SDK 缺失 |
| `src/octop_gateway/channels/__init__.py:143-164` | `register_channel_kind` 运行时注入宿主自定义 kind | `registered_channel_kinds()`（`:138-140`）的返回结果依赖运行期注册，静态快照 `SUPPORTED_CHANNEL_KINDS`（`:50`）只含内置 |
| `src/octop_gateway/manager.py:47-74`、`:589-600` | `_config_class_for` / `_build_config` 按通道类解析 Config，支持 dict 与对象两种配置 | `TYPE_CHECKING` 导入块（`:15-27`）无运行期导入边，Config 字段以各平台 `*Config` dataclass 为准 |
| `src/octop_gateway/channel.py:132-180` | `ChannelConfig.from_dict` 用 `field_aliases`（`:199`）动态映射旧键、未知键静默忽略 | 拼错字段不会报错而是回退默认值，配置生效性必须靠显式断言验证 |
| `src/octop_gateway/manager.py:275-295` | `enqueue` 用 `loop.call_soon_threadsafe` 把 SDK 回调线程载荷注入事件循环 | 静态调用链在线程边界断链，见 [`../overview/callchain-panorama.md`](../overview/callchain-panorama.md) 桥接表 |
| `src/octop_gateway/channels/feishu_dedup.py:28-35` | 去重 SQLite 路径由 `OCTOP_FEISHU_DEDUP_DB` 环境变量或显式配置在运行期解析 | 宿主环境文件不在 Git 仓内，测试时用临时路径模拟 |
| `.env.example:1-55` | 平台凭据由宿主经环境变量注入示例 Config | 库源码不读这些变量；真实 `.env` 被 `.gitignore` 忽略，内容不在仓内 |

## 4. 静态分析局限与诚实规则

- **零幻觉**：找不到字面实现处已明确写 `[仓库内未找到字面实现]` 或 `[外部黑盒：本仓未包含服务端实现]`（如 `examples/backends/octop_harness.py` 的 `allowed_tools` 透传、`MQTT publish` 的返回解包），不拼接猜测。
- **弱命中纪律**：向量/语义近邻只作线索；本套文档的字典键、错误码、字段号均经 `Read` 源码核验原词字面出现，行号取自当前工作树。
- **无仓内数值基准**：`CHANGELOG.md`、`README.md` 的业务叙述仅作背景，字段与阈值一律以 `src/` 代码为准。
- **生成物非核验结论**：除人工精修页外均为 `status: draft`；改动核心逻辑前按页内 `path:line` 回读，不可用本知识库替代源码复核。

总路由见 [`../INDEX.md`](../INDEX.md)，验收门禁结论见 `.wiki-meta.json` 的 `verification` 段。
