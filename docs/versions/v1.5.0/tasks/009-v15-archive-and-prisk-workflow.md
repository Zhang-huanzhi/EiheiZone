---
task_id: "009"
target_version: "v1.5.0"
title: "v1.5.0 阶段冻结归档与 Prisk 工程协作及任务工作流迁移"
status: "Accepted"
branch: "docs/009-v15-archive-and-prisk-workflow"
date: "2026-12-25"
---

# 009：v1.5.0 阶段冻结归档与 Prisk 工程协作及任务工作流迁移（v1.5.0 Archive & Prisk Workflow Alignment）

> - **变更规模**：归档历史任务 `001`–`008` 及收工任务 `009` 至 `v1.5.0`；全面对标 Prisk-System 重构协作规范、四节两段式任务模板、轻量 ADR 与活动工作区，重写 `architecture.md` 与 `operations.md` 提升可读性，清理 `docs/assets/` 废弃图表并同步三语根 README
> - **改动边界**：不改动任何应用源码、测试、Migration、CI 或部署脚本；不回写已冻结的 `v1`–`v1.4` 归档及 `001`–`008` 历史任务正文
> - **验证结果**：`git diff --check` 零错误；运行时与 `v1`–`v1.4` 历史目录零改动；`001`–`008` 与 `HEAD` 8/8 字节完全一致；18 份文档 107 / 107 相对链接零断链

## 1. 目标与边界（Goals & Scope）

EiheiZone 的 `v1.5` 阶段功能（`001`、`003`–`008`）已合入 `main` 但尚未封箱，活动目录中仍积压旧任务与延期项 `002`，且 `docs/README.md` 与 `docs/architecture.md` 已落后于最新代码实现。同时，现有 `AGENTS.md` 与六节旧模板缺少开工停顿门禁、活动任务索引与轻量 ADR 机制，不利于后续持续推进。本任务先将现有阶段完整冻结归档至 `docs/versions/v1.5.0/`，再将整套工程协作与任务推进体系对齐到 Prisk-System 的最新实践。

### 做什么（In Scope）

- **冻结归档 `v1.5.0` 阶段资产**：
  - 新建 `docs/versions/v1.5.0/`，按 Prisk 结构建立 `tasks/` 子目录、`README.md` 与 `00-baseline-summary.md`；
  - 将 `001`–`008` 原样迁入 `docs/versions/v1.5.0/tasks/`，并在归档说明中如实记录 `002`（COS 防灾）已合入部分与未完成的每日 cron / 告警遗留边界；
  - 本任务完工收口时，将 `009` 自身一并迁入 `docs/versions/v1.5.0/tasks/` 同步冻结，使活动区清空并由下一任务从 `010` 起步。
- **全面对齐 Prisk 协作与任务工作流**：
  - 重构 `AGENTS.md`：采用全中文清晰结构，引入开工门禁（Hard Stop）、全变更建任务、轻量 ADR 触发机制、按改动范围执行检查与收工任务同步冻结规则，同时完整保留 EiheiZone 独有的本机环境与工作树保护、Git 提交人身份、生产安全与 `.local/server-login.md` 运维约束；
  - 升级 `docs/tasks/`：以四节两段式高信噪比模板替换 `_template.md` 为 `_task-template.md`，新增 `docs/tasks/README.md` 集中维护活动任务表、写作原则与下一任务编号（`010`）；
  - 建立 `docs/adr/`：新增 `docs/adr/README.md`（极简触发原则与索引表）及 20–40 行轻量模板 `docs/adr/_adr-template.md`；
  - 完善 `docs/standards/`：新增 `README.md` 与 `document-structure.md`，重写 `branching-and-tasks.md` 与 `development-process.md`，在规范中预留可选阶段蓝图（`vX.Y-blueprint.md`）归档机制；
  - 移除旧版 `docs/schemas/task-frontmatter.schema.json`（及空目录 `docs/schemas/`），改为统一采用 Prisk 的 6 字段 YAML 前言契约。
- **同步入口、现行手册与清理废弃资产**：
  - 更新 `docs/README.md`、`docs/versions/README.md`、`.github/pull_request_template.md` 与根目录三语 `README.md` / `README.zh-CN.md` / `README.ja.md`（同步 `v1.5.0` 能力、成员空间、多回答 QA 权限与完整模块清单）；
  - 重构 `docs/architecture.md` 与 `docs/operations.md` 结构以提升可读性，补齐 `008` 多回答 QA、`member_images`、Migration head `b2c3d4e5f6a7` 并修复 `002` 归档引用；
  - 清理 `docs/assets/` 中 5 个零引用废弃图表与滞后重复的 `architecture-v1.5.png`，架构图统一引用原生 `architecture-v1.5.svg`。

### 不做什么（Out of Scope）

- **不触碰运行时与工程代码**：不修改 `backend/`、`frontend/`、`tests/`、Alembic Migration、Docker Compose、部署脚本或 `.github/workflows/`；
- **不改写冻结历史**：不重写 `docs/versions/v1`–`v1.4` 及迁入 `v1.5.0/tasks/` 的 `001`–`008` 历史任务正文与旧 YAML 前言（历史归档沿用 `v1`–`v1.4` 原目录名）；
- **不硬凑空壳资产**：本次不新建无实质内容的 `docs/blueprint.md`、`docs/standards/development-roadmap.md` 或 `ADR-0001`，待后续真正出现阶段规划或长期跨模块决策时按需新增；
- **不自动清理本地旧分支**：仅记录本地残留的历史分支提醒，不在本任务中删除已有分支。

## 2. 设计与取舍（Design & Trade-offs）

### 核心设计（Core Design）

**文档分层与单一数据源**完全对齐 Prisk 的目录分工：`AGENTS.md` 聚焦跨会话硬性协作门禁、项目结构、本地环境保护与按范围检查命令；`docs/standards/` 承担规范唯一来源（文档结构、分支与任务、开发流程）；`docs/tasks/README.md` 承担活动状态与编号发号器；`docs/adr/` 仅沉淀后续会话容易误改的长期跨模块拍板；`docs/versions/<version>/` 以 `README.md` + `00-baseline-summary.md` + `tasks/` 承接每个冻结里程碑。

**任务生命周期与模板机制**落地四节两段式闭环：任何变更均对应唯一三位编号与一对一分支（`<type>/NNN-short-name`），YAML 前言精简为 `task_id`、`target_version`、`title`、`status`（`Proposed` / `In Progress` / `Accepted`）、`branch`、`date` 六项。开工前仅编写第 1–2 节并触发硬性停顿等待人工确认（仅 `/plan` 已批准或用户明确跳过时免二次确认）；完工后按改动范围运行对应检查并补齐第 3–4 节，仅保留关键入口指针、既有测试改动理由与按主题记录的后续衔接，不罗列全量改动文件清单。

**EiheiZone 专属硬约束融合**确保迁移工作流时不削弱既有安全底线：新 `AGENTS.md` 完整保留本机环境与工作树保护条款（禁止擅自变更 `.venv`/`node_modules`/缓存、禁止擅自装包或丢弃工作树、禁止启动长期后台进程、禁止连接生产库）、指定提交者身份（`Zhang Huanzhi <zhanghuanzhi520@gmail.com>`，不加 `Co-authored-by`）、`.local/server-login.md` 运维入口以及 CI 跳过纯文档生产部署的边界说明。

### 核心契约与不变量（Contracts & Invariants）

| 维度 | 必须成立的不变量 |
| :--- | :--- |
| 编号连续性 | 任务编号跨版本全局单调递增不重编；`001`–`009` 随 `v1.5.0` 同步冻结，活动区下一可用编号明确为 `010` |
| 历史冻结边界 | `docs/versions/v1`–`v1.4` 零改动；`001`–`008` 原样迁入 `docs/versions/v1.5.0/tasks/`，不篡改既有记录与旧 frontmatter |
| 门禁一致性 | `AGENTS.md`、`docs/standards/branching-and-tasks.md`、`docs/tasks/README.md` 与 `_task-template.md` 对三态、六字段、四节两段式与开工门禁表述严格一致 |
| 部署安全边界 | 全部变更均落在 `.github/workflows/ci.yml` 的 `paths-ignore` 范围内，合并后不触发生产部署，且活动文档与 `v1.5.0` 归档内相对链接零断链 |

### 取舍（Trade-off）

| 决策（选了什么） | 放弃的方案 | 原因与已知代价 |
| :--- | :--- | :--- |
| 单任务 `009` 合并完成 `v1.5.0` 归档与 Prisk 规范迁移，并同步冻结 `009` 自身 | 拆分为 `009`（仅归档）与 `010`（仅改规范）两条任务 | 一次收口即可按新规范确立 `v1.5.0/tasks/` 目录结构并彻底清空 `docs/tasks/`；代价是本任务改动文档数略多，需在收工前做全量相对链接校验 |
| `002`（COS 防灾）随 `v1.5.0` 一并归档并在版本说明记清未完成边界，取消 `Deferred` 状态 | 将 `002` 留在 `docs/tasks/` 并保留 `Deferred` 或转为 `Proposed` | `002` 已有部分修复合入主干且长期停滞，继续留在活动区会破坏干净的 `v1.6` 起点；归档后状态体系完全对齐 Prisk 三态，后续重做 COS 定时备份与告警时单开新编号任务即可 |
| 新版本归档目录从 `v1.5.0/` 起采用三段式，与已有 Git Tag（`v1.0.0`、`v1.1.0`）及 Prisk 对齐 | 延续 `v1`–`v1.4` 的两段式目录命名 `docs/versions/v1.5/` | 与 Prisk `target_version: "vX.Y.Z"` 及仓库历史 Tag 语义一致；代价是 `docs/versions/` 中 `v1`–`v1.4` 与 `v1.5.0` 及后续版本存在历史格式分界，需在索引中写明 |
| 移除旧版 `docs/schemas/task-frontmatter.schema.json`，仅在规范与模板中维护 6 字段契约 | 保留并同步维护 JSON Schema 文件 | CI 并未自动校验该 Schema，继续维护徒增双源同步成本；代价是放弃机器可读的 JSON Schema 校验文件，依赖模板与人工/评审核对 |

## 3. 验证与关键变更（Verification & Key Changes）

### 关键入口（Key Entry Points）

| 模块 | 入口文件 | 说明 |
| :--- | :--- | :--- |
| 协作门禁 | [AGENTS.md](../../../../AGENTS.md) | 融合开工门禁、轻量 ADR、按范围检查与 EiheiZone 本地保护/运维规则 |
| 工程规范 | [branching-and-tasks.md](../../../standards/branching-and-tasks.md)、[development-process.md](../../../standards/development-process.md)、[document-structure.md](../../../standards/document-structure.md) | 任务、分支、四节两段式模板与归档规则唯一来源 |
| 任务工作区 | [docs/tasks/README.md](../../../tasks/README.md)、[_task-template.md](../../../tasks/_task-template.md) | 活动任务总控表（下一编号 `010`）与标准任务模板 |
| 轻量 ADR | [docs/adr/README.md](../../../adr/README.md)、[_adr-template.md](../../../adr/_adr-template.md) | 跨模块长期契约拍板索引与 20–40 行轻量模板 |
| `v1.5.0` 归档 | [v1.5.0/README.md](../README.md)、[00-baseline-summary.md](../00-baseline-summary.md) | `001`–`009` 完整归档索引、Migration 基线与 `002` 遗留边界 |
| 架构与运维 | [architecture.md](../../../architecture.md)、[operations.md](../../../operations.md)、[docs/README.md](../../../README.md)、[pull_request_template.md](../../../../.github/pull_request_template.md) | 对标 Prisk 重构架构与运维文档结构、清理 `docs/assets/` 废弃图表，并同步三语根 README 与 PR 检查清单 |

### 验证结果（Verification Results）

| 检查项 | 核验方式 | 结果 |
| :--- | :--- | :--- |
| 空白与格式 | `git diff --check` | 通过（0 错误） |
| 改动边界隔离 | `git diff --stat -- backend frontend tests .github/workflows docs/versions/v1 docs/versions/v1.1 docs/versions/v1.2 docs/versions/v1.3 docs/versions/v1.4` | 通过（空输出，零改动） |
| 历史任务原样归档 | 比对 `HEAD:docs/tasks/001`–`008` 与 `docs/versions/v1.5.0/tasks/001`–`008` Git Blob 哈希 | 通过（8 / 8 完全一致） |
| 相对链接完整性 | Python 相对链接脚本校验全仓活动文档与 `v1.5.0` 归档文档 | 通过（18 份非模板文档共 107 / 107 链接零断链） |
| 旧规范残留扫描 | 扫描活动文档中旧 `_template.md`、`task-frontmatter.schema.json`、`TNNN` 与过时 `Deferred` 标记 | 通过（0 处误残留；仅 `branching-and-tasks.md` 保留禁用 `Deferred` 说明） |
| 代码测试与构建 | 纯文档与规范改造，未触碰源码、测试、Migration、CI 与部署脚本 | 按范围跳过（已核实全部改动路径均在 `ci.yml` 的 `paths-ignore` 内） |

## 4. 遗留与已知边界（Follow-ups & Known Boundaries）

后续开启新阶段（如 `v1.6.0`）时，直接从 [docs/tasks/README.md](../../../tasks/README.md) 领取编号 **`010`** 并按开工门禁先确认第 1–2 节；若后续需要推进 **COS 每日定时备份与告警**、**QA 回答卡片联动成员空间真实头像**或大版本规划蓝图，均按新规范单开任务承接。

当前已知边界包括两点：其一，原样迁入 `docs/versions/v1.5.0/tasks/` 的历史任务 `001`–`008` 保留迁移前的旧 YAML 前言与正文表述，不追溯回写；其二，本机 Git 仓库中仍残留已合入或示例旧分支（`feat/007-multi-answer-qa`、`docs/example`、`feat/example`、`fix/example`），留待维护者按需在本地清理。
