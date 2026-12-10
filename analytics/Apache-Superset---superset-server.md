# Deploy Apache Superset on Railway

BI dashboards, charts, SQL Lab and alerts; open-source Tableau alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/superset-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/superset-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=superset)

[Apache Superset](https://github.com/apache/superset) is the open-source business intelligence platform: connect your databases and warehouses, explore data without code or write SQL in SQL Lab, and build interactive dashboards from 40+ chart types, with row-level security, roles and scheduled alerts and reports. This template runs Superset 6 from the official image as a web app and a Celery worker, on its own Postgres and Redis, with the admin created for you and drivers for Postgres, MySQL and ClickHouse built in.

- **The production layout.** Four services: **Superset** (the web app and REST API under gunicorn), **Worker** (Celery with the beat scheduler: alerts and reports, async SQL Lab queries, cache warm-up and nightly cleanup), **Postgres** (Superset's metadata: dashboards, charts, saved queries, users, encrypted connection passwords) and **Redis** (chart and query cache, dashboard filter state, SQL Lab results and the Celery queue).
- **Yours from the first second.** The database is migrated, the first admin is created from `SUPERSET_ADMIN_USERNAME` and a generated `SUPERSET_ADMIN_PASSWORD`, and roles and permissions are synced before the web app opens its port. There is no default `admin:admin`, self-registration is off, and anonymous visitors see only the login page; logins are rate-limited.
- **Secrets generated.** `SUPERSET_SECRET_KEY`, which signs sessions and encrypts the passwords of the databases you connect, is generated at deploy and shared with the Worker by reference. Upstream's public default keys are never used.
- **Drivers included.** The official image ships no database drivers at all; this one adds Postgres, MySQL/MariaDB and ClickHouse, and `SUPERSET_EXTRA_PACKAGES` installs more (Snowflake, BigQuery, Trino, DuckDB…) at boot.
- **A clear page instead of a crash loop.** If the secret key, the admin login, the database or Redis URL is malformed, or a service has too little memory, the Superset service shows a page saying what to fix and the Worker waits quietly with the reason in its logs.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.12.2-alpine` | Database |
| Worker | [two-workspaces/superset](https://github.com/two-workspaces/superset) | Worker |
| Superset | [two-workspaces/superset](https://github.com/two-workspaces/superset) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_URL` | Redis | - | Connection URL on the private network. |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated. |
| `REDIS_URL` | Worker | - | Celery queue and cache, wired to the bundled Redis; leave as is. |
| `SMTP_HOST` | Worker | - | Same as the Superset service's; leave the reference. |
| `SMTP_PORT` | Worker | - | Same as the Superset service's; leave the reference. |
| `SMTP_USER` | Worker | (secret) | Same as the Superset service's; leave the reference. |
| `DATABASE_URL` | Worker | - | Metadata database, wired to the bundled Postgres; leave as is. |
| `SMTP_PASSWORD` | Worker | (secret) | Same as the Superset service's; leave the reference. |
| `SUPERSET_ROLE` | Worker | worker | Which Superset component this service runs; leave it at worker. |
| `SMTP_MAIL_FROM` | Worker | - | Same as the Superset service's; leave the reference. |
| `CELERY_CONCURRENCY` | Worker | - | Tasks running at once; empty = 2 worker processes, or 4 threads in one process when the service has under 1.1 GB. |
| `SUPERSET_PUBLIC_URL` | Worker | - | Same as the Superset service's; leave the reference. |
| `SUPERSET_SECRET_KEY` | Worker | (secret) | Same as the Superset service's; leave the reference. |
| `SUPERSET_INTERNAL_URL` | Worker | - | Same as the Superset service's; leave the reference. |
| `SUPERSET_EXTRA_PACKAGES` | Worker | - | Same as the Superset service's; leave the reference. |
| `PORT` | Superset | 8088 | Port the web app listens on; leave it at 8088. |
| `REDIS_URL` | Superset | - | Cache, Celery queue and SQL Lab results, wired to the bundled Redis; leave as is. |
| `SMTP_HOST` | Superset | - | SMTP host for alert and report emails (Railway allows outbound SMTP on the Pro plan; use an email API's SMTP relay on port 2587 or similar otherwise). Empty = alerts run but send nothing. |
| `SMTP_PORT` | Superset | 587 | SMTP port. |
| `SMTP_USER` | Superset | (secret) | SMTP user. |
| `DATABASE_URL` | Superset | - | Metadata database, wired to the bundled Postgres; leave as is. |
| `SMTP_PASSWORD` | Superset | (secret) | SMTP password. |
| `SUPERSET_ROLE` | Superset | web | Which Superset component this service runs; leave it at web. |
| `SMTP_MAIL_FROM` | Superset | - | Sender address of alert and report emails. |
| `SUPERSET_PUBLIC_URL` | Superset | - | Public address with https://, used for links in alert and report emails. On a custom domain, set it to https://your.domain. |
| `SUPERSET_SECRET_KEY` | Superset | (secret) | Signs sessions and encrypts the passwords of the databases you connect. Generated; never change it, or saved connections stop working. |
| `SUPERSET_ADMIN_EMAIL` | Superset | admin@example.com | Email of the first admin. |
| `SUPERSET_INTERNAL_URL` | Superset | - | This service's private address, where the Worker reaches the web app; leave as is. |
| `SUPERSET_ADMIN_PASSWORD` | Superset | (secret) | Password of the first admin (12+ characters), set on the first boot only: change it later in Superset (Settings > Info). |
| `SUPERSET_ADMIN_USERNAME` | Superset | (secret) | Login of the first admin, created on the first boot only. |
| `SUPERSET_EXTRA_PACKAGES` | Superset | - | Extra Python packages installed at boot, space separated, for more database drivers (e.g. snowflake-sqlalchemy sqlalchemy-bigquery trino). Postgres, MySQL/MariaDB and ClickHouse drivers are built in. |
| `POSTGRES_DB` | Postgres | superset | Database Superset keeps its dashboards, charts, users and saved connections in. |
| `DATABASE_URL` | Postgres | - | Connection URL on the private network. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password, generated. |

## Configuration

- **Start command:** `/bin/sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --save "" --appendonly no --maxmemory 200mb --maxmemory-policy volatile-lru'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Analytics · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/superset-server)
