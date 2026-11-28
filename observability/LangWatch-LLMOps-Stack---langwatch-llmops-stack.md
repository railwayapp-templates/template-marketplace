# Deploy LangWatch LLMOps Stack on Railway

LangWatch LLM observability, evals and agent testing, invite only

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langwatch-llmops-stack)

## About

LangWatch is an open source LLMOps platform. It collects traces from your LLM apps and agents over OpenTelemetry or REST, runs evaluations and guardrails on them, and gives you datasets, prompt management, agent simulations and analytics in one self hosted workspace.

Hosting LangWatch means running the app next to its workers, the NLP engine, the LangEvals evaluator service, PostgreSQL, ClickHouse and Redis. This template deploys all seven services from the official compose file at the pinned release 3.23.0, and adds RustFS as S3 storage so the app and the workers share datasets and trace attachments. Secrets are generated at deploy time, every backing service stays on Railway's private network, and sign up is invite only from the first minute: you enter your own email address as `ADMIN_EMAILS` and only that address can create the first account.

**Plan requirement:** Railway Hobby plan or higher. Upstream asks for 4 CPU cores and 8 GB of RAM for this stack. LangEvals and ClickHouse each need more than the 1 GB per service that the Trial allows.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| NLP | `langwatch/langwatch_nlp:3.23.0` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| LangEvals | `langwatch/langevals:3.23.0` | Worker |
| LangWatch | `langwatch/langwatch:3.23.0` | Web service |
| RustFS | `rustfs/rustfs:1.0.4` | Database |
| Workers | `langwatch/langwatch:3.23.0` | Worker |
| Redis | `redis:8.10.3-alpine` | Database |
| ClickHouse | `langwatch/clickhouse-serverless:0.4.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | NLP | 5561 | Port Railway's healthcheck probes. Must match SERVER_ADDR. |
| `SERVER_ADDR` | NLP | :5561 | Listen address of the Go NLP engine. An empty host binds IPv4 and IPv6, which Railway private networking needs. |
| `LANGWATCH_ENDPOINT` | NLP | - | Private URL of the app, for evaluator and workflow callbacks. |
| `LANGWATCH_NLP_INTERNAL_SECRET` | NLP | (secret) | Requests without this shared credential are refused. Unset, the service would accept unauthenticated requests. |
| `POSTGRES_DB` | Postgres | langwatch | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `PORT` | LangEvals | 5562 | LangEvals listen port (the server reads PORT). Railway's healthcheck probes it. |
| `CPU_COUNT` | LangEvals | 1 | Number of server workers. Each worker that has loaded every local model holds about 2.6 GB, so raise this only with memory to match. |
| `DISABLE_EVALUATORS_PRELOAD` | LangEvals | true | Load evaluator models on first use and not at boot, as the upstream compose file does. Keeps idle memory low. |
| `PORT` | LangWatch | 5560 | LangWatch listen port. The image start script maps PORT to API_PORT, and Railway's healthcheck probes $PORT. |
| `NODE_ENV` | LangWatch | production | Runtime mode. |
| `SMTP_URL` | LangWatch | - | Optional. SMTP connection URL such as smtps://user:pass@smtp.example.org:465 (with EMAIL_PROVIDER=smtp). |
| `BASE_HOST` | LangWatch | - | Public URL of the app, used in invite links, emails and as the passkey relying party. Change it when you attach a custom domain. |
| `REDIS_URL` | LangWatch | - | Redis connection string (job queues and caching). |
| `S3_REGION` | LangWatch | us-east-1 | Region used to sign S3 requests. |
| `S3_ENDPOINT` | LangWatch | - | S3 endpoint for stored objects and dataset uploads. The app and the workers must see the same files, and Railway volumes cannot be shared, so both write to the bundled RustFS. |
| `ADMIN_EMAILS` | LangWatch | - | REQUIRED. Your email address (comma separated for several). Sign up is invite only, so this is the only address that can create the first account and organization, and the only one that can open the /ops operator pages. Leave it empty and the first visitor to find the URL can claim the instance. |
| `DATABASE_URL` | LangWatch | - | Postgres connection string (control plane). The workers apply the schema on first boot. |
| `NEXTAUTH_URL` | LangWatch | - | Public URL the sign in layer checks request origins against. Must equal BASE_HOST. |
| `SIGN_UP_MODE` | LangWatch | invite_only | invite_only lets only ADMIN_EMAILS and invited addresses create an account. Set to open to let anybody who reaches the URL sign up and create their own organization. |
| `CLICKHOUSE_URL` | LangWatch | - | ClickHouse HTTP connection string (traces and analytics). The app refuses to start without it. |
| `EMAIL_PROVIDER` | LangWatch | - | Optional. smtp, resend, sendgrid or ses. Needed for invite, alert and password reset emails. Without it invites are shared as links. |
| `INSTALL_METHOD` | LangWatch | docker | Install method reported by the app (matches the upstream compose file). |
| `S3_BUCKET_NAME` | LangWatch | - | Bucket for stored objects and dataset uploads (created by the RustFS start command). |
| `NEXTAUTH_SECRET` | LangWatch | (secret) | Signs sessions. Changing it signs every user out. |
| `S3_ACCESS_KEY_ID` | LangWatch | - | S3 access key (the bundled RustFS root access key). |
| `CREDENTIALS_SECRET` | LangWatch | (secret) | AES-256-GCM key for stored credentials and the pepper for API key hashes. Exactly 64 hex characters. Never change it once the instance holds data, or stored provider keys become unreadable and API keys stop working. |
| `EMAIL_DEFAULT_FROM` | LangWatch | - | Optional. From address for outgoing mail. |
| `LANGEVALS_ENDPOINT` | LangWatch | - | Private URL of the LangEvals evaluator service. |
| `LANGWATCH_ENDPOINT` | LangWatch | - | Address the app hands out as itself: the endpoint shown in SDK setup snippets and the callback URL for workflow runs. |
| `DISABLE_USAGE_STATS` | LangWatch | - | Optional. Set to true to turn off the anonymous usage report sent to LangWatch. |
| `S3_SECRET_ACCESS_KEY` | LangWatch | (secret) | S3 secret key (the bundled RustFS root secret key). |
| `LANGWATCH_LICENSE_KEY` | LangWatch | - | Optional. Enterprise activation code or signed license key. The open source edition runs without one. |
| `LANGWATCH_NLP_SERVICE` | LangWatch | - | Private URL of the NLP service (workflows, playground, custom evaluators). |
| `SIGN_UP_ALLOWED_DOMAINS` | LangWatch | - | Optional. Comma separated email domains allowed to sign up, such as acme.com. Empty allows any domain (still subject to SIGN_UP_MODE). |
| `TRUSTED_PROXY_ADDRESSES` | LangWatch | 100.64.0.0/10 | Railway's edge proxy range. Lets the app read the real caller address from X-Forwarded-For, so sign in lockouts and rate limits are per visitor and not shared by everyone behind the proxy. |
| `LANGWATCH_NLP_INTERNAL_SECRET` | LangWatch | (secret) | Shared credential the app and workers send to the NLP service, which refuses requests without it. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | LangWatch | true | The image is Alpine based. Needed to resolve *.railway.internal names. |
| `LANGWATCH_INSTANCE_ADMIN_API_KEY` | LangWatch | (secret) | Bearer key for the self hosted organization provisioning API (POST /api/v1/organizations). Lets you create an organization and its admin API key from code. Remove the variable to turn that API off (it then answers 404). |
| `CLICKHOUSE_BACKUP_METRICS_ENABLED` | LangWatch | false | This stack runs a plain ClickHouse with no backups, so the backup status query is turned off (as in the upstream compose file). |
| `PORT` | RustFS | 9000 | S3 API port. RustFS binds [::]:9000 (dual stack). Railway healthcheck probes $PORT. |
| `RUSTFS_BUCKET` | RustFS | langwatch | Bucket for stored objects and dataset uploads. Created by the start command on every boot (idempotent). |
| `RUSTFS_ADDRESS` | RustFS | :9000 | S3 API listen address. |
| `RUSTFS_VOLUMES` | RustFS | /data | Data directory (the Railway volume). Single disk layout. |
| `RUSTFS_ACCESS_KEY` | RustFS | - | Root access key, referenced by the app and the workers as S3_ACCESS_KEY_ID. |
| `RUSTFS_SECRET_KEY` | RustFS | (secret) | Root secret key, referenced as S3_SECRET_ACCESS_KEY. |
| `RUSTFS_CONSOLE_ENABLE` | RustFS | false | Web console off: only the S3 API listens, and only on the private network. |
| `RUSTFS_OBS_LOGGER_LEVEL` | RustFS | error | Log level. |
| `NODE_ENV` | Workers | production | Runtime mode. |
| `BASE_HOST` | Workers | - | Public URL of the app, used in the links inside emails the workers send. |
| `REDIS_URL` | Workers | - | Same Redis as the app (the workers consume the job queues). |
| `S3_REGION` | Workers | - | Same region as the app. |
| `S3_ENDPOINT` | Workers | - | Same object storage as the app. |
| `ADMIN_EMAILS` | Workers | - | Same operators as the app (upstream requires it on both). |
| `DATABASE_URL` | Workers | - | Same Postgres as the app. The workers run the database upgrade on boot, and the app reports ready once it has finished. |
| `NEXTAUTH_URL` | Workers | - | Public URL of the app. |
| `SIGN_UP_MODE` | Workers | - | Same sign up policy as the app. |
| `CLICKHOUSE_URL` | Workers | - | Same ClickHouse as the app. |
| `S3_BUCKET_NAME` | Workers | - | Same bucket as the app. |
| `NEXTAUTH_SECRET` | Workers | (secret) | Must equal the app's value. |
| `S3_ACCESS_KEY_ID` | Workers | - | Same S3 access key as the app. |
| `CREDENTIALS_SECRET` | Workers | (secret) | Must equal the app's value, or the workers cannot read stored provider keys. |
| `LANGEVALS_ENDPOINT` | Workers | - | Private URL of the LangEvals evaluator service. |
| `LANGWATCH_ENDPOINT` | Workers | - | Private URL of the app, used by the workers for callbacks. |
| `S3_SECRET_ACCESS_KEY` | Workers | (secret) | Same S3 secret key as the app. |
| `LANGWATCH_NLP_SERVICE` | Workers | - | Private URL of the NLP service. |
| `LANGWATCH_NLP_INTERNAL_SECRET` | Workers | (secret) | Shared credential for the NLP service. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Workers | true | The image is Alpine based. Needed to resolve *.railway.internal names. |
| `CLICKHOUSE_BACKUP_METRICS_ENABLED` | Workers | false | No ClickHouse backups in this stack, so the backup status query is off. |
| `REDIS_URL` | Redis | - | Private-network connection string, referenced by the app and the workers. |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password (the upstream compose file runs Redis without one). |
| `PORT` | ClickHouse | 8123 | ClickHouse HTTP port, used by Railway's healthcheck (/ping). |
| `CH_CPU` | ClickHouse | 1 | CPU cores the image tunes ClickHouse for (the upstream compose limit). |
| `CH_RAM` | ClickHouse | 2Gi | Memory the image tunes ClickHouse for (the upstream compose limit). Without it the image reads the container limit, which on Railway is the whole plan allowance. Raise it for heavier trace volume. |
| `PRIVATE_HTTP_URL` | ClickHouse | - | Private-network HTTP connection string with the langwatch database, referenced by the app and the workers as CLICKHOUSE_URL. |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Generated password of the default ClickHouse user (the upstream compose file ships the published value langwatch). URL safe, because it is part of the connection string. |

## Configuration

- **Healthcheck:** `/healthz`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthcheck`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c '( until curl -sf http://127.0.0.1:9000/health >/dev/null 2>&1; do sleep 2; done; curl -s -o /dev/null -w "bucket $RUSTFS_BUCKET create: HTTP %{http_code}\n" -X PUT --aws-sigv4 "aws:amz:us-east-1:s3" --user "$RUSTFS_ACCESS_KEY:$RUSTFS_SECRET_KEY" "http://127.0.0.1:9000/$RUSTFS_BUCKET" ) & exec /entrypoint.sh rustfs'`
- **Healthcheck:** `/health`
- **Volume:** `/data`
- **Start command:** `sh -c 'cd /app/apps/worker && exec pnpm --silent run start'`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --maxmemory-policy noeviction --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/langwatch-llmops-stack)
