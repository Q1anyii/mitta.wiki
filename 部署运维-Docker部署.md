# Docker 部署

## 架构

```
push → GitHub Actions
       ├─ 回归门禁（agent-regression.yml，pytest 73 用例）
       ├─ Buildx 镜像 → 阿里云 ACR（或复用 latest）
       ├─ rsync 增量同步前端/配置/知识库
       ├─ 蓝绿入库：embedding 入新 collection FAQ_KB_<sha> → 切 collection
       └─ SSH 到 ECS → docker compose pull + up -d → 健康检查 ×24（失败回滚）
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

缓存导出提速（2026-09-28）：`cache-to` 加 zstd level 3 压缩；依赖未变时跳过缓存导出（代码层 ~15MB 无缓存收益，依赖层 2-3GB 数月才变一次），纯代码改动 export 105s → 0s。

镜像瘦身 414MB（2026-09-28）：消除 `chown -R` 层——Docker overlay 下 chown 触发 copy-up 整树复制，uv 工具链（~400MB）存两份。改 `useradd` 提前 + uv 工具以 appuser 安装 + `COPY --chown`，chown 层彻底消除，运行行为不变。

磁盘清理 + 自动回滚（2026-09-28）：频繁部署时旧镜像都在 24h 内、原 `until=24h` 过滤器清不掉 → 磁盘满 → chromadb 写盘失败 → 健康检查 24 连败 CI 红。改 pull **前** `docker image prune -af` + `docker builder prune -af` 全量清理；pull 前把当前 latest 打 `rollback_<时间戳>` tag，健康检查 24 连败自动回滚到备份版本。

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
