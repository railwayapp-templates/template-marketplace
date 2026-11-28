# Deploy GraphQL Hive Console on Railway

Self-hosted GraphQL Hive: schema registry + usage analytics. Zero inputs.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/graphql-hive-console)

## About

> **After your first sign-up, set `DISABLE_SIGNUP=1` on the `edge` service** and redeploy it. Hive has no sign-up switch and no instance owner: anyone who can open the console can register and create an organization (graphql-hive/console#8039). The switch returns 403 for email+password registration; sign-in, password reset and social/OIDC login are unaffected. Details: https://github.com/kolebjak/railway-hive#closing-sign-up

GraphQL Hive Console is the open-source schema registry for GraphQL: it stores every published schema, runs breaking-change checks in CI, composes federated supergraphs, serves them to gateways over a CDN endpoint, and shows field-level usage analytics collected from your gateway or server. This template is the self-hosted console pinned to hive@14.1.0.

Hive Console is thirteen containers: the web app, the GraphQL API server, the schema and policy services, the workflows worker, the usage endpoint and its ingestor, a one-shot migrations job, PostgreSQL, ClickHouse, Redis, a Redpanda (Kafka API) broker and an S3-compatible store. This template maps them one-to-one onto Railway services wired over the private network, generates every secret with Railway template functions, attaches volumes to Postgres, ClickHouse, Redis, Redpanda, S3 and the server key store, and adds one Caddy service, `edge`, that owns the single public domain: the console at `/`, the GraphQL API at `/graphql`, CDN artifacts at `/artifacts/v1/...` and usage reporting at `/usage`. One origin means login works on the generated Railway domain, no custom domain needed. Nothing is required at deploy time.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| usage | `ghcr.io/graphql-hive/usage:14.1.0` | Worker |
| clickhouse | `clickhouse/clickhouse-server:26.3.12.3-alpine` | Database |
| app | `ghcr.io/graphql-hive/app:14.1.0` | Worker |
| migrations | `ghcr.io/graphql-hive/storage:14.1.0` | Worker |
| workflows | `ghcr.io/graphql-hive/workflows:14.1.0` | Worker |
| policy | `ghcr.io/graphql-hive/policy:14.1.0` | Worker |
| redis | `ghcr.io/kolebjak/railway-hive-redis:14.1.0` | Database |
| usage-ingestor | `ghcr.io/graphql-hive/usage-ingestor:14.1.0` | Worker |
| db | `postgres:16.4-alpine` | Database |
| schema | `ghcr.io/graphql-hive/schema:14.1.0` | Worker |
| broker | `ghcr.io/kolebjak/railway-hive-broker:14.1.0` | Database |
| s3 | `ghcr.io/kolebjak/railway-hive-s3:14.1.0` | Database |
| server | `ghcr.io/kolebjak/railway-hive-server:14.1.0` | Database |
| edge | `ghcr.io/kolebjak/railway-hive-edge:14.1.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | usage | 3006 | Port the usage service listens on. Railway healthchecks use it. |
| `NODE_ENV` | usage | production | Node environment. Keep production. |
| `LOG_LEVEL` | usage | info | Log level: trace, debug, info, warn, error, fatal, silent. |
| `REDIS_HOST` | usage | - | Redis private host. Reference to the redis service. |
| `REDIS_PORT` | usage | 6379 | Redis port. |
| `KAFKA_TOPIC` | usage | usage_reports_v2 | Kafka topic usage reports are written to. Must match usage-ingestor. |
| `POSTGRES_DB` | usage | - | Postgres database name. Reference to the db service. |
| `KAFKA_BROKER` | usage | - | Kafka bootstrap address: broker private domain, port 29092. |
| `POSTGRES_HOST` | usage | - | Postgres private host. Reference to the db service. |
| `POSTGRES_PORT` | usage | 5432 | Postgres port. |
| `POSTGRES_USER` | usage | (secret) | Postgres user. Reference to the db service. |
| `REDIS_PASSWORD` | usage | (secret) | Redis password. Reference to the redis service. |
| `KAFKA_BUFFER_SIZE` | usage | 350 | Max reports buffered before a Kafka flush. |
| `POSTGRES_PASSWORD` | usage | (secret) | Postgres password. Reference to the db service. |
| `KAFKA_BUFFER_DYNAMIC` | usage | 1 | Adapt buffer size to load (1 = on). |
| `KAFKA_BUFFER_INTERVAL` | usage | 1000 | Max milliseconds between Kafka flushes. |
| `KAFKA_CONNECTION_MODE` | usage | docker | Plaintext Kafka connection (docker mode), no SASL/TLS. |
| `PORT` | clickhouse | 8123 | ClickHouse HTTP port. Railway healthchecks use it. |
| `CLICKHOUSE_USER` | clickhouse | (secret) | ClickHouse user created on first boot. Referenced by Hive services. |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) | ClickHouse password. Generated at deploy; never change after first boot. |
| `PORT` | app | 3000 | Port the console UI listens on. Railway healthchecks use it. |
| `NODE_ENV` | app | production | Node environment. Keep production. |
| `LOG_LEVEL` | app | info | Log level: trace, debug, info, warn, error, fatal, silent. |
| `APP_BASE_URL` | app | - | Public URL of the console UI (this service's Railway domain). |
| `GRAPHQL_PUBLIC_ORIGIN` | app | - | Public origin of the server service (GraphQL API). |
| `AUTH_ORGANIZATION_OIDC` | app | 1 | Allow organizations to configure OIDC login (1 = on). |
| `GRAPHQL_PUBLIC_ENDPOINT` | app | - | Public GraphQL endpoint of the server service (/graphql). |
| `AUTH_REQUIRE_EMAIL_VERIFICATION` | app | 0 | Require email verification at sign-up (0 = off). Set 1 once email works. |
| `GRAPHQL_PUBLIC_SUBSCRIPTION_ENDPOINT` | app | - | Public GraphQL subscriptions endpoint of the server service. |
| `MIGRATOR` | migrations | up | Run Postgres migrations (up). |
| `LOG_LEVEL` | migrations | info | Log level: trace, debug, info, warn, error, fatal, silent. |
| `REDIS_HOST` | migrations | - | Redis private host. Reference to the redis service. |
| `REDIS_PORT` | migrations | 6379 | Redis port. |
| `POSTGRES_DB` | migrations | - | Postgres database name. Reference to the db service. |
| `POSTGRES_HOST` | migrations | - | Postgres private host. Reference to the db service. |
| `POSTGRES_PORT` | migrations | 5432 | Postgres port. |
| `POSTGRES_USER` | migrations | (secret) | Postgres user. Reference to the db service. |
| `REDIS_PASSWORD` | migrations | (secret) | Redis password. Reference to the redis service. |
| `CLICKHOUSE_HOST` | migrations | - | ClickHouse private host. Reference to the clickhouse service. |
| `CLICKHOUSE_PORT` | migrations | 8123 | ClickHouse HTTP port. |
| `POSTGRES_PASSWORD` | migrations | (secret) | Postgres password. Reference to the db service. |
| `CLICKHOUSE_MIGRATOR` | migrations | up | Run ClickHouse migrations (up). |
| `CLICKHOUSE_PASSWORD` | migrations | (secret) | ClickHouse password. Reference to the clickhouse service. |
| `CLICKHOUSE_PROTOCOL` | migrations | http | ClickHouse protocol (http inside the private network). |
| `CLICKHOUSE_USERNAME` | migrations | (secret) | ClickHouse user. Reference to the clickhouse service. |
| `CLICKHOUSE_TTL_TABLES` | migrations | - | Usage retention for raw tables, e.g. 1 YEAR. Leave empty for Hive default (7 days). |
| `TS_NODE_TRANSPILE_ONLY` | migrations | true | Skip TypeScript type-checking when running migrations. |
| `CLICKHOUSE_TTL_DAILY_MV_TABLES` | migrations | - | Retention for daily aggregates, e.g. 1 YEAR. Leave empty for Hive default. |
| `CLICKHOUSE_TTL_HOURLY_MV_TABLES` | migrations | - | Retention for hourly aggregates, e.g. 30 DAY. Leave empty for Hive default. |
| `CLICKHOUSE_TTL_MINUTELY_MV_TABLES` | migrations | - | Retention for minutely aggregates, e.g. 24 HOUR. Leave empty for Hive default. |
| `PORT` | workflows | 3014 | Port the workflows service listens on. Railway healthchecks use it. |
| `LOG_JSON` | workflows | 1 | Emit JSON logs (1 = on). |
| `NODE_ENV` | workflows | production | Node environment. Keep production. |
| `LOG_LEVEL` | workflows | info | Log level: trace, debug, info, warn, error, fatal, silent. |
| `EMAIL_FROM` | workflows | no-reply@example.com | Sender address for emails (invites, alerts). |
| `REDIS_HOST` | workflows | - | Redis private host. Reference to the redis service. |
| `REDIS_PORT` | workflows | 6379 | Redis port. |
| `POSTGRES_DB` | workflows | - | Postgres database name. Reference to the db service. |
| `WEB_APP_URL` | workflows | - | Public URL of the console UI (app service). Used in emails. |
| `POSTGRES_HOST` | workflows | - | Postgres private host. Reference to the db service. |
| `POSTGRES_PORT` | workflows | 5432 | Postgres port. |
| `POSTGRES_USER` | workflows | (secret) | Postgres user. Reference to the db service. |
| `EMAIL_PROVIDER` | workflows | mock | mock logs emails. smtp or postmark sends them; add EMAIL_PROVIDER_SMTP_* or _POSTMARK_* vars. |
| `REDIS_PASSWORD` | workflows | (secret) | Redis password. Reference to the redis service. |
| `SCHEMA_ENDPOINT` | workflows | - | Private URL of the schema service (port 3002). |
| `ENCRYPTION_SECRET` | workflows | (secret) | Must equal server.ENCRYPTION_SECRET. Reference, do not retype. |
| `POSTGRES_PASSWORD` | workflows | (secret) | Postgres password. Reference to the db service. |
| `PORT` | policy | 3012 | Port the policy service listens on. Railway healthchecks use it. |
| `NODE_ENV` | policy | production | Node environment. Keep production. |
| `LOG_LEVEL` | policy | info | Log level: trace, debug, info, warn, error, fatal, silent. |
| `REDIS_PASSWORD` | redis | (secret) | Redis password. Generated at deploy; referenced by Hive services. |
| `REDIS_DISABLE_COMMANDS` | redis | FLUSHDB,FLUSHALL | Redis commands disabled for safety. |
| `PORT` | usage-ingestor | 3007 | Port the ingestor listens on. Railway healthchecks use it. |
| `NODE_ENV` | usage-ingestor | production | Node environment. Keep production. |
| `LOG_LEVEL` | usage-ingestor | info | Log level: trace, debug, info, warn, error, fatal, silent. |
| `KAFKA_TOPIC` | usage-ingestor | usage_reports_v2 | Kafka topic to consume. Must match the usage service. |
| `KAFKA_BROKER` | usage-ingestor | - | Kafka bootstrap address: broker private domain, port 29092. |
| `CLICKHOUSE_HOST` | usage-ingestor | - | ClickHouse private host. Reference to the clickhouse service. |
| `CLICKHOUSE_PORT` | usage-ingestor | 8123 | ClickHouse HTTP port. |
| `KAFKA_CONCURRENCY` | usage-ingestor | 1 | Parallel Kafka consumers. Keep 1 for a single broker. |
| `CLICKHOUSE_PASSWORD` | usage-ingestor | (secret) | ClickHouse password. Reference to the clickhouse service. |
| `CLICKHOUSE_PROTOCOL` | usage-ingestor | http | ClickHouse protocol (http inside the private network). |
| `CLICKHOUSE_USERNAME` | usage-ingestor | (secret) | ClickHouse user. Reference to the clickhouse service. |
| `KAFKA_CONSUMER_GROUP` | usage-ingestor | usage-ingestor-v2 | Kafka consumer group id of the ingestor. |
| `KAFKA_CONNECTION_MODE` | usage-ingestor | docker | Plaintext Kafka connection (docker mode), no SASL/TLS. |
| `POSTGRES_DB` | db | registry | Database created on first boot. Referenced by Hive services. |
| `POSTGRES_USER` | db | (secret) | Superuser created on first boot. Referenced by Hive services. |
| `POSTGRES_PASSWORD` | db | (secret) | Postgres password. Generated at deploy; never change after first boot. |
| `PORT` | schema | 3002 | Port the schema service listens on. Railway healthchecks use it. |
| `NODE_ENV` | schema | production | Node environment. Keep production. |
| `LOG_LEVEL` | schema | info | Log level: trace, debug, info, warn, error, fatal, silent. |
| `REDIS_HOST` | schema | - | Redis private host. Reference to the redis service. |
| `REDIS_PORT` | schema | 6379 | Redis port. |
| `REDIS_PASSWORD` | schema | (secret) | Redis password. Reference to the redis service. |
| `ENCRYPTION_SECRET` | schema | (secret) | Must equal server.ENCRYPTION_SECRET. Reference, do not retype. |
| `REDPANDA_MEMORY` | broker | 1G | Memory Redpanda reserves at start, e.g. 1G. Keep below the service memory limit. |
| `PORT` | s3 | 9000 | S3 API port. Railway healthchecks use it. |
| `ROOT_ACCESS_KEY` | s3 | hive | S3 access key id. Referenced by server. |
| `ROOT_SECRET_KEY` | s3 | (secret) | S3 secret key. Generated at deploy; referenced by server. |
| `PORT` | server | 3001 | Port the GraphQL API listens on. Railway healthchecks use it. |
| `CDN_API` | server | 1 | Serve CDN artifacts from this service (1 = on). Self-hosting has no external CDN. |
| `NODE_ENV` | server | production | Node environment. Keep production. |
| `LOG_LEVEL` | server | info | Log level: trace, debug, info, warn, error, fatal, silent. |
| `REDIS_HOST` | server | - | Redis private host. Reference to the redis service. |
| `REDIS_PORT` | server | 6379 | Redis port. |
| `POSTGRES_DB` | server | - | Postgres database name. Reference to the db service. |
| `S3_ENDPOINT` | server | - | Private S3 endpoint of the s3 service (port 9000). |
| `WEB_APP_URL` | server | - | Public URL of the console UI (app service). Used for CORS and links. |
| `POSTGRES_HOST` | server | - | Postgres private host. Reference to the db service. |
| `POSTGRES_PORT` | server | 5432 | Postgres port. |
| `POSTGRES_USER` | server | (secret) | Postgres user. Reference to the db service. |
| `REDIS_PASSWORD` | server | (secret) | Redis password. Reference to the redis service. |
| `S3_BUCKET_NAME` | server | artifacts | Bucket for schema artifacts. Created by the s3 service on boot. |
| `CLICKHOUSE_HOST` | server | - | ClickHouse private host. Reference to the clickhouse service. |
| `CLICKHOUSE_PORT` | server | 8123 | ClickHouse HTTP port. |
| `SCHEMA_ENDPOINT` | server | - | Private URL of the schema service (port 3002). |
| `CDN_API_BASE_URL` | server | - | Public base URL for CDN artifact links (this service's domain). |
| `S3_ACCESS_KEY_ID` | server | - | S3 access key. Reference to s3.ROOT_ACCESS_KEY. |
| `ENCRYPTION_SECRET` | server | (secret) | Encrypts stored secrets. Generated at deploy; never change. schema and workflows reference it. |
| `POSTGRES_PASSWORD` | server | (secret) | Postgres password. Reference to the db service. |
| `CLICKHOUSE_PASSWORD` | server | (secret) | ClickHouse password. Reference to the clickhouse service. |
| `CLICKHOUSE_PROTOCOL` | server | http | ClickHouse protocol (http inside the private network). |
| `CLICKHOUSE_USERNAME` | server | (secret) | ClickHouse user. Reference to the clickhouse service. |
| `CDN_AUTH_PRIVATE_KEY` | server | - | Signs CDN access tokens (hex). Generated at deploy; never change. |
| `S3_SECRET_ACCESS_KEY` | server | (secret) | S3 secret key. Reference to s3.ROOT_SECRET_KEY. |
| `GRAPHQL_PUBLIC_ORIGIN` | server | - | Public origin of this API (this service's Railway domain). |
| `S3_AUDIT_LOG_ENDPOINT` | server | - | Private S3 endpoint for audit logs (same s3 service). |
| `AUTH_ORGANIZATION_OIDC` | server | 1 | Allow organizations to configure OIDC login (1 = on). |
| `SCHEMA_POLICY_ENDPOINT` | server | - | Private URL of the policy service (port 3012). |
| `S3_AUDIT_LOG_BUCKET_NAME` | server | audit-logs | Bucket for audit logs. Created by the s3 service on boot. |
| `S3_AUDIT_LOG_ACCESS_KEY_ID` | server | - | S3 access key for audit logs. Reference to s3.ROOT_ACCESS_KEY. |
| `SUPERTOKENS_REFRESH_TOKEN_KEY` | server | (secret) | Session refresh key, format 1000:<hex128>:<hex128>. Generated at deploy; never change. |
| `S3_AUDIT_LOG_SECRET_ACCESS_KEY` | server | (secret) | S3 secret for audit logs. Reference to s3.ROOT_SECRET_KEY. |
| `AUTH_REQUIRE_EMAIL_VERIFICATION` | server | 0 | Require email verification at sign-up (0 = off). Set 1 once email works. |
| `SUPERTOKENS_RATE_LIMIT_IP_HEADER_NAME` | server | (secret) | Header carrying the client IP for the auth rate limiter. Railway sets X-Real-IP; edge (Caddy) passes it through. |
| `PORT` | edge | 8080 | Port Caddy listens on. Railway healthchecks and the public domain use it. |
| `APP_UPSTREAM` | edge | - | Private host:port of the app service (console UI). Reference to app. |
| `DISABLE_SIGNUP` | edge | 0 | 1 blocks email+password sign-up (403 from Caddy). Set after your first account exists. Sign-in and social/OIDC login unaffected. |
| `USAGE_UPSTREAM` | edge | - | Private host:port of the usage service, served at /usage. Reference to usage. |
| `SERVER_UPSTREAM` | edge | - | Private host:port of the server service (GraphQL API, auth, CDN). Reference to server. |

## Configuration

- **Healthcheck:** `/_health`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`
- **Volume:** `/bitnami/redis/data`
- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/var/lib/redpanda/data`
- **Healthcheck:** `/minio/health/live`
- **Volume:** `/srv`
- **Volume:** `/keys`
- **Networking:** Public domain with automatic HTTPS

**Category:** Observability

[View on Railway →](https://railway.com/deploy/graphql-hive-console)
