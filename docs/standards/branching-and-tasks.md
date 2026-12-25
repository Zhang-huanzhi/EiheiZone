# 任务与分支

| 适用版本 | v1.5.0+ |
| --- | --- |
| 状态 | Active |
| 任务 | [009](../versions/v1.5.0/tasks/009-v15-archive-and-prisk-workflow.md) |
| 分支 | `docs/009-v15-archive-and-prisk-workflow` |

本文件是任务身份、YAML 前言、四节两段式结构、分支命名与里程碑归档规则的唯一来源；`AGENTS.md`、`development-process.md` 与 PR 模板只保留摘要或引用，不重复定义。

## 每个变更都有任务

任何变更，不论规模，都必须有一条任务记录。取消原先按规模豁免小改动任务的例外，确保每项主干变更均可追溯。

同一目标下的后续提交和评审修复继续使用同一条任务、同一条分支，不另取任务编号。

任务编号是跨版本的永久身份：三位数字，全局单调递增，已使用的编号不重编、不复用。版本目录不把编号从 `001` 重新开始。

- **`v1`–`v1.4` 早期历史资产**：保持冻结归档原貌，其版本内旧编号不追溯改写，也不占用全局三位编号序列。
- **`001`–`009`**：已随 `v1.5.0` 里程碑冻结归档，移入 [docs/versions/v1.5.0/tasks/](../versions/v1.5.0/tasks/)（其中 `002` 为历史未竟延期记录，已在 `v1.5.0` 说明中记清遗留边界；`009` 落实收工任务同步冻结新规）。
- **`010` 及后续活动任务**：实时状态与**下一个未使用的任务编号**统一以 [活动任务工作区](../tasks/README.md) 为准。

任务状态只使用 `Proposed`、`In Progress`、`Accepted`。不使用 `Archived` 或 `Deferred` 作为内部状态值；未通过明确验收前保持 `In Progress` 或 `Proposed`。

## 记录形式

任务记录基于标准模板 [`docs/tasks/_task-template.md`](../tasks/_task-template.md) 创建，以 Markdown 文件保存于 `docs/tasks/NNN-short-name.md`。

YAML 元数据写在文件开头的前言里（共 6 项必填字段）：

- `task_id`：三位数字字符串（如 `"010"`）
- `target_version`：目标版本（三段式，如 `"v1.6.0"`）
- `title`：任务标题
- `status`：`Proposed` / `In Progress` / `Accepted`
- `branch`：承载该工作的 Git 分支名
- `date`：创建或最近更新日期（`YYYY-MM-DD`）

正文统一采用**四节两段式结构**（按任务大小弹性伸缩，不凑字数、不罗列全量改动文件清单）：

- **开工前填写（未经确认禁止改代码；已通过 `/plan` 批准或明确跳过的除外）**：
  1. **目标与边界（Goals & Scope）**：简述改前痛点与改后系统行为变化，并列出做什么 / 不做什么（仅记录技术与产品边界，不写日常流程套话）；
  2. **设计与取舍（Design & Trade-offs）**：核心设计、核心契约与不变量（按需）及真取舍理由（若属易被后续会话推翻的跨模块/长期契约拍板，另抽 20–40 行轻量 ADR 放至 `docs/adr/`）；
- **完工后补齐**：
  3. **验证与关键变更（Verification & Key Changes）**：关键模块入口指针（2–5 行）、改动的既有测试与理由（有才写），以及按改动范围执行的真实验证结果；
  4. **遗留与已知边界（Follow-ups & Known Boundaries）**：按主题记录待后续承接事项（不写死后续任务编号，无则略去）以及客观存在的系统或部署边界。

任务编号、文件名前缀、前言中的 `branch` 与 Git 分支必须保持一对一严格一致。

## 分支形式与 Pull Request

分支类型只使用 `feat`、`fix`、`docs`、`refactor`、`chore`、`exp`。

分支命名形式为：

```text
<type>/<三位任务编号>-<短英文名>
```

- 短英文名严格使用全小写英文字母、数字和连字符（kebab-case），严禁大写、下划线、空格、中文或版本号（如 `v1.6`）。
- 示例：`feat/010-qa-member-avatars`、`fix/011-mobile-nav-spacing`、`docs/012-v16-release-archive`。
- 从最新 `main` 切出一条短期分支；合入 `main` 后立即删除本地与远端分支，不再复用。
- Pull Request 标题格式：`<type>(<scope>): <summary> [NNN]`（例如 `docs(workflow): archive v1.5.0 and align prisk workflow [009]`）；正文按 `.github/pull_request_template.md` 填写，链接任务文档并说明范围、数据/部署影响、验证结果与遗留风险。

## 归档规则

- 活动中的任务与可选的活动阶段蓝图（如 `v1.6-blueprint.md`）暂存于 `docs/tasks/`。
- 阶段里程碑或版本收工归档时：
  1. 新建三段式目录 `docs/versions/<version>/` 及子目录 `docs/versions/<version>/tasks/`；
  2. 将对应的已完成任务文件（**包含本次收工归档任务本身**）迁入 `docs/versions/<version>/tasks/`，如有活动阶段蓝图一并迁入 `docs/versions/<version>/` 根目录；
  3. 编写 `docs/versions/<version>/README.md`（含完整任务索引表）与 `00-baseline-summary.md`；
  4. 同步更新 `docs/README.md`、`docs/versions/README.md`、`docs/tasks/README.md`、三语根 `README*.md` 与相关规范入口。
- 归档后该版本物理冻结，不回写新行为；历史冻结目录（`v1`–`v1.4`、`v1.5.0`）保持原貌不改写。
