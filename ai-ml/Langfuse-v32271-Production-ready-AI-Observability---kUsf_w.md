# Deploy Langfuse v3.227.1 (Production ready AI Observability) on Railway

Open-source LLM platform for prompt management, tracing, evals & metrics

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kUsf_w)

## About

Self-host Langfuse for LLM tracing and observability, with application and worker images aligned to v3.227.1.

This template includes Langfuse Web, Langfuse Worker, PostgreSQL, ClickHouse, authenticated Redis and persistent SeaweedFS S3 storage. The storage service retains the legacy name `minio` to preserve template references.

Wait for initial database migrations and the `/api/public/health` readiness check, then open the generated web domain and create your account and project. Encryption keys, storage credentials, database passwords and session secrets are generated per installation. Web and worker use consistent encryption/salt references. This listing remains on the v3 line and does not migrate to v4.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| clickhouse | `clickhouse/clickhouse-server:25.11` | Database |
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16.11@sha256:8232654ab4c78ad4608d3d684f4023fdd720559261a2a168eba9dd27bc35199e` | Database |
| redis | `bitnami/redis@sha256:4a21b8e5da36576f6248c919b54cca4ed4eb562f0c41de39eaacc4990ab968b4` | Database |
| langfuse-web | `langfuse/langfuse:3.227.1@sha256:314f4d79d6761299e4299dc646943f01bfabbc1daff286ab818245549aa5e9d6` | Web service |
| minio | `chrislusf/seaweedfs@sha256:f7a49e3f3972ebed5be2ed4befa4a0c68eb7bdddba6e692d42729ceb545134b8` | Web service |
| langfuse-worker | `langfuse/langfuse-worker:3.227.1@sha256:02c87eda9a9c6be5b3bf9a78041db86f06bad568d9dd434be3b3c1159f8d0579` | Worker |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | clickhouse | 8123 |
| `PUBLIC_PORT` | clickhouse | 443 |
| `CLICKHOUSE_DB` | clickhouse | default |
| `INTERNAL_PORT` | clickhouse | 9000 |
| `CLICKHOUSE_USER` | clickhouse | (secret) |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) |
| `POSTGRES_DB` | postgres | railway |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `REDISPORT` | redis | 6379 |
| `REDISUSER` | redis | default |
| `REDISPASSWORD` | redis | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `REDIS_RDB_POLICY` | redis | 3600#1 300#100 60#10000 |
| `REDIS_AOF_ENABLED` | redis | no |
| `PORT` | langfuse-web | 3000 |
| `HOSTNAME` | langfuse-web | 0.0.0.0 |
| `CLICKHOUSE_USER` | langfuse-web | (secret) |
| `NEXTAUTH_SECRET` | langfuse-web | (secret) |
| `CLICKHOUSE_PASSWORD` | langfuse-web | (secret) |
| `CLICKHOUSE_CLUSTER_ENABLED` | langfuse-web | false |
| `LANGFUSE_S3_EVENT_UPLOAD_BUCKET` | langfuse-web | langfuse |
| `LANGFUSE_S3_EVENT_UPLOAD_PREFIX` | langfuse-web | events/ |
| `LANGFUSE_S3_EVENT_UPLOAD_REGION` | langfuse-web | us-east-1 |
| `LANGFUSE_S3_MEDIA_UPLOAD_BUCKET` | langfuse-web | langfuse |
| `LANGFUSE_S3_MEDIA_UPLOAD_PREFIX` | langfuse-web | media/ |
| `LANGFUSE_S3_MEDIA_UPLOAD_REGION` | langfuse-web | us-east-1 |
| `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE` | langfuse-web | true |
| `LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE` | langfuse-web | true |
| `LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY` | langfuse-web | (secret) |
| `LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY` | langfuse-web | (secret) |
| `S3_BUCKET` | minio | langfuse |
| `MINIO_ROOT_USER` | minio | (secret) |
| `MINIO_PRIVATE_PORT` | minio | 9000 |
| `MINIO_ROOT_PASSWORD` | minio | (secret) |
| `AWS_SECRET_ACCESS_KEY` | minio | (secret) |
| `CLICKHOUSE_USER` | langfuse-worker | (secret) |
| `CLICKHOUSE_PASSWORD` | langfuse-worker | (secret) |
| `CLICKHOUSE_CLUSTER_ENABLED` | langfuse-worker | false |
| `LANGFUSE_S3_EVENT_UPLOAD_BUCKET` | langfuse-worker | langfuse |
| `LANGFUSE_S3_EVENT_UPLOAD_PREFIX` | langfuse-worker | events/ |
| `LANGFUSE_S3_EVENT_UPLOAD_REGION` | langfuse-worker | us-east-1 |
| `LANGFUSE_S3_MEDIA_UPLOAD_BUCKET` | langfuse-worker | langfuse |
| `LANGFUSE_S3_MEDIA_UPLOAD_PREFIX` | langfuse-worker | media/ |
| `LANGFUSE_S3_MEDIA_UPLOAD_REGION` | langfuse-worker | us-east-1 |
| `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE` | langfuse-worker | true |
| `LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE` | langfuse-worker | true |
| `LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY` | langfuse-worker | (secret) |
| `LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY` | langfuse-worker | (secret) |

## Configuration

- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'mkdir -p /bitnami/redis/data && exec /opt/bitnami/redis/bin/redis-server --bind :: 0.0.0.0 --requirepass "$REDIS_PASSWORD" --dir /bitnami/redis/data --appendonly yes'`
- **Volume:** `/bitnami`
- **Healthcheck:** `/api/public/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/usr/bin/weed mini -dir=/data -ip=127.0.0.1 -ip.bind=0.0.0.0 -s3.port=9000 -master.telemetry=false -s3.port.iceberg=0 -s3.port.lance=0`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/kUsf_w)
