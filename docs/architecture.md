# EiheiZone 架构说明（v1.5.0）

本文档描述 EiheiZone `v1.5.0` 的当前系统架构、容器拓扑、前后端代码分层与核心契约。运维部署与恢复细节见 [运维基线手册](operations.md)，历史阶段记录见 [版本索引](versions/README.md)；若文档与代码存在差异，以仓库源码、Alembic Migration 和 Compose 配置为准。

| 属性 | 当前基线 |
| :--- | :--- |
| 基线版本 | `v1.5.0`（更新日期：2026-12-25） |
| 后端技术栈 | Python 3.14、FastAPI（`/api/v1`）、SQLAlchemy、Alembic、PostgreSQL 17、Pillow |
| 前端技术栈 | Next.js 16（App Router）、React 19、TypeScript、Tailwind CSS |
| 业务模块 / Worker | 7 个业务模块（`auth` / `posts` / `members` / `qas` / `expenditures` / `notifications` / `dashboard`）+ 2 个独立后台 Worker |
| 数据库 Migration Head | `b2c3d4e5f6a7`（详见 [v1.5.0 基线摘要](versions/v1.5.0/00-baseline-summary.md)） |

---

## 1. 角色权限与访问边界

| 身份 | 前端路由区 | 可读范围 | 可写与管理能力 |
| :--- | :--- | :--- | :--- |
| **Public** | `/`、`/posts/**` | 仅限公开 Post 及公开图片 | 无写权限；不可访问家庭动态、成员空间、问答、支出或评论 |
| **Family** | `/family/**` | 全部授权家庭内容与全部活跃成员空间 | 发布文字/图文 Post 与评论、维护本人成员空间与图库、发起家庭问答并参与作答、配置本人微信通知 |
| **Owner** | `/owner/**` | 与 Family 一致，另含站长管理视图 | 拥有全部 Family 能力；可管理任意 Post、评论、问答主题与回答、重大支出，并可代任意家庭成员维护空间资料与老照片 |

所有角色共用同一站点 Origin。前端路由区只负责界面呈现与操作上下文保留；真正的身份认证、资源可见性、CSRF 校验与写入授权均在 FastAPI Router、Service 与 Repository 查询层纵深约束。

---

## 2. 生产容器拓扑与请求链路

```text
浏览器 / PWA（Public · Family · Owner）
  → Caddy（80 / 443 TCP+UDP，HTTPS / HTTP2 / HTTP3 终结与反向代理）
     ├─ 页面请求 ──→ Next.js App Router（frontend:3000，SSR / Server Loader / 交互）
     │                  └─ 服务端 API 调用 ──→ FastAPI（backend:8000）
     └─ /api/* ────→ FastAPI（backend:8000，认证、授权、业务事务与媒体鉴权）
                        ├─ PostgreSQL 17（db:5432，postgres_data 卷）
                        └─ 本地加密/转码媒体（media_data 卷，WebP 原图与缩略图）

独立后台 Worker（复用 backend 镜像，仅内网访问 db / media_data）：
  ├─ notification-worker  ──→ 轮询通知 Outbox，调用微信通道并执行退避重试
  └─ media-cleanup-worker ──→ 定期清理过期 pending、cleanup_pending 与孤立媒体文件
```

![EiheiZone 生产容器架构](assets/architecture-v1.5.svg)

> 图表源文件：[PlantUML](assets/architecture-v1.5.puml) · [SVG 矢量图](assets/architecture-v1.5.svg)。

### 容器服务与持久化分工

| 服务 / 卷 | 镜像或类型 | 核心职责 | 挂载与暴露 |
| :--- | :--- | :--- | :--- |
| `caddy` | `caddy:2-alpine` | 唯一公开入口；负责 TLS 证书、HTTP/2/3 与路由转发 | 暴露 `80/443`（含 UDP 443）；挂载 `caddy_data`、`caddy_config`、`Caddyfile` |
| `frontend` | `eiheizone-frontend` | Next.js App Router 页面渲染、表单与客户端交互 | 仅内网 `3000`；通过 `BACKEND_API_ORIGIN` 访问 `backend` |
| `backend` | `eiheizone-backend` | 启动先跑 `alembic upgrade head`，提供 `/api/v1` 接口与媒体鉴权读取 | 仅内网 `8000`；挂载 `media_data:/app/media` |
| `notification-worker` | `eiheizone-backend` | 轮询微信 Outbox，执行幂等发送、退避重试与失败落库 | 仅内网连接 `db` |
| `media-cleanup-worker` | `eiheizone-backend` | 清理超期 `pending`、`cleanup_pending` 与孤立文件（覆及 `post_images` 与 `member_images`） | 仅内网连接 `db`；挂载 `media_data:/app/media` |
| `db` | `postgres:17-alpine` | 持久化业务数据、Session、通知 Outbox 与清理运行记录 | 仅内网 `5432`；挂载 `postgres_data` |

---

## 3. 代码分层与目录结构

### 3.1 后端分层（FastAPI）

业务模块统一遵循 **`Router → Service → Repository`** 单向分层：Router 负责 HTTP 参数绑定、身份依赖与 CSRF 入口校验；Service 收敛授权判断、业务规则与事务边界；Repository 仅处理 SQLAlchemy 查询与持久化。

```text
backend/app/
├─ main.py / api.py          FastAPI 应用入口与 /api/v1 路由汇总
├─ core/                     config、security（Session/CSRF）、errors、pagination、request_id、request_metrics
├─ db/                       SQLAlchemy Base、SessionLocal 与模型注册
└─ modules/
   ├─ auth/                  用户、Session、登录登出与 CSRF 令牌签发
   ├─ posts/                 动态发布编辑、PostImage 上传与清理（image_service / cleanup_worker）、扁平评论
   ├─ members/               成员空间档案、5 套主题色、相册与图库照片、MemberImage 双规格缩略图（image_service）
   ├─ qas/                   1:N 家庭主题问答、多回答卡片流（qa_answers）与代问/代回答标号
   ├─ expenditures/          Owner 管理的重大支出记录与币种处理
   ├─ notifications/         微信测试号绑定、Outbox 队列、投递 Worker（worker.py）与通知设置
   └─ dashboard/             登录后首页聚合统计视图
```

### 3.2 前端分层（Next.js App Router）

`Family` 与 `Owner` 共享领域组件，但通过独立路由前缀保留各自的导航上下文与表单提交跳转目标。

```text
frontend/src/
├─ app/
│  ├─ (public)/              公开首页与公开动态（/、/posts/[postId]）
│  ├─ login/                 统一登录入口
│  ├─ family/                家庭成员工作区（posts / members / qas / expenditures / settings/notifications）
│  └─ owner/                 站长管理工作区（覆盖全部 family 路由，额外含编辑/新建支出与代管理入口）
├─ features/                 按领域拆分的 API 客户端、类型、Server Loader、表单与展示组件（auth / posts / members / qas / expenditures / notifications / dashboard / system-status）
├─ components/               跨领域 UI 基础件（ui / navigation / feedback）
└─ lib/                      全站通用图片预压缩与并发上传（image-upload.ts）、API 请求封装与工具函数
```

---

## 4. 核心领域机制与数据契约

### 4.1 媒体上传、双规格缩略图与清理闭环

所有图片均经客户端预压缩与服务端二次校验后转码为 WebP（自动剥离 EXIF 原始隐私元数据；单张原图放宽至 20 MB / 16384px / 75MP，兼容 `JPEG`/`MPO`/`PNG`/`WEBP`/`AVIF`/`GIF`/`BMP`/`TIFF`，并通过文件头识别伪装后缀的苹果 HEIC 返回中文转换引导）。

| 维度 | 近况动态图片（`post_images`） | 成员空间图片（`member_images`） |
| :--- | :--- | :--- |
| **数量与上传方式** | 每条动态最多 **9 张**，标准九宫格布局（1 列 / 2 列 / 3 列自适应） | 图库单次最多 **299 张**，4 路并发导入与实时进度反馈 |
| **规格与处理** | 最大边 2048px WebP | 自动 EXIF 方向矫正 + 最大边 2048px 原图 + **480px `_thumb.webp` 伴生缩略图**（零 Migration，老图按需派生） |
| **可见性与读取** | 公开动态支持匿名读取；家庭动态须登录鉴权 | 仅已登录 `Family` / `Owner` 可读（`?variant=thumb` 读取缩略图，未登录返回 404） |
| **清理闭环** | 替换或删除时同步清理物理文件；失败转 `cleanup_pending` 由 `media-cleanup-worker` 重试 | 删除同步清理原图与 `_thumb.webp`；`known_keys` 纳入 `media-cleanup-worker` 防止误删 |

### 4.2 成员空间与 1:N 多回答问答

- **成员展示空间（`members`）**：与活跃用户 `1:1` 绑定（`member_profiles.user_id`），支持空间独立昵称、自由签名、5 套强调色、扁平瀑布流图库（预设 `aspectRatio` 骨架占位与首屏 24 张流式加载）以及 Lightbox 行内二次确认删除；Owner 可代长辈维护档案与老照片。
- **家庭主题问答（`qas`）**：采用主表 `qas` + 从表 `qa_answers` 的 `1:N` 结构，支持 Family 与 Owner 平权发起提问和追加多条回答，并通过 `is_proxy` 标示「代问」与「代回答」。

### 4.3 微信通知与 Outbox 投递

- **绑定安全**：微信绑定码短期有效、一次性消费且数据库仅存哈希；已绑定用户禁止重复生成绑定码。
- **异步可靠投递**：动态、评论与问答事件在业务事务内写入通知 Outbox（按唯一约束去重），由 `notification-worker` 异步消费、按退避策略重试并记录失败原因，避免阻塞主请求。

### 4.4 HTTP API 分域总览（`/api/v1`）

| 路由前缀 | 对应模块 | 核心能力 |
| :--- | :--- | :--- |
| `/api/v1/auth` | `auth` | CSRF 获取、登录、当前用户查询、登出 |
| `/api/v1/public/posts`、`/api/v1/posts` | `posts` | 公开与家庭动态 CRUD、图片上传与关联、扁平评论管理 |
| `/api/v1/members`、`/api/v1/media/member-images` | `members` | 成员名录与空间详情、档案更新、批量照片与相册管理、原图/缩略图鉴权读取 |
| `/api/v1/qas` | `qas` | 主题提问、删除、`1:N` 回答增删改与代问/代回答标记 |
| `/api/v1/expenditures` | `expenditures` | 重大支出分页查阅与 Owner 增删改 |
| `/api/v1/notifications`、`/api/v1/wechat` | `notifications` | 微信绑定状态查询、绑定码生成、解绑与回调处理 |
| `/api/v1/dashboard` | `dashboard` | 登录后工作台聚合摘要 |

---

## 5. 安全、时间与可观测边界

| 维度 | 强制边界 |
| :--- | :--- |
| **会话认证** | Session 持久化存储于 PostgreSQL；浏览器侧使用 `HttpOnly`、`Secure`、`SameSite` Cookie |
| **CSRF 防护** | 所有写操作（`POST` / `PUT` / `PATCH` / `DELETE`）强制校验绑定当前会话的签名 Double Submit CSRF Token |
| **权限纵深** | 权限规则在 Router、Service 与 Repository 查询条件层重复约束，绝不依赖隐藏前端入口 |
| **时间与数值** | 数据库统一存储 UTC，前端按 `Asia/Shanghai` 展示；金额使用精确十进制（`Decimal`），主键统一使用 UUID |
| **隐私与仓库安全** | 上传图片重编码剥离原始元数据；生产 `.env`、真实家庭数据、数据库导出、私钥与签名材料严禁进入 Git |
| **可观测与日志** | 记录慢请求阈值、全链路 `request_id` 与脱敏异常日志，日志不输出凭据或完整家庭隐私内容 |

---

## 6. 交付、回滚与灾备边界

- **CI 与自动部署**：Pull Request 须通过 `Backend`、`Frontend`、`Deployment artifacts` 三项检查；合入 `main` 后仅运行时代码、部署脚本或站点静态资源变更触发自动部署，纯文档与规范路径由 `ci.yml` 自动跳过部署。
- **部署与回滚约束**：`deploy.sh` 拒绝脏工作区与非 fast-forward 更新，使用完整 commit SHA 标记镜像并自动核验健康接口；失败时保存工作树、Compose、Migration 与容器日志。`rollback.sh` 仅回退到 Migration 兼容的历史提交，不逆向执行 Alembic 降级，也不删除持久化卷。
- **异地备份现状**：`backup-to-cos.sh` 加密备份脚本与隔离恢复演练已完成验证，但生产服务器每日 cron 定时调度与失败自动告警尚未启用，当前不视为持续运行的自动灾备服务（详见 [002](versions/v1.5.0/tasks/002-basic-disaster-recovery.md)）。
