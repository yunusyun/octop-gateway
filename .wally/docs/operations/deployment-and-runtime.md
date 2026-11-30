---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [pyproject.toml, Makefile, src/octop_gateway/media.py, src/octop_gateway/channels/feishu_dedup.py, src/octop_gateway/manager.py, .wally/config.json]
symbols: [FileSystemMediaBackend, FeishuDedupStore, ChannelManager, resolve_dedup_db_path]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md]
---

# 部署产物、进程拓扑与持久化目录契约

本仓是 **Python 库（PyPI wheel/sdist），不是常驻服务**：没有 Dockerfile、docker-compose、监听端口或 systemd 单元。运行期拓扑是「宿主进程内嵌库 + 平台 SDK 长连接 + 可选本地媒体/去重文件」。`wally-init` 的部署权威说明见 [`../devops/env.md`](../devops/env.md) 与 [`../devops/test-env-deploy.md`](../devops/test-env-deploy.md)（仅链接，不改写）。

## 1. 构建资产清单

| 构建文件（`路径`） | 构建产物 | 注入的关键目录与运行用户约束 |
|---|---|---|
| `pyproject.toml:1-3` | hatchling 构建的 wheel + sdist | `pyproject.toml:73-74` 指定 `packages = ["src/octop_gateway"]` |
| `Makefile:63-77` | `dist/` 下 wheel + sdist | `uv build --out-dir dist .` 或 `python -m build --no-isolation` |
| `Makefile:80-107` | PyPI / TestPyPI 发布 | 需 `PYPI_TOKEN`；`publish-test` 传 `--repository testpypi` |
| `uv.lock` | 锁定依赖 | `mise.toml` 指定工具版本；`uv` 为推荐包管理器 |
| `.github/workflows/release.yml` / `auto-tag-on-release.yml` | 发版自动化 | `CONTRIBUTING.md` 规定 `release/*` → `main` 自动发布 PyPI |

**诚实边界**：`.wally/config.json` 明确记录「no runtime deployment target; this is a Python library released via PyPI publish」，并标注 `Deploy: no rollback procedure found; PyPI uploads are irreversible`、`ready: pending` + 5 项 gaps；本页不虚构服务拓扑、健康检查端点或回滚命令。

## 2. 运行期持久化数据目录树契约（Disk Layout Contract）

> 库本身**不创建固定根目录**；以下路径全部由宿主/配置决定，Agent 编写文件读写逻辑前必须对齐：

```text
<宿主进程工作目录>/
├── <media_backend.root_path>/            # FileSystemMediaBackend(root_path)，默认 "/"
│   └── <key>                              # ContentPart.local_path 指定的不透明存储键
│       ├── ...                            # save() 用 mkdir(parents=True) 自动建父目录
│       └── ...                            # read()/exists()/get_local_path() 按同一 key 定位
├── <OCTOP_FEISHU_DEDUP_DB 路径>           # 可选；空则仅内存去重
│   └── feishu_seen                        # SQLite 表 (channel_id, message_id, seen_at)
├── .env                                   # git-ignored，凭据模板为 .env.example
├── examples/backends/ 运行目录              # HARNESS_AGENT_ROOT（示例后端，默认 ~/.octop-harness/<agent>）
└── dist/                                  # make build 产物（不入库）
```

| 路径 / 键 | 权威创建与读写方（`路径:行号`） | 约束 |
|---|---|---|
| `{root_path}/{key}` | `FileSystemMediaBackend.save`（`src/octop_gateway/media.py:60-63`）、`read`（`:65-69`）、`exists`（`:71-72`）、`get_local_path`（`:74-75`） | `save` 全量 `write_bytes` 覆盖；`key` 可能含子目录，`mkdir(parents=True)` 建父；`read` 缺文件抛 `FileNotFoundError` |
| `feishu_seen` 表 | `FeishuDedupStore._connect`（`src/octop_gateway/channels/feishu_dedup.py:93-104`）`CREATE TABLE IF NOT EXISTS` | 参数化 SQL、`threading.Lock` + `BEGIN IMMEDIATE`；无增量 `ALTER TABLE` 迁移 |
| 去重库路径解析 | `resolve_dedup_db_path(explicit)`（`src/octop_gateway/channels/feishu_dedup.py:28-35`） | `config.dedup_db_path` > `OCTOP_FEISHU_DEDUP_DB` > 空（仅内存） |
| 内存态（无磁盘） | `ChannelManager._channels/_queues/_workers/_session_locks`（`src/octop_gateway/manager.py:113-137`）、`GroupContextManager._buffers`（`src/octop_gateway/group_context.py:229`） | **进程重启即清空**，无任务恢复、无补偿重放 |

`ChannelManager.start()` 未注入 `media_backend` 时回退 `FileSystemMediaBackend("/")`（`src/octop_gateway/manager.py:168-169`）；这是库级兜底，生产宿主应显式注入受限目录，避免把媒体写到文件系统根。

## 3. 进程、子进程与外部网络边界

| 边界类型 | 方向与端口/协议 | 调用模块（`路径:行号`） | 安全与超时约束 |
|---|---|---|---|
| 入向监听 | 无 HTTP 监听；各平台 SDK 自行维护 WS/长轮询连接 | 12 个适配器 `start()`，如 `src/octop_gateway/channels/feishu.py:202-213`、`src/octop_gateway/channels/wecom.py:127-158`、`src/octop_gateway/channels/mqtt.py:102-161` | SDK 回调线程须经 `loop.call_soon_threadsafe` 重入事件循环（`src/octop_gateway/manager.py:275-295`、`src/octop_gateway/channels/mqtt.py:225-232`） |
| 出向 HTTP | `aiohttp.ClientSession` POST/GET 到 12 个平台 REST | `BaseChannel._ensure_http`（`src/octop_gateway/channel.py:408-433`）、各 `_send_*` | 各通道自定义 `ClientTimeout`（如 iLink 45s `weixin/api.py:48`、企微 webhook 10s `src/octop_gateway/channels/wecom.py:208`） |
| 出向 WS | 飞书/企微/QQ/小艺/元宝长连接 | 各适配器 `start()` | 断线重连、心跳（元宝 `src/octop_gateway/channels/yuanbao/protocol.py:315`）、飞书 watchdog（`:209-212`） |
| 出向 MQTT | `paho-mqtt` `publish` 到 `publish_topic` | `src/octop_gateway/channels/mqtt.py:235-240` | QoS 由 `MQTTConfig.qos` 决定；无 PUBACK 校验 |
| 外部 CLI / 子进程 | **本仓不拉起任何 `subprocess`/外部 CLI** | [仓库内未找到字面实现] | — |
| 平台 SDK 凭据 | Config 字段传入，不读环境变量（库源码） | `src/octop_gateway/channel.py:97-200`、`:182-193` | `missing_credentials()` 前置校验；`AGENTS.md:597-602` 要求密钥不明文落库、不回显、不写日志 |

## 4. 部署与发布边界（诚实声明）

- **无回滚**：`.wally/config.json` 标注 PyPI 上传不可逆、无回滚命令；发布前以 `make all` + `make build` 作最终门禁。
- **无就绪探针**：本库无 `GET /health`；宿主应以 `ChannelManager.start()` 是否完成、各适配器 `start()` 是否抛出异常作为运行期信号（单通道启动失败仅记日志不阻断，`src/octop_gateway/manager.py:188-195`）。
- **无持久化任务恢复**：`stop()` 清空内存队列与会话锁（`:212-243`），重启后需宿主重新 `add_*_channel` 并重建 subject 路由状态。
- **SOP 权威页**：环境准备见 [`../devops/env.md`](../devops/env.md)，测试环境部署与回滚见 [`../devops/test-env-deploy.md`](../devops/test-env-deploy.md)，二者由 `wally-init` 维护，本知识库只链接不改写。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 改媒体根路径语义：`src/octop_gateway/media.py:53-75` 与 `ChannelManager.start()` 回退逻辑（`src/octop_gateway/manager.py:168-169`）成对修改，并回归 `tests/test_media_integration.py`。
- 改去重库表结构：`src/octop_gateway/channels/feishu_dedup.py:93-104` 无迁移脚本，现有库需手工 `ALTER TABLE`；新增字段同步 `already_seen`（`:106-127`）。
- 新增运行期文件写入：必须评估是否需加入 `EPHEMERAL_PUSH_META`（`src/octop_gateway/push_routing.py:8-28`）与 `.gitignore` 的 `*.db`/`*.sqlite` 忽略规则。
- 发布前必跑：`make all` → `make build` → 检查 `dist/` 产物；`make publish` 需 `PYPI_TOKEN`。
- 关联文档：环境变量与凭据见 [`../contracts/configuration.md`](../contracts/configuration.md)，诊断信号见 [`runbook-and-observability.md`](runbook-and-observability.md)，外部黑盒边界见 [`boundary.md`](boundary.md)。

构建与单测命令速查见 [`dev-and-test.md`](dev-and-test.md)，仓内依赖矩阵见 [`../architecture/module-dep-matrix.md`](../architecture/module-dep-matrix.md)。
