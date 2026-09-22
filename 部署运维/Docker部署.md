# Docker 部署

## 架构

```
push → GitHub Actions
       ├─ 回归门禁（pytest 73 用例）
       ├─ Buildx 镜像 → 阿里云 ACR
       ├─ rsync 增量同步前端/配置
       └─ SSH 到 ECS → docker compose pull + up -d
```

## 一键部署

```bash
docker compose up -d
```

服务组成：
- `api`：FastAPI（非 root 运行）
- `postgres`：用户/会话/画像
- `redis`：缓存 + 限流 + RediSearch
- `nginx`：静态托管 + 反代 + SSE 关 buffering

## 服务器要求

- 1C1G 可跑（用 Chroma，不要 Milvus）
- 推荐 2G+ 内存
- 端口：80/443 对外，6379/5432 绑 127.0.0.1

## 镜像构建跳过

`Dockerfile` / `requirements.txt` 未变时跳过 Buildx，直接复用 ACR `latest` 标签：
- 纯源码改动：~2-3 分钟
- 依赖变化：8-12 分钟全量构建

## 回滚

```bash
bash scripts/rollback.sh <short_sha>
```

自动切指定镜像并重启。

## 备份

```bash
bash scripts/backup_pg.sh
```

每日 cron 跑，保留 7 天，磁盘水位告警。
