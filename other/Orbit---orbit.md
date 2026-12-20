# Deploy Orbit on Railway

Open-source Linear, Notion and Slack in one workspace, on Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/orbit)

## About

Orbit is an open-source workspace from coolLabs, the team behind Coolify. It combines tasks like Linear, docs like Notion, and chat like Slack in one fast app with one sidebar, one search and one set of members. It is Apache 2.0 licensed and includes an MCP server, so AI clients can read your projects and tasks.

Orbit is a single Rust binary that serves both the API and the web app. This template runs the official Orbit image with Railway Postgres as the database and a volume for attachments and backups. On first deploy, a pre-deploy step creates a dedicated `orbit` database with the locale Orbit requires. Railway's proxy handles HTTPS, and Orbit is configured to trust it. Railway checks Orbit's `/health/ready` endpoint, which reports on the database, migrations, scheduler and storage, before sending traffic to a new deploy. The setup link appears once in the deploy logs. Open it to create the root account, then your first workspace and project. Upgrades are an image tag change, and Orbit takes a verified backup before any migration that can’t be undone.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| orbit | `ghcr.io/coollabsio/orbit:0.6` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `ORBIT_PORT` | orbit | 8080 | HTTP port Orbit listens on. |
| `PG_ADMIN_URL` | orbit | - | Admin connection the pre-deploy step uses to create the `orbit` database. |
| `ORBIT_APP_KEY` | orbit | - | Encrypts saved secrets and backups (base64 of 32 bytes, generated). Copy it to a password manager after deploying; without it backups cannot be restored. |
| `DB_BOOTSTRAP_SQL` | orbit | CREATE DATABASE orbit TEMPLATE template0 ENCODING 'UTF8' LOCALE_PROVIDER builtin BUILTIN_LOCALE 'C.UTF-8' LOCALE 'C.UTF-8' | SQL run by the pre-deploy step; harmless once the database exists. |
| `ORBIT_BACKUPS_PATH` | orbit | /var/lib/orbit/backups | Keeps backups on the service's single volume. |
| `ORBIT_DATABASE_URL` | orbit | - | Orbit's own Postgres database, created on first deploy with the locale Orbit requires. |
| `ORBIT_PUBLIC_ORIGIN` | orbit | - | Public URL of the instance. Change it if you add a custom domain. |
| `ORBIT_TRUSTED_PROXIES` | orbit | 127.0.0.1/32,100.64.0.0/10 | Railway's edge and healthcheck networks, so Orbit accepts HTTPS from the proxy. Do not widen to 0.0.0.0/0. |
| `POSTGRES_DB` | Postgres | railway | Default database created on first start (Orbit uses its own orbit database) |
| `DATABASE_URL` | Postgres | - | Admin connection URL; Orbit’s pre-deploy step uses it to create the orbit database |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser name |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated for each deploy |

## Configuration

- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/orbit`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/orbit)
