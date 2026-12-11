# Deploy Langwatch (AI Observability) on Railway

Deploy and Host Langwatch (AI Observability) with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langwatch-ai-observability)

## About

Self-host the LangWatch application and background workers with NLP and evaluation services, PostgreSQL, Redis, ClickHouse and private persistent S3-compatible media storage.

The saved template contains eight container services: `app`, `workers`, `nlp`, `langevals`, `Postgres`, `Redis`, `clickhouse` and `object-storage`. PostgreSQL, Redis, ClickHouse and object storage have persistent volumes. These are deployed containers whose upgrades, backups and access you manage; the template does not include a separate fully managed database subscription.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| clickhouse | `langwatch/clickhouse-serverless:0.4.0@sha256:8b9c714f2260fa9953092ba417e71006f68a9f4a5686a2ca8fe232c88b299029` | Database |
| Redis | `redis:8.2.1` | Database |
| object-storage | `chrislusf/seaweedfs@sha256:f7a49e3f3972ebed5be2ed4befa4a0c68eb7bdddba6e692d42729ceb545134b8` | Database |
| nlp | `langwatch/langwatch_nlp:08b9cedc-amd64@sha256:a53c9aaec276fd4b810dca73e293e9b5fe9ad6f8455e4e463aebff204437835e` | Worker |
| workers | `langwatch/langwatch:08b9cedc-amd64@sha256:6351dc0c8eec33f5e629c4552cf543e765d0049cffa7da4c3dec92a0f563a0a7` | Worker |
| langevals | `langwatch/langevals:08b9cedc-amd64@sha256:a7a770b1758ac30cd536d0870b1d4f6280e26054f9ea80bb4b9fc67422739e7a` | Worker |
| app | `langwatch/langwatch:08b9cedc-amd64@sha256:6351dc0c8eec33f5e629c4552cf543e765d0049cffa7da4c3dec92a0f563a0a7` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18@sha256:dbbf96fc19952e363670e5d451ac72c59d5dc20dc004b2d9786a16693278a858` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `CLICKHOUSE_DB` | clickhouse | langwatch | - |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) | - |
| `REDISPORT` | Redis | 6379 | - |
| `REDISUSER` | Redis | default | - |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `S3_BUCKET` | object-storage | langwatch | - |
| `AWS_SECRET_ACCESS_KEY` | object-storage | (secret) | - |
| `SERVER_ADDR` | nlp | :5561 | Private listener for the Langwatch Go NLP engine. |
| `LANGWATCH_ENDPOINT` | nlp | http://app.railway.internal:5560 | - |
| `NODE_ENV` | workers | production | - |
| `S3_REGION` | workers | us-east-1 | - |
| `INSTALL_METHOD` | workers | docker | - |
| `NEXTAUTH_SECRET` | workers | (secret) | - |
| `NEXTAUTH_PROVIDER` | workers | email | - |
| `CREDENTIALS_SECRET` | workers | (secret) | - |
| `SKIP_ENV_VALIDATION` | workers | true | - |
| `API_TOKEN_JWT_SECRET` | workers | (secret) | - |
| `S3_SECRET_ACCESS_KEY` | workers | (secret) | - |
| `DISABLE_PII_REDACTION` | workers | true | --- public URL (app service) --- |
| `LW_GATEWAY_JWT_SECRET` | workers | (secret) | - |
| `STORED_OBJECTS_BACKEND` | workers | s3 | - |
| `STORED_OBJECTS_UPLOADS` | workers | through-langwatch | - |
| `LW_GATEWAY_INTERNAL_SECRET` | workers | (secret) | - |
| `CLICKHOUSE_BACKUP_METRICS_ENABLED` | workers | false | - |
| `DISABLE_EVALUATORS_PRELOAD` | langevals | true | - |
| `PORT` | app | 5560 | - |
| `NODE_ENV` | app | production | - |
| `S3_REGION` | app | us-east-1 | - |
| `NEXTAUTH_URL` | app | - | --- secrets (CHANGE THESE — see note) --- |
| `INSTALL_METHOD` | app | docker | - |
| `NEXTAUTH_SECRET` | app | (secret) | - |
| `NEXTAUTH_PROVIDER` | app | email | - |
| `CREDENTIALS_SECRET` | app | (secret) | - |
| `SKIP_ENV_VALIDATION` | app | true | - |
| `API_TOKEN_JWT_SECRET` | app | (secret) | --- service wiring (private network) --- |
| `S3_SECRET_ACCESS_KEY` | app | (secret) | - |
| `DISABLE_PII_REDACTION` | app | true | --- public URL (app service) --- |
| `LW_GATEWAY_JWT_SECRET` | app | (secret) | - |
| `STORED_OBJECTS_BACKEND` | app | s3 | - |
| `STORED_OBJECTS_UPLOADS` | app | through-langwatch | - |
| `LW_GATEWAY_INTERNAL_SECRET` | app | (secret) | - |
| `CLICKHOUSE_BACKUP_METRICS_ENABLED` | app | false | - |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Volume:** `/var/lib/clickhouse`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`
- **Start command:** `/usr/bin/weed mini -dir=/data -ip=127.0.0.1 -ip.bind=0.0.0.0 -s3.port=9000 -master.telemetry=false -s3.port.iceberg=0 -s3.port.lance=0`
- **Start command:** `/usr/local/bin/service nlpgo`
- **Start command:** `/bin/sh -c 'cd /app/apps/worker && exec pnpm run start'`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/langwatch-ai-observability)
