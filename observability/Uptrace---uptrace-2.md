# Deploy Uptrace on Railway

Open source APM for OpenTelemetry tracing, logs and metrics on ClickHouse

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/uptrace-2)

## About

Uptrace is an open-source APM built on OpenTelemetry and ClickHouse: distributed tracing, logs and metrics with dashboards and alerts in one app. This template runs Uptrace 2.2 on Railway with ClickHouse, Postgres and Redis, an admin account, a first project and its ingest token, all created at deploy time.

Uptrace is a single Go binary that serves the web UI and API and also receives OpenTelemetry data directly, so there is no separate collector to run. Telemetry goes to ClickHouse, while users, projects, dashboards and alert rules live in Postgres, and Redis serves as a cache.

On Railway this becomes:

- **Uptrace**: the official `uptrace/uptrace` image with a config file that reads every setting from Railway variables. Its public domain serves the UI and accepts OTLP over HTTP, which needs the project's DSN.
- **ClickHouse**: the stock ClickHouse 26.3 image with its own database and user for Uptrace. It is private, password-protected and stores data on a volume.
- **Postgres**: Railway's Postgres for Uptrace's metadata.
- **Redis**: Redis 8 with a password, private to the project.

The config and Dockerfile are public at [github.com/ThallesP/uptrace-on-railway](https://github.com/ThallesP/uptrace-on-railway).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| ClickHouse | `clickhouse/clickhouse-server:26.3` | Database |
| Redis | `redis:8.2` | Database |
| Uptrace | [ThallesP/uptrace-on-railway](https://github.com/ThallesP/uptrace-on-railway) (root: /uptrace) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `CLICKHOUSE_DB` | ClickHouse | uptrace | Database Uptrace stores spans, logs and metrics in. Created on first boot. |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user Uptrace connects as. Created on first boot. |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Password of that user. Generated for you; ClickHouse is only reachable inside this project. |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | ClickHouse | 1 | Lets that user manage tables and settings, which Uptrace needs to run its migrations. |
| `REDISHOST` | Redis | - | Private hostname of Redis inside this project. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis | default | Redis user Uptrace connects as. |
| `REDIS_URL` | Redis | - | Full private connection URL, for other services you add to this project. |
| `REDISPASSWORD` | Redis | (secret) | Same password, under the name Uptrace and most Redis clients read. |
| `REDIS_PASSWORD` | Redis | (secret) | Password Redis requires from every client. Generated for you. |
| `PORT` | Uptrace | 80 | Port the Uptrace UI, API and OTLP/HTTP endpoint listen on. |
| `REDISHOST` | Uptrace | - | Redis host, used as Uptrace's cache. |
| `REDISPORT` | Uptrace | - | Redis port. |
| `REDISUSER` | Uptrace | - | Redis user. |
| `REDISPASSWORD` | Uptrace | (secret) | Redis password. |
| `UPTRACE_SECRET` | Uptrace | (secret) | Secret that signs sessions and tokens. Changing it signs everyone out. |
| `CLICKHOUSE_ADDR` | Uptrace | - | ClickHouse native-protocol address over the private network. |
| `CLICKHOUSE_USER` | Uptrace | (secret) | ClickHouse user. |
| `UPTRACE_ORG_NAME` | Uptrace | My Org | Name of the organization created on first boot. You can rename it later in Uptrace. |
| `UPTRACE_SITE_URL` | Uptrace | - | Public address of Uptrace, used in links and in the DSNs it shows. |
| `CLICKHOUSE_DATABASE` | Uptrace | - | ClickHouse database for spans, logs and metrics. |
| `CLICKHOUSE_PASSWORD` | Uptrace | (secret) | ClickHouse password. |
| `UPTRACE_ADMIN_EMAIL` | Uptrace | - | Email of the admin account created on first boot. You sign in to Uptrace with it. |
| `UPTRACE_PROJECT_DSN` | Uptrace | - | Ready-made DSN for your apps: send it as the "uptrace-dsn" header to the OTLP endpoint, or pass it to an Uptrace SDK. |
| `UPTRACE_PROJECT_NAME` | Uptrace | My Project | Name of the first project, where your apps' telemetry lands. |
| `UPTRACE_PROJECT_TOKEN` | Uptrace | (secret) | Ingest token of the first project. Apps send it inside the DSN below; requests without it are refused. |
| `UPTRACE_ADMIN_PASSWORD` | Uptrace | (secret) | Password of the admin account. Generated for you; find it here after deploying. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/var/lib/clickhouse`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Observability · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/uptrace-2)
