---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [pyproject.toml, Makefile, tests/conftest.py, tests/test_manager.py, tests/test_channel_registration.py, AGENTS.md, .github/workflows/ci.yml]
symbols: [echo_processor, noop_processor, MockChannel, _StubChannel, _cleanup_registration]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/deployment-and-runtime.md]
---

# 构建启动与单测验证手册（Agent Verification Playbook）

本仓为 Python 3.12+ 库（hatchling 构建），所有命令核实自 `pyproject.toml`、`Makefile` 与 CI；修改代码后按下表选跑精准回归。外部权威的 SOP 测试规范见 [`../unittest/unittest.md`](../unittest/unittest.md) 与 [`../integration_test/integration_test.md`](../integration_test/integration_test.md)（仅链接，不改写）。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 配置来源（`路径:行号`） | 备注 / 前置环境变量 |
|---|---|---|---|
| 安装依赖 | `make install`（展开为 `uv sync --extra dev` 或 `pip install -e ".[dev]"`） | `Makefile:142`、`:159`、`pyproject.toml:52-65` | Python `>=3.12`（`pyproject.toml:11`），推荐 `uv` |
| 启用 git hooks | `make install-hooks` | `Makefile:142`、`AGENTS.md:160`、`:173` | 设置 `core.hooksPath=.githooks`，`git commit` 前跑 `make all` |
| 启动服务 / CLI | 本仓是库，**无服务启动命令**；宿主 `ChannelManager(processor=...)` → `await manager.start()` | `src/octop_gateway/manager.py:157-210`、`README.md:142-149` | 需平台凭据（Config 字段，非环境变量） |
| 冒烟自检 | `pytest tests/test_manager.py -q` | `pyproject.toml:137-142` | 预期全绿；无 HTTP 健康检查端点 |
| 全量单测 | `make test`（展开 `pytest -m "not integration"`） | `Makefile:130-132`、`pyproject.toml:141` | 排除 `@pytest.mark.integration` |
| 集成测试 | `make test-integration`（`pytest -m integration`） | `Makefile:135-137`、`pyproject.toml:141` | 需网络与平台凭据；`.wally/config.json` 标记 IT 缺成功判据 |
| 单文件/单用例验证 | `uv run pytest tests/channels/test_feishu.py -k media -xvs` | `AGENTS.md:171` | 改单模块优先跑精准用例 |
| 静态检查 / Lint | `make lint`（`ruff check src tests` + `ruff format --check src tests`） | `Makefile:112-117`、`pyproject.toml:80-110` | ruff line-length 120（`:82`） |
| 类型检查 | `make typecheck`（`mypy src`） | `Makefile:125-127`、`pyproject.toml:116-131` | mypy strict（`:117`） |
| 格式化 | `make format`（`ruff check --fix` + `ruff format`） | `Makefile:119-123` | 会**改写文件**；提交钩子自动执行 |
| 全质量门禁 | `make all`（format + lint + typecheck + test） | `Makefile:109` | CI 等价门禁 |
| 构建产物 | `make build`（`uv build --out-dir dist .` / `python -m build`） | `Makefile:63-77`、`pyproject.toml:73-74` | wheel 含 `src/octop_gateway` |
| 发布 | `make publish` / `make publish-test` | `Makefile:80-107` | 需 `PYPI_TOKEN`；PyPI 上传不可逆 |

CI 等价门禁在 `.github/workflows/ci.yml`：仅 `pull_request` 触发，Python 3.12 矩阵，依次 `make install` → `make lint` → `make typecheck` → `make test`；`fail-fast: false`，`concurrency` 组 `ci-${{ github.ref }}` 取消在途运行。

## 2. 源码模块 → 必跑回归测试映射表（Module-to-Test Map）

> `tests/` 共 42 个 Python 文件，`tests/channels/` 镜像 12 个平台适配器。Agent 改代码后必查此表：

| 被修改的源码文件 / 目录 | 必跑测试文件 | 关键测试函数 / 覆盖契约点 | 精确运行命令 |
|---|---|---|---|
| `src/octop_gateway/channel.py` | `tests/test_channel.py`、`tests/test_channel_config.py`、`tests/channels/test_error_delivery.py` | 共享模板、Config 解析、`ERROR` 终止与流闭合 | `pytest tests/test_channel.py tests/test_channel_config.py` |
| `src/octop_gateway/manager.py` | `tests/test_manager.py`、`tests/test_channel_registration.py` | 队列/worker/会话锁、`add_channel`、准入钩子 | `pytest tests/test_manager.py` |
| `src/octop_gateway/models.py` | `tests/test_models.py`、`tests/test_media.py` | 判别联合、事件构造、三源优先级 | `pytest tests/test_models.py tests/test_media.py` |
| `src/octop_gateway/constraints.py` | `tests/test_constraints.py`、`tests/channels/test_typing_indicator.py` | 滑动窗口限流、超时守卫、打字保活 | `pytest tests/test_constraints.py` |
| `src/octop_gateway/group_context.py` | `tests/test_group_context.py`、`tests/channels/test_qq_group_commands.py`、`test_qq_group_info.py` | `owner_commands_only`/`owner_tools_only`、被动缓冲、降级 | `pytest tests/test_group_context.py tests/channels/test_qq_group_commands.py` |
| `src/octop_gateway/push_routing.py` | `tests/test_push_routing.py` | `EPHEMERAL_PUSH_META` 剥离与字段回填 | `pytest tests/test_push_routing.py` |
| `src/octop_gateway/media.py` / `utils.py` / `format_tables.py` | `tests/test_media.py`、`test_media_integration.py`、`test_utils.py`、`test_format_tables.py` | 后端读写、消息合并、表格降级 | `pytest tests/test_media.py tests/test_utils.py tests/test_format_tables.py` |
| `src/octop_gateway/channels/__init__.py` | `tests/test_channel_registration.py` | 插件 kind 注册/注销、parity 守护 | `pytest tests/test_channel_registration.py` |
| `src/octop_gateway/channels/feishu.py` | `tests/channels/test_feishu.py`、`test_send_local_media.py` | 字典键拼装、去重、媒体上传 | `pytest tests/channels/test_feishu.py` |
| `src/octop_gateway/channels/qq/` | `tests/channels/test_qq.py`、`test_qq_stream.py`、`test_qq_stream_blocks.py`、`test_qq_reference.py`、`test_qq_group_commands.py`、`test_qq_group_info.py`、`test_qq_plugin_settings.py` | Markdown 降级、流式帧、群策略 | `pytest tests/channels/test_qq.py tests/channels/test_qq_stream.py` |
| `src/octop_gateway/channels/telegram/` | `tests/channels/test_telegram*.py`（9 个文件） | 富表、格式化、激活、按钮、图片 mime | `pytest tests/channels/test_telegram.py tests/channels/test_telegram_formatting.py` |
| `src/octop_gateway/channels/weixin/` | `tests/channels/test_weixin.py` | iLink 字典与 camelCase 解包 | `pytest tests/channels/test_weixin.py` |
| 其余每平台 `channels/<kind>.py` | `tests/channels/test_<kind>.py` | 对应平台字典与降级 | `pytest tests/channels/test_<kind>.py` |
| `examples/backends/octop_harness.py` | `tests/test_octop_harness_backend.py` | `_build_request` 适配 | `pytest tests/test_octop_harness_backend.py` |

## 3. 测试环境隔离与 Mock / Fixture 编写规范

从 `tests/conftest.py` 与核心单测提取的硬约定（Agent 新增单测必须复用，禁止自创破坏隔离的写法）：

1. **共享处理器夹具**：`tests/conftest.py:10-13` 的 `echo_processor` 产出 `MessageEvent.text(...)` + `completed()`；`:16-18` 的 `noop_processor` 只产出 `completed()`。新增测试直接复用，避免重复造生成器。
2. **MockChannel 模式**：`tests/test_manager.py:19-60` 定义 `MockChannel(BaseChannel)`，实现全部 6 个抽象方法并把 `sent` 记录为内存列表（`:36-46`）；这是测试 `ChannelManager` 调度逻辑的标准替代，不打真实网络。
3. **注册清理 autouse fixture**：`tests/test_channel_registration.py:29-34` 的 `_cleanup_registration` 在 `yield` 后遍历 `_PLUGIN_OWNERS` 逐个 `unregister_channel_kind`，防止插件 kind 污染后续测试；新增注册测试必须复用该 fixture。
4. **平台 SDK / HTTP 打桩**：`tests/channels/` 各单测对 SDK 与 `aiohttp` 会话打桩（如 `test_feishu.py`、`test_slack.py`），`pyproject.toml:141` 的 `integration` marker 把需网络的用例隔离，`make test` 用 `-m "not integration"` 排除。
5. **临时目录与单例**：`tests/test_media.py`、`test_media_integration.py` 用 `tmp_path` 隔离 `FileSystemMediaBackend` 根目录；`FeishuDedupStore` 的 `_STORES` 全局缓存（`src/octop_gateway/channels/feishu_dedup.py:20`）测试时需注意跨用例污染。
6. **提交禁令**：`.gitignore` 忽略 `*.db`/`*.sqlite`、`.coverage`、`htmlcov/`、`logs/`、`sessions/`、`.media-cache/`；`AGENTS.md` 与 `CONTRIBUTING.md` 要求不把测试日志、向量结果或本机会话记录作为源码提交。
7. **钩子铁律**：`AGENTS.md:173` 规定 `make install-hooks` 后每个 `git commit` 先跑 `make all`；`SKIP_PRECOMMIT=1` 或 `--no-verify` 仅限紧急，严禁为落地红套件跳过。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增平台通道：同步 `tests/channels/test_<kind>.py`、`examples/<kind>_bot.py`、`pyproject.toml:26-42` 依赖与 `:123-131` mypy override，见 [`../architecture/channel-adapters.md`](../architecture/channel-adapters.md) §5。
- 改 CI 门禁：`.github/workflows/ci.yml` 的 4 步序列与 `Makefile:109` 的 `make all` 必须一致；改测试 marker 需同步 `pyproject.toml:140-142`。
- 改 `MessageProcessor` 契约：同步 `tests/conftest.py:10-18`、全部 `examples/*_bot.py` 与 [`../business/wf-inbound-processing.md`](../business/wf-inbound-processing.md)。
- 必跑：提交前 `make all`；局部改动按 §2 精准回归。

部署产物与运行期目录契约见 [`deployment-and-runtime.md`](deployment-and-runtime.md)，诊断信号见 [`runbook-and-observability.md`](runbook-and-observability.md)。
