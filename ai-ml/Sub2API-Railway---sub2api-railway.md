# Deploy Sub2API Railway on Railway

Self-host Sub2API on Railway with PostgreSQL, Redis, and a data volume.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sub2api-railway)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sub2api-railway?utm_medium=integration&utm_source=template&utm_campaign=generic)

在 Railway 上部署 Sub2API AI API Gateway，包含应用服务、PostgreSQL、Redis 和持久化
运行数据。模板使用
[`wsbjj/sub2api_railway`](https://github.com/wsbjj/sub2api_railway) 的
`codex/railway-deploy` 分支。

模板创建一个三服务项目：

- `Sub2API`：从仓库 Dockerfile 构建的 API Gateway 与 Web 管理界面。
- `Postgres`：保存用户、订阅、账号、额度和请求记录。
- `Redis`：提供缓存、会话和异步任务支持。

Sub2API 服务通过 `/health` 健康检查，应用数据持久化到 `/app/data`。PostgreSQL 和
Redis 各自使用 Railway Volume，重新部署应用时数据库不会丢失。

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Sub2API | [wsbjj/sub2api_railway](https://github.com/wsbjj/sub2api_railway) (branch: codex/railway-deploy) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2.1` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | Sub2API | Asia/Shanghai | Container timezone. |
| `DATA_DIR` | Sub2API | /app/data | Persistent application data directory. |
| `REDIS_DB` | Sub2API | 0 | Redis database index. |
| `AUTO_SETUP` | Sub2API | true | Run first-start setup and database migrations automatically. |
| `JWT_SECRET` | Sub2API | (secret) | Random secret of at least 32 bytes for signing sessions. |
| `REDIS_HOST` | Sub2API | - | Redis hostname from the Redis service. |
| `REDIS_PORT` | Sub2API | - | Redis port from the Redis service. |
| `ADMIN_EMAIL` | Sub2API | - | Administrator email used by the first-start setup. |
| `SERVER_HOST` | Sub2API | 0.0.0.0 | Address Sub2API listens on inside the container. |
| `SERVER_MODE` | Sub2API | release | Run Sub2API in production mode. |
| `DATABASE_HOST` | Sub2API | - | PostgreSQL hostname from the Postgres service. |
| `DATABASE_PORT` | Sub2API | - | PostgreSQL port from the Postgres service. |
| `DATABASE_USER` | Sub2API | (secret) | PostgreSQL username from the Postgres service. |
| `ADMIN_PASSWORD` | Sub2API | (secret) | Administrator password used by the first-start setup. |
| `REDIS_PASSWORD` | Sub2API | (secret) | Redis password from the Redis service. |
| `DATABASE_DBNAME` | Sub2API | - | PostgreSQL database name from the Postgres service. |
| `DATABASE_SSLMODE` | Sub2API | disable | PostgreSQL SSL mode for private-network connections. |
| `REDIS_ENABLE_TLS` | Sub2API | false | Enable TLS for the private Redis connection. |
| `DATABASE_PASSWORD` | Sub2API | (secret) | PostgreSQL password from the Postgres service. |
| `TOTP_ENCRYPTION_KEY` | Sub2API | - | Random 32-byte key used to encrypt TOTP secrets. |
| `SERVER_TRUSTED_PROXIES` | Sub2API | 100.0.0.0/8,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,127.0.0.0/8,fc00::/7,fe80::/10,::1/128 | Trusted private-network proxies used by Railway. |
| `SECURITY_TRUST_FORWARDED_IP_FOR_API_KEY_ACL` | Sub2API | (secret) | Use the client IP supplied by the trusted Railway edge proxy. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `REDISHOST` | Redis | - | Redis connection setting REDISHOST. |
| `REDISPORT` | Redis | 6379 | Redis connection setting REDISPORT. |
| `REDISUSER` | Redis | default | Redis connection setting REDISUSER. |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Redis connection setting REDISPASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis connection setting REDIS_PASSWORD. |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Go, Vue, TypeScript, Shell, PLpgSQL, JavaScript, CSS, Dockerfile, Python, Makefile, HTML, Go Template

[View on Railway →](https://railway.com/deploy/sub2api-railway)
