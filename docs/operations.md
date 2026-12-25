# EiheiZone 运维基线手册（v1.5.0）

本文档记录当前生产环境边界、CI/CD 自动发布、回滚、媒体清理与 COS 异地备份恢复步骤。历史故障与部署恢复证据见 [v1.4/008-production-deploy-recovery.md](versions/v1.4/008-production-deploy-recovery.md)。

| 属性 | 当前基线 |
| :--- | :--- |
| 基线版本 | `v1.5.0`（更新日期：2026-12-25） |
| 生产部署路径 | `/opt/eiheizone`（单主机 Docker Compose：PostgreSQL 17 + FastAPI + Next.js + Caddy + 2 Worker） |
| 持久化卷 | `postgres_data`（数据库）、`media_data`（`post_images` 与 `member_images` 及其 `_thumb.webp` 缩略图）、`caddy_data` / `caddy_config` |
| 异地备份状态 | `backup-to-cos.sh` 脚本与隔离恢复演练已验证，但每日 cron 与自动告警**尚未启用**（详见 [002](versions/v1.5.0/tasks/002-basic-disaster-recovery.md)） |

---

## 1. 环境与机密隔离

- 本地开发与自动化测试分别使用独立数据库和虚构数据；生产配置仅存于 VPS 受限文件 `/opt/eiheizone/.env`、`.deploy/` 与 Docker volumes，严禁提交 Git。
- Caddy 为唯一公开入口（`80/443` 含 UDP 443）；PostgreSQL、FastAPI、Next.js 与后台 Worker 仅接入内部 Compose 网络。
- GitHub Secrets 仅保存 SSH 连接参数（`SSH_HOST`、`SSH_PORT`、`SSH_USER`、`SSH_PRIVATE_KEY`、`SSH_KNOWN_HOSTS`），CI/Deploy 不生成或覆写生产 `.env`。

---

## 2. CI 与自动部署

所有 Pull Request 均运行三项 required checks；合入 `main` 后，仅当变更触碰运行时代码、部署脚本或站点静态资源（如 PWA 预览图 `frontend/public/screenshots/login-mobile.png`）时，才触发 `main` CI 与生产自动部署。仅落于 `docs/**`、三语根 README、`AGENTS.md`、`.github/pull_request_template.md` 或 `.github/workflows/**` 的合并自动跳过生产部署。

| Job | 校验内容 |
| :--- | :--- |
| `Backend` | PostgreSQL 17、锁定依赖、Ruff、`alembic -x database=test upgrade head`、pytest |
| `Frontend` | 锁定依赖、ESLint、Vitest、TypeScript、Next.js production build |
| `Deployment artifacts` | 部署脚本 Bash 语法、备份脚本模拟测试、Compose 配置校验、前后端生产镜像构建 |

`main` CI 成功后，Deploy workflow 通过固定 host key SSH 调用 `bash /opt/eiheizone/deploy.sh`：
- 拒绝脏工作区与并发部署（锁文件 `/opt/eiheizone/.deploy/deploy.lock`），仅允许 fast-forward 至 `origin/main`；
- 以完整 commit SHA 标记镜像、执行容器更新（后端启动自动运行 `alembic upgrade head`），并校验容器健康与 `https://eihei.zone/api/v1/health`；
- 成功后记录 `/opt/eiheizone/.deploy/{current,previous}-successful-commit`；失败时输出排查日志至 `/opt/eiheizone/.deploy/failure-*.log`（含生产日志，排查后及时清理）。
- 生产目录跟踪文件须保持干净，运维修复一律先合入 `main` 再经脚本发布。

---

## 3. 发布核验与日常排障

发布合入并部署成功后，依次核验公网健康接口、HTTPS、登录及核心权限与媒体读写，确认全部通过后再创建 Git Tag 与 GitHub Release。常用生产排查命令：

```bash
cd /opt/eiheizone
sudo docker compose ps
sudo docker compose logs --tail=100 backend
sudo docker compose logs --tail=100 frontend
sudo docker compose logs --tail=100 caddy
curl --fail --show-error https://eihei.zone/api/v1/health
```

> 避免用无范围的 `docker compose restart` 掩盖故障；确需重启时明确指定服务，并在重启后复核依赖服务与健康接口。

---

## 4. Migration 与版本回滚

新 Migration 须先在专用测试库验证；涉及破坏性结构变更时需另行制定双阶段发布与备份方案。

```bash
# 回滚至上一稳定提交，或指定 origin/main 历史中的 40 位 commit SHA
bash /opt/eiheizone/rollback.sh
bash /opt/eiheizone/rollback.sh <40-character-commit-sha>
```

- 回滚脚本复用 `/opt/eiheizone/.deploy/deploy.lock` 与目标 SHA 镜像，重新检查 Compose 与公网健康接口；
- **安全闸门**：`rollback.sh` 会比对当前数据库 migration 与目标提交的 migration head，不一致或无法读取时直接中止回滚，且**绝不逆向执行 Alembic 降级或删除 named volumes**；跨 Migration 回滚必须依赖备份与单独恢复方案。

---

## 5. 媒体维护与自动清理

`media_data` 中的图片仅通过 FastAPI 鉴权接口提供，不对外直接暴露目录。删除或替换动态/成员照片时，应用同步清理原图与 `_thumb.webp` 伴生缩略图，失败项记为 `cleanup_pending` 等待重试。

- **自动清理**：`media-cleanup-worker` 默认每 7 天扫描超 24 小时未绑定的 `pending`、`cleanup_pending` 与孤立文件（同时识别 `post_images` 与 `member_images` 及其伴生缩略图，防误删已绑定资源）；清理运行结果写入 `media_cleanup_runs`，失败时经微信通知活跃 Owner。
- **手工检查与清理**（无独立媒体备份前，禁止直接进 volume 批量删文件）：

```bash
cd /opt/eiheizone
sudo docker compose logs --tail=100 media-cleanup-worker
sudo docker compose run --rm --no-deps backend env PYTHONPATH=/app python scripts/cleanup_post_images.py --dry-run --scan-orphans
sudo docker compose run --rm --no-deps backend env PYTHONPATH=/app python scripts/cleanup_post_images.py --scan-orphans --max-items 1000
```

---

## 6. COS 异地备份与灾备恢复（定时调度未启用）

named volume 仅能应对容器重建，无法抵御 VPS 整机或磁盘故障。`backup-to-cos.sh` 采用「短暂停止 backend → 导出 PostgreSQL custom dump 与 `/app/media` → `docker compose up --no-recreate` 立即恢复 backend 并等健康检查 → rclone crypt 客户端加密上传腾讯云 COS 并保留最近 7 份」流程。

> **现状边界**：脚本模拟、虚构文件加解密与一次隔离恢复演练已完成，`--no-recreate` 与单档 `cmp` 校验已合入 `main`；但**生产每日 cron 与失败自动告警尚未启用**，且 COS 与 VPS 同属腾讯云（不覆盖云账号级故障），当前不视为持续运行的灾备服务。启用前请单开新任务并先完成一次手工正式备份验证。

### 6.1 控制台与 rclone 初始化（仅账号持有人操作）

1. 在腾讯云控制台确认按量计费并创建首尔地域（`ap-seoul`）私有标准存储桶，创建仅限该桶及备份前缀权限的 CAM 子用户密钥（禁用主账号密钥）。
2. 在 VPS 配置受限 rclone 凭据（目录 `0700`、文件 `0600`，严禁提交 Git）：`cos` remote（S3 / `TencentCOS` / `ap-seoul` / `cos.ap-seoul.myqcloud.com` / `private` / `no_check_bucket = true`）与 `cos-crypt` remote（指向 `cos:<bucket>/eiheizone-backups`，开启文件名与目录名加密，强密码另存独立密码管理器）：
   ```bash
   sudo install -d -m 700 /etc/rclone
   sudo rclone --config /etc/rclone/rclone.conf config
   sudo chmod 600 /etc/rclone/rclone.conf
   ```
3. 先用虚构文件验证加密上传、下载与内容一致并清理测试对象。

### 6.2 未来启用每日定时任务参考（当前未安装）

确认生产已部署最新脚本并手工以 root 运行一次 `/bin/bash /opt/eiheizone/backup-to-cos.sh` 校验健康与远端归档后，再按需配置 root crontab（韩国时间每日 03:00）并定期检查 `/var/log/eiheizone-backup.log`：

```bash
sudo install -d -m 700 /var/backups/eiheizone
# sudo crontab -e 加入：
# CRON_TZ=Asia/Seoul
# 0 3 * * * /bin/bash /opt/eiheizone/backup-to-cos.sh >> /var/log/eiheizone-backup.log 2>&1
```

上传或校验失败时脚本返回非零并保留 `0700` 本地明文材料以便排查，确认远端安全后应立即删除本地残留。

### 6.3 恢复到新 VPS（隔离演练同样适用）

准备好独立保存的代码仓库、生产 `.env`、rclone 配置与 crypt 密码，**确保目标数据库与 `media_data` 为空，且在恢复完成前不得启动会执行 Migration 的 backend**：

```bash
sudo -i
rclone --config /etc/rclone/rclone.conf copyto \
  'cos-crypt:eiheizone-backups/<backup-file>' /var/tmp/eiheizone-backup.tar.gz
install -d -m 700 /var/tmp/eiheizone-restore
tar -xzf /var/tmp/eiheizone-backup.tar.gz -C /var/tmp/eiheizone-restore
cd /var/tmp/eiheizone-restore && sha256sum -c SHA256SUMS

cd /opt/eiheizone
docker compose up -d --wait db
docker compose exec -T db sh -ec 'pg_restore --no-owner -U "$POSTGRES_USER" -d "$POSTGRES_DB"' \
  < /var/tmp/eiheizone-restore/database.dump
docker compose run --rm --no-deps -T --entrypoint tar backend \
  -xzf - -C /app/media < /var/tmp/eiheizone-restore/media.tar.gz
docker compose up -d --wait
```

恢复后核验 `/api/v1/health`、登录、家庭内容、Post 图片与成员空间图库，演练结束后清理临时卷与 `/var/tmp/eiheizone-restore`。
