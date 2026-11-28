# Deploy Metabase BI Dashboards (Postgres) on Railway

Open-source BI: SQL and no-code questions, dashboards, alerts. Postgres DB.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/metabase-65-bi-dashboards-postgres)

## About

Metabase is an open-source business intelligence tool: connect your databases, ask questions with SQL or a no-code query builder, and share dashboards, alerts and embedded charts. This community template runs Metabase 65 (open-source edition) with PostgreSQL as its application database and creates the administrator for you on first start.

Metabase is a Java application. It stores its own data (users, questions, dashboards, saved connection details) in an application database; the embedded H2 file database is meant for trials only, so this template uses PostgreSQL 18 from the start. Connection passwords for your data sources are encrypted with a generated key. On first start the launcher completes Metabase's setup with your administrator email and a generated password before the site goes live, so nobody else can claim the instance through the setup wizard. The Java heap is sized from the service's memory limit, so the same template runs on small and large plans.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Metabase | [baranberkay96/metabase-railway](https://github.com/baranberkay96/metabase-railway) (branch: main) (root: /services/metabase) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres (Metabase application database). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Metabase | 3000 | Port Metabase listens on (domain and healthcheck). |
| `MB_DB_HOST` | Metabase | - | Postgres host on the private network. |
| `MB_DB_PASS` | Metabase | - | Application database password. |
| `MB_DB_PORT` | Metabase | 5432 | Postgres port. |
| `MB_DB_TYPE` | Metabase | postgres | Application database type (Postgres, never the embedded H2). |
| `MB_DB_USER` | Metabase | (secret) | Application database user. |
| `MB_SITE_URL` | Metabase | - | Public URL used in links and emails. Update for a custom domain. |
| `MB_DB_DBNAME` | Metabase | - | Application database name. |
| `JAVA_TIMEZONE` | Metabase | UTC | JVM time zone (report timestamps). |
| `MB_JETTY_PORT` | Metabase | 3000 | Metabase web server port. |
| `METABASE_SITE_NAME` | Metabase | Metabase | Site name set during the automatic setup. |
| `METABASE_AUTO_SETUP` | Metabase | true | Create the administrator automatically (recommended). false = first visitor runs the setup wizard. |
| `MB_CHECK_FOR_UPDATES` | Metabase | true | Show a notice when a newer Metabase version exists. |
| `METABASE_ADMIN_EMAIL` | Metabase | admin@example.com | Login email of the administrator created on first start (your own address works best). |
| `METABASE_ADMIN_PASSWORD` | Metabase | (secret) | Administrator password, applied on first start only. Change it later in Account settings. |
| `MB_ANON_TRACKING_ENABLED` | Metabase | false | Anonymous usage statistics to Metabase. |
| `MB_ENCRYPTION_SECRET_KEY` | Metabase | (secret) | Encrypts saved database credentials in the app DB. Never change or lose it. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Tags:** metabase, bi, business-intelligence, dashboards, analytics · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/metabase-65-bi-dashboards-postgres)
