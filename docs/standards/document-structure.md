# 文档结构

| 适用版本 | v1.5.0+ |
| --- | --- |
| 状态 | Active |
| 任务 | [009](../versions/v1.5.0/tasks/009-v15-archive-and-prisk-workflow.md) |
| 分支 | `docs/009-v15-archive-and-prisk-workflow` |

## 目录分工

| 路径 | 职责 |
| --- | --- |
| `README.md` / `README.zh-CN.md` / `README.ja.md` | 对外三语项目简介与本地配置指南 |
| `AGENTS.md` | 面向协作与 AI 会话的仓库边界、开工门禁、本地环境保护与检查命令 |
| `docs/README.md` | 中文文档总入口与全景索引 |
| `docs/architecture.md` | 当前系统上下文、生产容器架构、领域模块与数据安全边界 |
| `docs/operations.md` | CI/CD、自动部署、回滚、媒体清理与 COS 备份恢复手册 |
| `docs/standards/` | 文档结构、任务与分支、开发流程规范索引 |
| `docs/tasks/` | 当前活动任务、可选活动阶段蓝图与标准任务模板 `_task-template.md` |
| `docs/adr/` | 长期架构决策记录（20–40 行轻量 ADR）与模板 `_adr-template.md` |
| `docs/versions/` | 已冻结归档的阶段与发布版本（`v1`–`v1.4` 历史目录及 `v1.5.0` 起的三段式目录） |
| `docs/assets/` | 现行架构图、展示截图与图表源文件 |

## 版本目录规范

- 只为已经完成并冻结归档的里程碑建立 `docs/versions/<version>/`。
- 仓库现有归档目录：
  - `docs/versions/v1/`–`docs/versions/v1.4/`：早期历史版本归档，保留原始目录名、文件平铺结构与版本内 `_附件_/`，物理冻结不重编；
  - `docs/versions/v1.5.0/`：自本版本起采用三段式目录命名并统一内设 `tasks/` 子目录、归档 `README.md` 与 `00-baseline-summary.md`，归档家庭成员展示空间（`members`）、智能图片上传与缩略图优化、九宫格修复、多回答 QA 升级及 Task `001`–`009`。
- 阶段里程碑收工归档时，已完成的任务记录（含收工归档任务本身）迁入对应 `docs/versions/<version>/tasks/`；若存在活动阶段蓝图（如 `vX.Y-blueprint.md`），迁入 `docs/versions/<version>/` 根目录。活动工作区 `docs/tasks/` 仅保留当前活动任务、可选活动阶段蓝图、总控 `README.md` 与标准模板 `_task-template.md`。

## 冻结文本与公开边界原则

- 已归档目录中的历史记录保持原貌，不随后续演进回写正文结论（仅允许修复明显失效的相对链接）。
- 当前系统能力以 `docs/architecture.md`、`docs/operations.md`、主干源码、Migration 和自动化测试为准。
- 仓库文档严禁包含真实 `.env`、数据库备份、真实家庭数据、SSH 私钥、签名密钥或任何密码。
