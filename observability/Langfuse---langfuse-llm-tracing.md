# Deploy Langfuse on Railway

Trace, evaluate and debug LLM apps and agents on your own Langfuse.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langfuse-llm-tracing)

## About

![Langfuse logo](https://cdn.jsdelivr.net/gh/selfhst/icons/svg/langfuse.svg)

Langfuse is an open source **LLM engineering platform** for tracing, evaluating and improving AI applications and agents. Every model call, tool call and retrieval step your app makes becomes a trace you can inspect, with inputs, outputs, latency, token counts and cost. On top of that, Langfuse adds prompt management with versioning, datasets and experiments, LLM-as-a-judge and human evaluations, a playground, and dashboards for quality and spend. It has about 37,400 GitHub stars, its core is MIT-licensed, and it ingests data from its Python and JavaScript SDKs, OpenTelemetry and integrations for LangChain, LlamaIndex, the OpenAI SDK, the Vercel AI SDK and LiteLLM. This template deploys the full production architecture on Railway: the web app, the async worker, PostgreSQL, ClickHouse, Redis and an object storage bucket, all wired together. Langfuse Cloud's paid plans start at $29/month with usage limits; self-hosting has no event caps and keeps every prompt and response on your own infrastructure.

---

LLM apps fail in quiet ways: a prompt change drops answer quality, an agent loops through tools, a retrieval step returns nothing, or costs creep up. Langfuse makes those visible. Once your app sends traces, you can open any request, see each step, compare prompt versions and score outputs.

**Why so many services.** Langfuse v3 and later split work across stores built for each job. Postgres holds transactional data, ClickHouse handles high-volume analytics over traces, Redis queues ingestion, and the bucket keeps raw events so nothing is lost under load. The worker drains the queues so the web app stays responsive.

**Data stays with you.** Prompts, completions and user inputs often contain sensitive data. Self-hosting keeps every trace in your Postgres, ClickHouse and bucket, which helps with privacy reviews and data residency.

**First sign-up becomes the owner.** Sign-up is open on a fresh deploy. Create your account and organisation first, then set `AUTH_DISABLE_SIGNUP=true` and redeploy so only invited people can join.

**Size ClickHouse for your volume.** ClickHouse is the hungriest service. Small projects run comfortably on modest resources; for millions of observations a day, give ClickHouse more RAM and watch disk usage on its volume.

**Telemetry.** Anonymous usage stats are on by default. Set `TELEMETRY_ENABLED=false` on both Langfuse services to turn them off.

Typical cost: **~$25–50/month** on Railway for the six pieces at small scale, rising with trace volume. Langfuse Cloud is free up to 50,000 units a month, then $29/month for Core and $199/month for Pro.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| langfuse-web | `langfuse/langfuse` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| langfuse-worker | `langfuse/langfuse-worker` | Worker |
| Redis | `redis:8.2.1` | Database |
| clickhouse | `clickhouse/clickhouse-server` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | langfuse-web | 3000 | HTTP port, matches public target port |
| `SALT` | langfuse-web | - | Hashes API keys, keep stable |
| `HOSTNAME` | langfuse-web | 0.0.0.0 | Bind address inside the container |
| `DATABASE_URL` | langfuse-web | - | Transactional Postgres connection string |
| `NEXTAUTH_URL` | langfuse-web | - | Public base URL for auth callbacks |
| `NODE_OPTIONS` | langfuse-web | --max-old-space-size=3072 | Node heap ceiling for the container |
| `CLICKHOUSE_DB` | langfuse-web | default | ClickHouse database name |
| `CLICKHOUSE_URL` | langfuse-web | - | ClickHouse HTTP endpoint, private |
| `ENCRYPTION_KEY` | langfuse-web | - | Encrypts stored LLM secrets, 64 hex |
| `CLICKHOUSE_USER` | langfuse-web | (secret) | ClickHouse username |
| `NEXTAUTH_SECRET` | langfuse-web | (secret) | Signs session cookies, keep stable |
| `TELEMETRY_ENABLED` | langfuse-web | true | Anonymous usage stats, set false to opt out |
| `LANGFUSE_LOG_LEVEL` | langfuse-web | info | Application log verbosity |
| `AUTH_DISABLE_SIGNUP` | langfuse-web | false | Set true after the first owner signs up |
| `CLICKHOUSE_PASSWORD` | langfuse-web | (secret) | ClickHouse password |
| `REDIS_CONNECTION_STRING` | langfuse-web | - | Queue and cache, dual-stack DNS |
| `CLICKHOUSE_MIGRATION_URL` | langfuse-web | - | Native endpoint for schema migrations |
| `CLICKHOUSE_CLUSTER_ENABLED` | langfuse-web | false | Single-node, no replicated tables |
| `LANGFUSE_CSP_ENFORCE_HTTPS` | langfuse-web | true | Force HTTPS in content security policy |
| `LANGFUSE_S3_BATCH_EXPORT_BUCKET` | langfuse-web | - | Batch export bucket |
| `LANGFUSE_S3_BATCH_EXPORT_PREFIX` | langfuse-web | exports/ | Key prefix for batch exports |
| `LANGFUSE_S3_BATCH_EXPORT_REGION` | langfuse-web | - | Bucket region |
| `LANGFUSE_S3_EVENT_UPLOAD_BUCKET` | langfuse-web | - | Raw ingestion event bucket |
| `LANGFUSE_S3_EVENT_UPLOAD_PREFIX` | langfuse-web | events/ | Key prefix for ingestion events |
| `LANGFUSE_S3_EVENT_UPLOAD_REGION` | langfuse-web | - | Bucket region |
| `LANGFUSE_S3_MEDIA_UPLOAD_BUCKET` | langfuse-web | - | Multi-modal media bucket |
| `LANGFUSE_S3_MEDIA_UPLOAD_PREFIX` | langfuse-web | media/ | Key prefix for uploaded media |
| `LANGFUSE_S3_MEDIA_UPLOAD_REGION` | langfuse-web | - | Bucket region |
| `LANGFUSE_S3_BATCH_EXPORT_ENABLED` | langfuse-web | true | Enable UI batch exports |
| `LANGFUSE_S3_BATCH_EXPORT_ENDPOINT` | langfuse-web | - | S3-compatible endpoint |
| `LANGFUSE_S3_EVENT_UPLOAD_ENDPOINT` | langfuse-web | - | S3-compatible endpoint |
| `LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT` | langfuse-web | - | Endpoint used for presigned browser uploads |
| `LANGFUSE_S3_BATCH_EXPORT_ACCESS_KEY_ID` | langfuse-web | - | Bucket access key id |
| `LANGFUSE_S3_EVENT_UPLOAD_ACCESS_KEY_ID` | langfuse-web | - | Bucket access key id |
| `LANGFUSE_S3_MEDIA_UPLOAD_ACCESS_KEY_ID` | langfuse-web | - | Bucket access key id |
| `LANGFUSE_S3_BATCH_EXPORT_FORCE_PATH_STYLE` | langfuse-web | true | Path-style bucket addressing |
| `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE` | langfuse-web | true | Path-style bucket addressing |
| `LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE` | langfuse-web | true | Path-style bucket addressing |
| `LANGFUSE_S3_BATCH_EXPORT_EXTERNAL_ENDPOINT` | langfuse-web | - | Endpoint used in download links |
| `LANGFUSE_S3_BATCH_EXPORT_SECRET_ACCESS_KEY` | langfuse-web | (secret) | Bucket secret access key |
| `LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY` | langfuse-web | (secret) | Bucket secret access key |
| `LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY` | langfuse-web | (secret) | Bucket secret access key |
| `POSTGRES_DB` | Postgres | railway | Default database created on first boot |
| `DATABASE_URL` | Postgres | - | Private connection string, use this from other services |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated superuser password |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public connection string over the TCP proxy, for external tools |
| `PORT` | langfuse-worker | 3030 | Worker HTTP port for health checks |
| `SALT` | langfuse-worker | - | Must match the web service salt |
| `HOSTNAME` | langfuse-worker | 0.0.0.0 | Bind address inside the container |
| `DATABASE_URL` | langfuse-worker | - | Transactional Postgres connection string |
| `NEXTAUTH_URL` | langfuse-worker | - | Public base URL, matches the web service |
| `NODE_OPTIONS` | langfuse-worker | --max-old-space-size=3072 | Node heap ceiling for the container |
| `CLICKHOUSE_DB` | langfuse-worker | default | ClickHouse database name |
| `CLICKHOUSE_URL` | langfuse-worker | - | ClickHouse HTTP endpoint, private |
| `ENCRYPTION_KEY` | langfuse-worker | - | Must match the web service key |
| `CLICKHOUSE_USER` | langfuse-worker | (secret) | ClickHouse username |
| `TELEMETRY_ENABLED` | langfuse-worker | true | Anonymous usage stats, set false to opt out |
| `LANGFUSE_LOG_LEVEL` | langfuse-worker | info | Application log verbosity |
| `CLICKHOUSE_PASSWORD` | langfuse-worker | (secret) | ClickHouse password |
| `REDIS_CONNECTION_STRING` | langfuse-worker | - | Queue and cache, dual-stack DNS |
| `CLICKHOUSE_MIGRATION_URL` | langfuse-worker | - | Native endpoint for schema migrations |
| `CLICKHOUSE_CLUSTER_ENABLED` | langfuse-worker | false | Single-node, no replicated tables |
| `LANGFUSE_S3_BATCH_EXPORT_BUCKET` | langfuse-worker | - | Batch export bucket |
| `LANGFUSE_S3_BATCH_EXPORT_PREFIX` | langfuse-worker | exports/ | Key prefix for batch exports |
| `LANGFUSE_S3_BATCH_EXPORT_REGION` | langfuse-worker | - | Bucket region |
| `LANGFUSE_S3_EVENT_UPLOAD_BUCKET` | langfuse-worker | - | Raw ingestion event bucket |
| `LANGFUSE_S3_EVENT_UPLOAD_PREFIX` | langfuse-worker | events/ | Key prefix for ingestion events |
| `LANGFUSE_S3_EVENT_UPLOAD_REGION` | langfuse-worker | - | Bucket region |
| `LANGFUSE_S3_MEDIA_UPLOAD_BUCKET` | langfuse-worker | - | Multi-modal media bucket |
| `LANGFUSE_S3_MEDIA_UPLOAD_PREFIX` | langfuse-worker | media/ | Key prefix for uploaded media |
| `LANGFUSE_S3_MEDIA_UPLOAD_REGION` | langfuse-worker | - | Bucket region |
| `LANGFUSE_S3_BATCH_EXPORT_ENABLED` | langfuse-worker | true | Enable scheduled batch exports |
| `LANGFUSE_S3_BATCH_EXPORT_ENDPOINT` | langfuse-worker | - | S3-compatible endpoint |
| `LANGFUSE_S3_EVENT_UPLOAD_ENDPOINT` | langfuse-worker | - | S3-compatible endpoint |
| `LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT` | langfuse-worker | - | Endpoint used for presigned browser uploads |
| `LANGFUSE_S3_BATCH_EXPORT_ACCESS_KEY_ID` | langfuse-worker | - | Bucket access key id |
| `LANGFUSE_S3_EVENT_UPLOAD_ACCESS_KEY_ID` | langfuse-worker | - | Bucket access key id |
| `LANGFUSE_S3_MEDIA_UPLOAD_ACCESS_KEY_ID` | langfuse-worker | - | Bucket access key id |
| `LANGFUSE_S3_BATCH_EXPORT_FORCE_PATH_STYLE` | langfuse-worker | true | Path-style bucket addressing |
| `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE` | langfuse-worker | true | Path-style bucket addressing |
| `LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE` | langfuse-worker | true | Path-style bucket addressing |
| `LANGFUSE_S3_BATCH_EXPORT_EXTERNAL_ENDPOINT` | langfuse-worker | - | Endpoint used in download links |
| `LANGFUSE_S3_BATCH_EXPORT_SECRET_ACCESS_KEY` | langfuse-worker | (secret) | Bucket secret access key |
| `LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY` | langfuse-worker | (secret) | Bucket secret access key |
| `LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY` | langfuse-worker | (secret) | Bucket secret access key |
| `REDISHOST` | Redis | - | Private hostname, reachable only inside the project |
| `REDISPORT` | Redis | 6379 | Standard Redis port |
| `REDISUSER` | Redis | default | Default ACL user created on first boot |
| `REDIS_URL` | Redis | - | Private connection string, use this from other services |
| `REDISPASSWORD` | Redis | (secret) | Convenience alias of the generated password |
| `REDIS_PASSWORD` | Redis | (secret) | Generated password for the default user |
| `REDIS_PUBLIC_URL` | Redis | - | Public connection string over the TCP proxy, for external tools |
| `PORT` | clickhouse | 8123 | HTTP port the health check probes |
| `CLICKHOUSE_DB` | clickhouse | default | Database Langfuse migrates into |
| `CLICKHOUSE_USER` | clickhouse | (secret) | Database user created on first boot |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) | Generated database password |

## Configuration

- **Healthcheck:** `/api/public/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `/entrypoint.sh -- --logger.console=1 --logger.level=information`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/langfuse-llm-tracing)
