# EiheiZone 开发流程

| 适用版本 | v1.5.0+ |
| --- | --- |
| 状态 | Active |
| 更新时间 | 2026-12-25 |
| 任务 | [009](../versions/v1.5.0/tasks/009-v15-archive-and-prisk-workflow.md) |

## 迭代生命周期

所有变更均须建任务并遵循一任务一分支、四节两段式模板、开工门禁（Hard Stop）与收工同步冻结归档；完整定义以 [任务与分支](branching-and-tasks.md) 为唯一来源，此处不重复展开。同一目标下的后续提交与评审修复继续复用同一任务与分支。

## 分支、Pull Request 与部署

- 从最新 `main` 创建与任务一对一的短期分支。代码、测试、Migration 与受影响文档在同一分支完成。允许查看 `status`、`diff` 和 `log`；提交、推送、PR、合并和创建 Tag 须由用户明确授权或本地执行。
- PR 标题使用 `<type>(<scope>): <summary> [NNN]`，正文按 `.github/pull_request_template.md` 填写。
- `Backend`、`Frontend`、`Deployment artifacts` 三项 CI required checks 全部通过后才可合并至 `main`；合并后立即删除本地与远端分支。
- 合并到 `main` 后，仅当变更触碰运行时代码、部署脚本或会进入站点的静态资源时才触发 `main` CI 与生产自动部署；仅包含 `docs/**`、根目录三份 README、`AGENTS.md`、`.github/pull_request_template.md` 或 `.github/workflows/**` 的 push 在 PR 阶段完成检查，合入后不触发生产部署。

## 检查门槛

按实际改动范围执行对应本地检查（纯文档与规范任务仅需 `git diff --check` 及链接/边界核查，不机械执行无关的代码测试或构建）：

```powershell
backend/.venv/Scripts/ruff.exe check backend
backend/.venv/Scripts/python.exe -m pytest -c backend/pyproject.toml backend/tests
npm --prefix frontend run lint
npm --prefix frontend run typecheck
npm --prefix frontend test
npm --prefix frontend run build
git diff --check
```

- 涉及数据库结构变化时，须在专用开发或测试数据库执行 `alembic upgrade head` 验证，严禁连接生产数据库；
- 涉及端到端浏览器主链路变更时，按需使用 `frontend/e2e/run-local.ps1` 验证；
- 公开 API、权限模型、数据库契约或部署边界发生变化时，须在任务第 2 节写清兼容性；仅对易被后续会话推翻的跨模块/长期契约拍板另建 20–40 行轻量 ADR（参见 [`docs/adr/README.md`](../adr/README.md)）。

## 变更同步清单

| 变更内容 | 同步更新位置 |
| --- | --- |
| 新功能或缺陷修复 | 代码、回归测试、当次任务第 3 节验证记录 |
| 数据库结构变化 | Alembic Migration、专用测试库升级验证记录、`docs/architecture.md` head 信息 |
| 系统组件、权限或数据契约变化 | `docs/architecture.md`（跨模块长期拍板按需补轻量 ADR） |
| 部署、回滚、备份或清理方式变化 | `docs/operations.md` |
| 活动任务新增或状态变化 | `docs/tasks/README.md` 活动任务表 |

## 文件生命周期

- `backend/app/`、`backend/alembic/`、`backend/tests/`、`frontend/src/`、`frontend/e2e/`、`tests/`：受版本控制的源码、迁移与测试；
- `docs/versions/<version>/`：验收后的冻结版本归档，不回写新行为；
- `docs/tasks/`：当前活动任务、可选活动阶段蓝图、总控 `README.md` 与标准模板 `_task-template.md`；
- `docs/standards/`：文档结构、任务与分支、开发流程规范；
- `docs/adr/`：长期有效的轻量架构决策记录；
- `backend/.venv/`、`frontend/node_modules/`、`frontend/.next/`、`.env`、`.local/` 与测试/缓存产物：本地生成或私密文件，不纳入 Git。

## 版本发布

当积累若干 `Accepted` 任务需要封箱发版时，按 [任务与分支](branching-and-tasks.md) 的归档规则在收工任务分支完成 `docs/versions/<version>/` 归档与全仓文档同步。归档 PR 合并、生产部署（如涉及代码）与健康检查全部通过后，由维护者在确认提交上创建 annotated Git Tag（如 `v1.5.0`）与 GitHub Release。
