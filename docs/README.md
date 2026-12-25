# EiheiZone 文档中心

本目录保存 EiheiZone 的工程架构、运维手册、开发与协作规范、活动任务、长期架构决策记录以及各阶段冻结归档。源代码、Alembic Migration 与自动化测试以仓库实现为准；真实 `.env`、数据库备份、家庭隐私数据、SSH 私钥与签名材料严禁进入本仓库。

## 快速导航

- **面向日常开发与运维**：
  - [中文根 README](../README.zh-CN.md) · [English README](../README.md) · [日本語 README](../README.ja.md)：项目介绍与本地快速配置
  - [系统架构说明](architecture.md)：当前 `v1.5.0` 系统上下文、生产容器架构、7 个业务模块职责与数据安全边界
  - [运维基线手册](operations.md)：CI/CD、自动部署、回滚、媒体清理与 COS 备份恢复
- **面向协作流程与架构治理**：
  - [工程协作规范](../AGENTS.md)：仓库边界、开工门禁（Hard Stop）、本地环境保护与按范围检查命令
  - [活动任务工作区](tasks/README.md) · [规范索引](standards/README.md) · [任务与分支](standards/branching-and-tasks.md) · [开发流程](standards/development-process.md)
  - [架构决策记录（ADR）](adr/README.md)：跨模块长期契约拍板索引与轻量模板

## 版本冻结归档

- `v1.5.0`：家庭成员展示空间（`members`）、智能多格式上传与 299 张并发导入、480px 伴生缩略图与流式图库、近况动态九宫格修复、1:N 多回答主题 QA 与代问代答，以及对齐 Prisk 的任务工作流与轻量 ADR 升级，归档于 [versions/v1.5.0/](versions/v1.5.0/README.md)。
- `v1.4`：微信通知、Post 评论、图片编辑清理、部署恢复，归档于 [versions/v1.4/](versions/v1.4/README.md)。
- `v1.3`：图片预览、加载反馈、慢请求监控、HTTP/3 验证，归档于 [versions/v1.3/](versions/v1.3/README.md)。
- `v1.2`：性能基线、公网诊断、纯文档变更跳过部署，归档于 [versions/v1.2/](versions/v1.2/README.md)。
- `v1.1`：Post 多图、Family 发帖、QA 时间、SSH 自动部署，归档于 [versions/v1.1/](versions/v1.1/README.md)。
- `v1.0`：初始版本需求、设计、计划、测试与发布材料，归档于 [versions/v1/](versions/v1/README.md)。

完整版本索引与冻结规则见 [versions/README.md](versions/README.md)。

## 文档分层

| 路径 | 职责 | 生命周期 |
| --- | --- | --- |
| `architecture.md` | 当前 `v1.5.0` 工程实现架构、权限模型与数据契约 | 随实现更新 |
| `operations.md` | CI/CD、自动部署、回滚与运维恢复手册 | 持续更新 |
| `standards/` | 文档结构、任务与分支、开发流程规范 | 持续更新 |
| `tasks/` | 当前活动任务、可选活动阶段蓝图与四节两段式模板 | 活动 |
| `adr/` | 20–40 行轻量长期架构决策记录 | 按需新增 |
| `versions/` | 各里程碑冻结归档（`v1`–`v1.4`、`v1.5.0`） | Frozen |
| `assets/` | 现行架构图、工作台截图与图表源文件 | 随文档维护 |

## 公开边界

文档不得加入真实 `.env`、数据库备份、家庭数据、SSH 私钥、`signing.keystore`、`signing-key-info.txt`、完整 Android 签名 ZIP 或任何密码。APK/AAB 如需分发，应通过独立受控渠道提供，不与公开源代码和文档混放。
