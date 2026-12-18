# Deploy Langfuse v4.101.0 (Production ready AI Observability) on Railway

Open-source LLM platform for prompt management, tracing, evals & metrics

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langfuse-v410-production-ready-ai-observ)

## About

Self-host Langfuse for LLM tracing and observability, with application and worker images aligned to v4.101.0.

This template includes Langfuse Web, Langfuse Worker, PostgreSQL, ClickHouse, authenticated Redis and persistent SeaweedFS S3 storage. The storage service retains the legacy name `minio` to preserve template references.

Wait for initial database migrations and the `/api/public/health` readiness check, then open the generated web domain and create your account and project. Encryption keys, storage credentials, database passwords and session secrets are generated per installation. Web and worker use consistent encryption/salt references. This listing uses v4 `events_only` mode: use current SDKs or OpenTelemetry at `/api/public/otel/v1/traces`. The legacy trace-ingestion endpoint is intentionally unavailable in this mode.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `redis:8.2.1` | Database |
| langfuse-worker | `langfuse/langfuse-worker:4.101.0@sha256:870d9eda1a14f7667a13c2078a966a5968e932ac156f23651737d488a7729a85` | Worker |
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16.11@sha256:35a7c036da87dbcd4741dfaed4252020417c3f05ea4c45b2d7ee5d375630f21d` | Database |
| clickhouse | `clickhouse/clickhouse-server:26.4` | Database |
| minio | `chrislusf/seaweedfs@sha256:f7a49e3f3972ebed5be2ed4befa4a0c68eb7bdddba6e692d42729ceb545134b8` | Web service |
| langfuse-web | `langfuse/langfuse:4.101.0@sha256:4992628a2ba61e49224819c66a7de2aac7a0c7255ee51e1023ee492480ca0a47` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDISPORT` | redis | 6379 |
| `REDISUSER` | redis | default |
| `REDISPASSWORD` | redis | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `REDIS_RDB_POLICY` | redis | 3600#1 300#100 60#10000 |
| `REDIS_AOF_ENABLED` | redis | no |
| `CLICKHOUSE_USER` | langfuse-worker | (secret) |
| `CLICKHOUSE_PASSWORD` | langfuse-worker | (secret) |
| `CLICKHOUSE_CLUSTER_ENABLED` | langfuse-worker | false |
| `LANGFUSE_S3_EVENT_UPLOAD_BUCKET` | langfuse-worker | langfuse |
| `LANGFUSE_S3_EVENT_UPLOAD_PREFIX` | langfuse-worker | events/ |
| `LANGFUSE_S3_EVENT_UPLOAD_REGION` | langfuse-worker | us-east-1 |
| `LANGFUSE_S3_MEDIA_UPLOAD_BUCKET` | langfuse-worker | langfuse |
| `LANGFUSE_S3_MEDIA_UPLOAD_PREFIX` | langfuse-worker | media/ |
| `LANGFUSE_S3_MEDIA_UPLOAD_REGION` | langfuse-worker | us-east-1 |
| `LANGFUSE_MIGRATION_V4_WRITE_MODE` | langfuse-worker | events_only |
| `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE` | langfuse-worker | true |
| `LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE` | langfuse-worker | true |
| `LANGFUSE_MIGRATION_V4_ALLOW_PREVIEW_OPT_IN` | langfuse-worker | true |
| `LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY` | langfuse-worker | (secret) |
| `LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY` | langfuse-worker | (secret) |
| `LANGFUSE_MIGRATION_V4_NATIVE_OTEL_BEHAVIOUR` | langfuse-worker | direct |
| `POSTGRES_DB` | postgres | railway |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `PORT` | clickhouse | 8123 |
| `PUBLIC_PORT` | clickhouse | 443 |
| `CLICKHOUSE_DB` | clickhouse | default |
| `INTERNAL_PORT` | clickhouse | 9000 |
| `CLICKHOUSE_USER` | clickhouse | (secret) |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) |
| `S3_BUCKET` | minio | langfuse |
| `MINIO_ROOT_USER` | minio | (secret) |
| `MINIO_PRIVATE_PORT` | minio | 9000 |
| `MINIO_ROOT_PASSWORD` | minio | (secret) |
| `AWS_SECRET_ACCESS_KEY` | minio | (secret) |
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
| `LANGFUSE_MIGRATION_V4_WRITE_MODE` | langfuse-web | events_only |
| `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE` | langfuse-web | true |
| `LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE` | langfuse-web | true |
| `LANGFUSE_MIGRATION_V4_ALLOW_PREVIEW_OPT_IN` | langfuse-web | true |
| `LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY` | langfuse-web | (secret) |
| `LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY` | langfuse-web | (secret) |
| `LANGFUSE_MIGRATION_V4_NATIVE_OTEL_BEHAVIOUR` | langfuse-web | direct |

## Configuration

- **Start command:** `/bin/sh -c 'mkdir -p /bitnami/redis/data && exec redis-server --bind :: 0.0.0.0 --requirepass "$REDIS_PASSWORD" --dir /bitnami/redis/data --appendonly yes'`
- **Volume:** `/bitnami`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`
- **Start command:** `/usr/bin/weed mini -dir=/data -ip=127.0.0.1 -ip.bind=0.0.0.0 -s3.port=9000 -master.telemetry=false -s3.port.iceberg=0 -s3.port.lance=0`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Healthcheck:** `/api/public/health`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/langfuse-v410-production-ready-ai-observ)
