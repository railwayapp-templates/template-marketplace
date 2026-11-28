# Deploy Langfuse on Railway

Langfuse v4: LLM tracing, evals and prompts, admin and keys set at deploy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langfuse-2)

## About

[Langfuse](https://github.com/langfuse/langfuse) (MIT core) is an open-source platform for LLM engineering: tracing of every model call and agent step, evaluations, prompt management and cost tracking. This template runs Langfuse v4 (4.83.0) on Railway, the same stack as upstream's Docker Compose file, with the first user and API keys set at deploy.

Langfuse v4 is six parts: the web app (UI and API), a worker that processes events in the background, ClickHouse for traces and observations, Postgres for users and projects, Redis for queues, and S3-compatible storage. Here the storage is a Railway Bucket, so there's no MinIO service to run. Web and worker are pinned to the same release, because they share database migrations.

A fresh Langfuse lets anyone who opens it sign up. This template sets Langfuse's headless initialization instead: the deploy form asks for your email, and the first start creates your user (with the generated `LANGFUSE_INIT_USER_PASSWORD`), an organization, a project and its API key pair. Sign-up is off (`AUTH_DISABLE_SIGNUP=true`); invite teammates from the organization settings. Put `LANGFUSE_INIT_PROJECT_PUBLIC_KEY` and `LANGFUSE_INIT_PROJECT_SECRET_KEY` into your app as `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY`, with `LANGFUSE_URL` as the host, and traces start arriving.

Before publishing I tested it on Railway. The public API refused requests without keys, and a sign-up attempt was refused with "Sign up is disabled". The generated keys listed the project, and the first user signed in through the web login. I sent a trace with a generation over OpenTelemetry (v4's ingestion path); the worker picked it up from the bucket and it came back from ClickHouse through the observations API. A media upload went to the Railway Bucket through Langfuse's presigned URL and read back the same bytes. Then I restarted all five services at once; afterwards the user signed in again and the trace and the media file were still there.

Langfuse is heavier than most templates. Right after the first start the whole stack used about 2 GB of RAM; half an hour later ClickHouse alone had grown to 2.8 GB (its caches), with web and worker at 0.75 GB each, and after a restart the web app briefly held 2.6 GB. Plan on 3 to 4.5 GB, roughly $30 to $45 a month on Railway's usage pricing, so it needs a Hobby plan or higher. ClickHouse keeps every trace on its 5 GB volume (the Hobby limit). Automatic data retention is an Enterprise feature when you self-host Langfuse, so with heavy tracing plan for the volume: on Railway's Pro plan it can grow to 1 TB. Langfuse v4's API serves new traces through `/api/public/v2/observations`; the older v3 traces endpoint reads legacy tables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Langfuse | `langfuse/langfuse:4.83.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Langfuse Worker | `langfuse/langfuse-worker:4.83.0` | Worker |
| Redis | `redis:7.4` | Database |
| ClickHouse | `clickhouse/clickhouse-server:26.3.62.3` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Langfuse | 3000 | Port Railway routes to |
| `SALT` | Langfuse | - | Salts API keys (generated). Keep it |
| `HOSTNAME` | Langfuse | 0.0.0.0 | Listen on all interfaces |
| `REDIS_AUTH` | Langfuse | - | Redis password |
| `REDIS_HOST` | Langfuse | - | Redis over the private network |
| `REDIS_PORT` | Langfuse | 6379 | Redis port |
| `DATABASE_URL` | Langfuse | - | Postgres over the private network |
| `LANGFUSE_URL` | Langfuse | - | Open this and sign in with LANGFUSE_INIT_USER_EMAIL and LANGFUSE_INIT_USER_PASSWORD |
| `NEXTAUTH_URL` | Langfuse | - | Public URL of Langfuse; set your custom domain here if you add one |
| `CLICKHOUSE_URL` | Langfuse | - | ClickHouse over the private network |
| `ENCRYPTION_KEY` | Langfuse | - | Encrypts stored LLM credentials (generated, 64 hex characters). Keep it |
| `CLICKHOUSE_USER` | Langfuse | (secret) | ClickHouse user |
| `NEXTAUTH_SECRET` | Langfuse | (secret) | Signs login sessions (generated) |
| `AUTH_DISABLE_SIGNUP` | Langfuse | true | Sign-up closed: invite teammates from the organization settings |
| `CLICKHOUSE_PASSWORD` | Langfuse | (secret) | ClickHouse password |
| `LANGFUSE_INIT_ORG_ID` | Langfuse | railway-org | ID of the first organization |
| `LANGFUSE_INIT_ORG_NAME` | Langfuse | My Organization | Name of the first organization |
| `LANGFUSE_INIT_USER_NAME` | Langfuse | Admin | Its display name |
| `CLICKHOUSE_MIGRATION_URL` | Langfuse | - | ClickHouse native protocol, for migrations |
| `LANGFUSE_INIT_PROJECT_ID` | Langfuse | railway-project | ID of the first project |
| `LANGFUSE_INIT_USER_EMAIL` | Langfuse | - | Your email: the first user, created at first start |
| `CLICKHOUSE_CLUSTER_ENABLED` | Langfuse | false | Single ClickHouse node |
| `LANGFUSE_INIT_PROJECT_NAME` | Langfuse | My Project | Name of the first project |
| `LANGFUSE_INIT_USER_PASSWORD` | Langfuse | (secret) | Its password (generated) |
| `LANGFUSE_S3_EVENT_UPLOAD_BUCKET` | Langfuse | - | Railway Bucket name |
| `LANGFUSE_S3_EVENT_UPLOAD_PREFIX` | Langfuse | events/ | Key prefix inside the bucket |
| `LANGFUSE_S3_EVENT_UPLOAD_REGION` | Langfuse | - | Bucket region |
| `LANGFUSE_S3_MEDIA_UPLOAD_BUCKET` | Langfuse | - | Railway Bucket name |
| `LANGFUSE_S3_MEDIA_UPLOAD_PREFIX` | Langfuse | media/ | Key prefix inside the bucket |
| `LANGFUSE_S3_MEDIA_UPLOAD_REGION` | Langfuse | - | Bucket region |
| `LANGFUSE_INIT_PROJECT_PUBLIC_KEY` | Langfuse | - | The project's public API key (generated): LANGFUSE_PUBLIC_KEY in your app |
| `LANGFUSE_INIT_PROJECT_SECRET_KEY` | Langfuse | (secret) | The project's secret API key (generated): LANGFUSE_SECRET_KEY in your app |
| `LANGFUSE_S3_EVENT_UPLOAD_ENDPOINT` | Langfuse | - | Bucket endpoint |
| `LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT` | Langfuse | - | Bucket endpoint |
| `LANGFUSE_S3_EVENT_UPLOAD_ACCESS_KEY_ID` | Langfuse | - | Bucket access key |
| `LANGFUSE_S3_MEDIA_UPLOAD_ACCESS_KEY_ID` | Langfuse | - | Bucket access key |
| `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE` | Langfuse | true | Path-style S3 URLs |
| `LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE` | Langfuse | true | Path-style S3 URLs |
| `LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY` | Langfuse | (secret) | Bucket secret key |
| `LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY` | Langfuse | (secret) | Bucket secret key |
| `POSTGRES_DB` | Postgres | langfuse | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
| `PORT` | Langfuse Worker | 3030 | Worker port (private) |
| `SALT` | Langfuse Worker | - | Salts API keys (generated). Keep it |
| `HOSTNAME` | Langfuse Worker | 0.0.0.0 | Listen on all interfaces |
| `REDIS_AUTH` | Langfuse Worker | - | Redis password |
| `REDIS_HOST` | Langfuse Worker | - | Redis over the private network |
| `REDIS_PORT` | Langfuse Worker | 6379 | Redis port |
| `DATABASE_URL` | Langfuse Worker | - | Postgres over the private network |
| `NEXTAUTH_URL` | Langfuse Worker | - | Public URL of Langfuse; set your custom domain here if you add one |
| `CLICKHOUSE_URL` | Langfuse Worker | - | ClickHouse over the private network |
| `ENCRYPTION_KEY` | Langfuse Worker | - | Encrypts stored LLM credentials (generated, 64 hex characters). Keep it |
| `CLICKHOUSE_USER` | Langfuse Worker | (secret) | ClickHouse user |
| `CLICKHOUSE_PASSWORD` | Langfuse Worker | (secret) | ClickHouse password |
| `CLICKHOUSE_MIGRATION_URL` | Langfuse Worker | - | ClickHouse native protocol, for migrations |
| `CLICKHOUSE_CLUSTER_ENABLED` | Langfuse Worker | false | Single ClickHouse node |
| `LANGFUSE_S3_EVENT_UPLOAD_BUCKET` | Langfuse Worker | - | Railway Bucket name |
| `LANGFUSE_S3_EVENT_UPLOAD_PREFIX` | Langfuse Worker | events/ | Key prefix inside the bucket |
| `LANGFUSE_S3_EVENT_UPLOAD_REGION` | Langfuse Worker | - | Bucket region |
| `LANGFUSE_S3_MEDIA_UPLOAD_BUCKET` | Langfuse Worker | - | Railway Bucket name |
| `LANGFUSE_S3_MEDIA_UPLOAD_PREFIX` | Langfuse Worker | media/ | Key prefix inside the bucket |
| `LANGFUSE_S3_MEDIA_UPLOAD_REGION` | Langfuse Worker | - | Bucket region |
| `LANGFUSE_S3_EVENT_UPLOAD_ENDPOINT` | Langfuse Worker | - | Bucket endpoint |
| `LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT` | Langfuse Worker | - | Bucket endpoint |
| `LANGFUSE_S3_EVENT_UPLOAD_ACCESS_KEY_ID` | Langfuse Worker | - | Bucket access key |
| `LANGFUSE_S3_MEDIA_UPLOAD_ACCESS_KEY_ID` | Langfuse Worker | - | Bucket access key |
| `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE` | Langfuse Worker | true | Path-style S3 URLs |
| `LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE` | Langfuse Worker | true | Path-style S3 URLs |
| `LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY` | Langfuse Worker | (secret) | Bucket secret key |
| `LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY` | Langfuse Worker | (secret) | Bucket secret key |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `CLICKHOUSE_DB` | ClickHouse | default | Database Langfuse writes to |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | ClickHouse password (generated) |

## Configuration

- **Healthcheck:** `/api/public/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Start command:** `/bin/sh -c 'exec redis-server --requirepass "$REDIS_PASSWORD" --maxmemory-policy noeviction --save "" --appendonly no'`
- **Volume:** `/var/lib/clickhouse`

**Category:** AI/ML · **Tags:** langfuse, llm-observability, tracing, evals, prompt-management, clickhouse

[View on Railway →](https://railway.com/deploy/langfuse-2)
