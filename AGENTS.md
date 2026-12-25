# EiheiZone 工程协作规范

## 1. 沟通与仓库边界

- 使用中文回复用户；修改文件前先说明改动范围，完成后如实汇报实际结果与未验证项；当用户仅要求解释、诊断或审查时，不修改任何文件。
- `eiheizone/` 为独立 Git 仓库根目录；上一级 `EiheiZone/` 目录与 `notes/` 不属于本仓库，不进行初始化、提交、推送或读写。
- `backend/` 为 FastAPI（Python 3.14）工作区：`app/core/` 与 `app/db/` 保存配置、安全、错误与数据库基础；`app/modules/` 按 `router -> service -> repository` 组织业务，授权、事务与业务规则收敛在 Service；`alembic/versions/` 保存迁移脚本；`tests/` 保存测试。
- `frontend/` 为 Next.js App Router（TypeScript）工作区：`src/app/` 放路由与布局，`src/features/` 放各领域代码，`src/components/` 放共享组件，`e2e/` 放 Playwright 测试，`public/` 放静态资源。
- 代码与测试约定：Python 用 4 空格、`snake_case` 与 `PascalCase`；TypeScript 用 2 空格、`kebab-case` 文件名、`PascalCase` 组件与 `camelCase` 值；遵循 Ruff、ESLint 与 TypeScript 检查，已有模式足够时不引入新抽象。测试命名为 `test_*.py`、`*.test.ts(x)`、`*.spec.ts`，覆盖权限边界、校验、API 契约、事务、Migration 与 UI 变更，缺陷修复须补回归测试。

## 2. 文档职责分工

- `README.md` / `README.zh-CN.md` / `README.ja.md`：对外项目简介与本地配置指南。
- `docs/README.md`：中文文档总入口与全景索引。
- `docs/architecture.md`：当前系统架构、模块职责、接口与数据安全边界。
- `docs/operations.md`：CI/CD、自动部署、回滚、媒体清理与 COS 备份恢复手册。
- `docs/standards/`：文档结构、任务与分支、开发流程等工程规范（唯一来源）。
- `docs/tasks/`：当前活动任务、可选活动阶段蓝图与四节两段式标准模板 `_task-template.md`。
- `docs/adr/`：长期架构决策记录（仅记易被后续会话推翻的跨模块/长期契约拍板）与轻量模板 `_adr-template.md`。
- `docs/versions/`：已冻结的阶段归档记录（`v1`–`v1.4` 历史归档与 `v1.5.0` 起的三段式版本归档），冻结后不回写新行为。
- `docs/assets/`：现行文档架构图与展示资产。

## 3. 开发与任务工作流

- 任何变更均须对应一条任务记录，文件格式为 `docs/tasks/NNN-short-name.md`（编号全局三位单调递增，下一可用编号统一以 `docs/tasks/README.md` 为准）。
- 任务须包含 6 项 YAML 前言字段：`task_id`、`target_version`、`title`、`status`（`Proposed` / `In Progress` / `Accepted`）、`branch`、`date`。
- 分支与任务一对一绑定，从最新 `main` 切出，命名形式为 `<type>/<三位任务编号>-<短英文名>`（类型限 `feat`、`fix`、`docs`、`refactor`、`chore`、`exp`，全小写 kebab-case，严禁带版本号）。同一任务的后续修改留在该分支，合入 `main` 后及时删除本地与远端分支。
- **开工门禁（Hard Stop）**：未经用户确认前，禁止修改任何源码或核心文档。开启新任务时，须先建分支并**仅**编写 `docs/tasks/NNN-short-name.md` 第 1–2 节（`status: "In Progress"`），随后停止操作等待用户确认；确认后再实施变更、跑检查并补齐第 3–4 节（仅列关键入口与既有测试改动理由，不罗列全量改动文件清单）。以下两种情况免二次确认：① 用户已通过 `/plan` 批准等价方案；② 用户明确指令跳过确认直接实施。
- 仅当变更涉及易被后续会话推翻的跨模块或长期契约拍板时，提议补充一条 20–40 行轻量 ADR（`docs/adr/`）；做架构或契约改动前先查看 `docs/adr/README.md`。不新增平行的 `.cursor/rules` 文件。
- 文档记录以真实事实为主，不把计划写成结果，避免跨任务冗余套话。
- 阶段里程碑收工时，已完成任务文档（自 `v1.5.0` 起含收工归档任务本身）迁入 `docs/versions/<version>/tasks/`；若存在活动阶段蓝图，一并迁入 `docs/versions/<version>/` 根目录。

## 4. 本地环境与执行命令

### 本地环境保护

- 默认只修改仓库内已跟踪的源代码、测试、Migration 与文档；未经用户明确要求，不得创建、删除、移动、重建或修改 `backend/.venv`、`frontend/node_modules`、`.idea`、`.env`、`.next`、缓存、测试/覆盖率产物、Docker 容器/卷或任何仓库外路径（仅在用户明确要求修复当前 IDE 运行配置时，可将其中绝对路径改为 `$PROJECT_DIR$`，仍不得修改全局 IDE 配置）。
- 未经用户明确要求，不得运行 `uv sync`、`uv pip install`、`pip install`、`npm install`、`npm ci` 或全局/系统包管理器，不得修改 PATH、注册表或 Shell/用户目录配置；后端优先使用现有 `backend/.venv/Scripts/{python,ruff}.exe`，前端优先使用 `frontend/node_modules/.bin`，依赖或路径缺失时仅报告等待决定。
- 不得通过删除缓存或未跟踪文件“清理”工作树；不得使用 `git clean`、`git reset`、`git checkout --`、`git restore` 丢弃工作树内容；不得擅自切换或删除分支。
- 测试、构建与迁移必须明确指向专用开发或测试数据库，严禁连接生产库或对开发库做破坏性操作；修改本机服务、数据库、容器或外部服务器前须先说明范围并获授权。
- 不为验证启动长期驻留服务、后台进程或自动重载进程；需手动测试时仅给出启动命令与工作目录（除非用户明确要求代理启动管理）。

### 检查命令

变更完成后按实际改动范围运行对应检查（纯文档与规范任务仅需 `git diff --check` 及链接/边界核查，不机械执行无关的代码测试或构建）：

```powershell
backend/.venv/Scripts/ruff.exe check backend
backend/.venv/Scripts/python.exe -m pytest -c backend/pyproject.toml backend/tests
npm --prefix frontend run lint
npm --prefix frontend run typecheck
npm --prefix frontend test
npm --prefix frontend run build
git diff --check
```

Playwright 端到端测试使用 `frontend/e2e/run-local.ps1`；Alembic 迁移与迁移测试仅面向专用开发或测试数据库执行。

## 5. 交付、Git 与生产运维边界

- 允许查看 `git status`、`git diff`、`git log`；不自动执行 `git commit`、`git push`、创建/合并 PR、创建 Git Tag、强推或改写已发布历史，均须用户明确要求或在本地确认执行。
- 提交遵循 Conventional Commits（如 `feat(posts): add image support`、`fix(auth): reject expired sessions`）；PR 标题格式为 `<type>(<scope>): <summary> [NNN]`，正文按 `.github/pull_request_template.md` 填写。
- 每次提交的 Author 与 Committer 均为 `Zhang Huanzhi <zhanghuanzhi520@gmail.com>`，不添加任何 `Co-authored-by` 尾注。
- 严禁提交 `.env` 文件、凭据、真实家庭数据、数据库导出、SSH/签名密钥或私密产物。
- PR 须通过 `Backend`、`Frontend`、`Deployment artifacts` 三项 required checks 后方可合入 `main`；仅涉及 `docs/**`、根目录三份 README、`AGENTS.md`、`.github/pull_request_template.md` 或 `.github/workflows/**` 的合并由 `ci.yml` 跳过生产部署。
- 进行已授权的服务器运维时，先读取本机忽略文件 `.local/server-login.md` 获取主机、端口、用户与本机私钥路径（不保存密码、私钥内容或验证码）；连接前确认任务范围，优先使用密钥和标准 SSH 端口，必要时再尝试备用端口。
