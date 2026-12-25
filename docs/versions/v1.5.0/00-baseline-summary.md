# EiheiZone v1.5.0 基线摘要

| 属性 | 内容 |
| --- | --- |
| 基线版本 | `v1.5.0` |
| 后端技术栈 | Python 3.14、FastAPI、SQLAlchemy、Alembic、PostgreSQL 17、Pillow |
| 前端技术栈 | Next.js 16（App Router）、React 19、TypeScript、Tailwind CSS、Vitest、Playwright |
| 后端领域模块 | `auth`、`posts`、`members`、`qas`、`expenditures`、`notifications`、`dashboard`（共 7 个业务模块） |
| 数据库 Migration Head | `b2c3d4e5f6a7`（较 `v1.4` head `f1a2b3c4d5e6` 增量新增 `a7c8d9e0f1b2`、`b2c3d4e5f6a7`） |
| 媒体与清理能力 | `post_images`（动态最多 9 张九宫格）+ `member_images`（成员图库最多 299 张并发 + 480px `_thumb.webp` 伴生缩略图），均纳入 `media-cleanup-worker` |
| 归档任务范围 | Task `001`–`009`（8 条 `Accepted` + 1 条历史未竟延期记录 `002`） |
| 工程协作基线 | 对齐 Prisk-System：开工门禁（Hard Stop）、全变更建任务、四节两段式模板、轻量 ADR 与按改动范围检查 |

---

## 1. 数据库变更汇总（较 v1.4）

| Revision | Down Revision | 变更内容 | 来源任务 |
| :--- | :--- | :--- | :---: |
| `a7c8d9e0f1b2` | `f1a2b3c4d5e6` | 纯增量建表：`member_images`、`member_profiles`、`member_albums`、`member_photos` | [004](tasks/004-member-spaces.md) |
| `b2c3d4e5f6a7` | `a7c8d9e0f1b2` | `qas` 新增 `is_proxy`；新建 `qa_answers` 并将存量单回答无损迁移为首条记录，清理原单回答字段与排他约束 | [008](tasks/008-multi-answer-qa.md) |

---

## 2. 阶段核心验证事实（来自各任务验收记录）

- **成员空间与 Migration（Task `004`）**：后端 `ruff check` 与 `pytest backend/tests/members backend/tests/integration`（49 passed）通过；本地开发库升级至 `a7c8d9e0f1b2`；前端 `lint`、`typecheck`、`vitest`（37 files / 118 tests）与 `build` 通过。
- **上传与图库优化（Task `005`、`006`）**：后端 `ruff check`、`pytest tests/members tests/posts`（48 passed）及 `test_member_thumbnails.py`（3 passed）通过；前端 `lint`、`typecheck`、`vitest`（38 files / 124 tests）与 `build` 通过。
- **动态九宫格修复（Task `007`）**：后端 `ruff check` 与 `test_post_images.py` 通过；前端 `lint`、`typecheck`、`vitest`（38 files / 134 tests）与 `build` 通过。
- **多回答 QA 升级（Task `008`）**：本地 `alembic upgrade head` 升至 `b2c3d4e5f6a7`；后端 `ruff check`、`test_qa_schemas.py`（13/13）、`test_api_contract.py` 与 `test_api_permissions.py` 通过；前端 `typecheck`、`lint`、`vitest`（38 files / 124 tests）与 `build` 通过。
- **归档与工作流重构（Task `009`）**：纯文档与规范变更，通过 `git diff --check`、运行时与历史冻结目录零改动检查及全量相对链接核验（详见 [009](tasks/009-v15-archive-and-prisk-workflow.md)）。

---

## 3. 已知局限与待承接主题

1. **COS 每日定时备份与告警未落地**：`backup-to-cos.sh` 修复已合入主干且完成一次演练，但生产服务器每日 cron 与失败告警未部署（详见 [002](tasks/002-basic-disaster-recovery.md)）。
2. **QA 回答卡片尚未联动成员空间头像**：当前回答卡片以作者 `display_name` 首字符作占位头像，未连表读取 `member_profiles.avatar_image_id`；回答修改直接覆写 `content`，暂不保存历史版本快照（详见 [008](tasks/008-multi-answer-qa.md)）。
3. **生产部署与 Migration 顺序**：部署包含 `b2c3d4e5f6a7` 的版本时，须先完成 `alembic upgrade head` 再启动新版后端；`rollback.sh` 不逆向执行 Alembic 降级。
