# EiheiZone v1.5.0 版本基线与冻结归档

| 项目 | 内容 |
| --- | --- |
| 版本 | `v1.5.0` |
| 阶段定位 | 家庭成员展示空间（`members`）、智能图片上传与双规格缩略图优化、动态九宫格修复、多回答主题问答（QA）升级、文档与 Prisk 协作工作流重构 |
| 状态 | Frozen / Release Closure |
| 数据库基线 | Alembic head `b2c3d4e5f6a7`（本阶段新增 `a7c8d9e0f1b2`、`b2c3d4e5f6a7`） |
| 归档任务 | Task `001`–`009`（含 `002` 历史延期记录与本次收工归档任务 `009` 自身），归档于 [tasks/](tasks/) |

本目录冻结归档 EiheiZone `v1.5.0` 阶段的全部功能交付、缺陷修复、文档治理与工作流重构记录。自 `v1.5.0` 起，版本目录采用三段式命名并内设 `tasks/` 子目录，收工归档任务记录本身在收工分支中一并迁入同步冻结；冻结后不回写新行为，后续任务在 [docs/tasks/](../../tasks/README.md) 中新建（下一个编号 **`010`**）。

---

## 一、 版本核心成果

1. **文档治理与工程协作升级（Task `001`、`003`、`009`）**：
   - 收口 `v1.4` 历史交付并清理旧 `iterations/` 结构，扩展 `ci.yml` 的 `paths-ignore` 使纯文档与规范变更合入 `main` 后不触发生产部署；
   - 对齐 Prisk-System 协作实践，重构 [AGENTS.md](../../../AGENTS.md)（确立开工门禁 Hard Stop、全变更建任务、按范围检查与本机环境保护融合）、升级四节两段式任务模板（[_task-template.md](../../tasks/_task-template.md)）、建立活动任务总控页（[docs/tasks/README.md](../../tasks/README.md)）与轻量 ADR 目录（[docs/adr/README.md](../../adr/README.md)）。
2. **家庭成员展示空间模块（Task `004`）**：
   - 新增 `members` 领域模块与 Alembic Migration `a7c8d9e0f1b2`（`member_images`、`member_profiles`、`member_albums`、`member_photos`）；
   - 实现成员目录全景卡片、个人主页双列/多列瀑布流、5 套强调色、独立空间昵称与自由签名、全屏 Lightbox 行内二次确认删除，并将 `member_images` 接入 `media-cleanup-worker` 孤立媒体防误删集合。
3. **智能图片上传与大批量并发导入（Task `005`）**：
   - 成员图库支持单次最多 299 张 4 路并发上传与实时进度反馈；
   - 单张原图接收放宽至 20 MB / 16384px / 75MP 并自动等比缩放到 2048px WebP，兼容 `MPO`、`AVIF`、`GIF`、`BMP`、`TIFF` 及 `.jpge`/`.jfif`，新增苹果 HEIC 魔数识别与中文转换引导。
4. **家庭成员图库双规格缩略图与流式加载（Task `006`）**：
   - 零数据库迁移实现 480px WebP 伴生缩略图（`_thumb.webp`），支持新图同步生成、老图按需派生及物理删除联动清理；
   - 前端落地 `aspectRatio` 骨架占位、首屏 24 张流式增量加载与 Lightbox 缩略图过渡。
5. **近况动态九宫格修复与 9 图硬上限（Task `007`）**：
   - 修复 3 张动态图错误排为 2 列的问题（1 张 1 列、2/4 张 2 列、3/5–9 张 3 列），增加 `slice(0, 9)` 渲染防御、表单达上限自动禁用与中文化报错提示。
6. **家庭问答升级为 1:N 多回答主题与代问代答（Task `008`）**：
   - 新增 Alembic Migration `b2c3d4e5f6a7`（建 `qa_answers` 从表、`qas.is_proxy` 字段，无损迁移存量单回答数据）；
   - 解除仅 Owner 可作答限制，实现 Family 与 Owner 平权提问/作答、多条回答卡片流与 `[代问]` / `[代回答]` 标号。

---

## 二、 特别说明：Task `002`（COS 防灾）历史遗留边界

Task `002`（[002-basic-disaster-recovery.md](tasks/002-basic-disaster-recovery.md)，原 `v1.4 / 006` 延期项）随 `v1.5.0` 一并封箱归档，**不作为本版本已持续运行的备份能力声明**：
- **已完成事实**：`backup-to-cos.sh` 的 `--no-recreate` 与 `cmp` 校验修复已随 `#27` 合入 `main`；脚本模拟测试、COS 虚构文件加解密与一次隔离环境真实恢复演练均已完成。
- **未完成边界**：生产服务器每日 cron 尚未安装，无自动失败告警，未完成持续运行验收。
- **后续推进方式**：新工作流取消 `Deferred` 状态；后续需要正式启用每日 COS 定时备份与告警时，在 `docs/tasks/` 按最新编号单开新任务与新分支承接。

---

## 三、 归档任务索引（Task `001`–`009`）

| 任务 | 标题 | 原分支 | 状态 | 说明 |
| :---: | :--- | :--- | :---: | :--- |
| 001 | [文档标准化与 v1.4 收口](tasks/001-documentation-standardization.md) | `null`（原分支已合并删除） | Accepted | v1.4 收口与纯文档跳过部署 |
| 002 | [COS 基础数据防灾（原 V1.4 / 006）](tasks/002-basic-disaster-recovery.md) | `null`（原分支已删除） | Deferred（历史状态，随本版归档） | 仅完成脚本与演练，未装 cron 与告警 |
| 003 | [文档体系与分支规范重构](tasks/003-doc-governance.md) | `refactor/003-doc-governance` | Accepted | 移除 `iterations/`，统一 `tasks/` 与 `standards/` |
| 004 | [家庭成员展示空间（members）模块](tasks/004-member-spaces.md) | `feat/004-member-spaces` | Accepted | 新增 `members` 模块与 Migration `a7c8d9e0f1b2` |
| 005 | [图片上传自适应缩放、多格式兼容与友好中文反馈优化](tasks/005-smart-image-upload.md) | `fix/005-smart-image-upload` | Accepted | 299 张并发、多格式兼容与 HEIC 引导 |
| 006 | [家庭成员图库加载性能优化](tasks/006-gallery-perf-thumbnails.md) | `feat/006-gallery-perf-thumbnails` | Accepted | 480px 伴生缩略图、骨架占位与流式加载 |
| 007 | [限制近况动态图片上限为9张并修复九宫格显示](tasks/007-post-image-limit.md) | `fix/007-post-image-limit` | Accepted | 九宫格列数修复与 9 图硬拦截 |
| 008 | [家庭问答（QA）升级为多回答主题讨论与代问代答](tasks/008-multi-answer-qa.md) | `feat/007-multi-answer-qa`（历史命名保留） | Accepted | 多回答卡片流、平权作答与 Migration `b2c3d4e5f6a7` |
| 009 | [v1.5.0 阶段冻结归档与 Prisk 工程协作及任务工作流迁移](tasks/009-v15-archive-and-prisk-workflow.md) | `docs/009-v15-archive-and-prisk-workflow` | Accepted | 本版本封箱收工与工作流全面重构 |

核心基线指标与遗留边界摘要见 [v1.5.0 基线摘要](00-baseline-summary.md)。
