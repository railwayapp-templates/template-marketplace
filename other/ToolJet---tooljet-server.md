# Deploy ToolJet on Railway

ToolJet CE low-code internal tools + Postgres/PostgREST, admin set at boot.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tooljet-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tooljet-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=tooljet)

[ToolJet](https://github.com/ToolJet/ToolJet) is an open-source low-code platform for building internal tools: drag together admin panels, dashboards, CRUD apps and approval flows on top of your databases and APIs, with JavaScript and Python where you need them and a built-in database for your own tables. This template runs ToolJet Community Edition (the official image, pinned to an LTS release) with its own Postgres and PostgREST, and creates the first administrator for you on the first boot.

- **Yours from the first second.** A fresh ToolJet lets its first visitor create the workspace and become its administrator. Here the administrator is created from `TOOLJET_ADMIN_EMAIL` and the generated `TOOLJET_ADMIN_PASSWORD` on a private port before the public one opens, and public sign-up is off (`DISABLE_SIGNUPS=true`): the admin invites people.
- **Three services.** ToolJet (server and web app, with its job queue's Redis bundled inside), Postgres for ToolJet's own data and for ToolJet Database, and PostgREST, which ToolJet Database queries go through. Everything is kept in Postgres on a Railway volume, so apps, data sources and tables survive redeploys and upgrades.
- **Secrets generated.** The lockbox key that encrypts data source credentials, the cookie secret and the PostgREST secret are generated at deploy.
- **A clear page instead of a crash loop.** If a secret or the admin login is malformed, a database variable is missing, or the service has less than 0.5 GB of memory, the service shows a page that says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ToolJet | [two-workspaces/tooljet](https://github.com/two-workspaces/tooljet) | Web service |
| PostgREST | `postgrest/postgrest:v12.0.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | ToolJet | 3000 | Port ToolJet listens on; leave it at 3000. |
| `PG_DB` | ToolJet | - | Database for ToolJet's own data; leave as is. |
| `PG_HOST` | ToolJet | - | Postgres host, wired to the bundled Postgres; leave as is. |
| `PG_PASS` | ToolJet | - | Postgres password; leave as is. |
| `PG_PORT` | ToolJet | 5432 | Postgres port; leave as is. |
| `PG_USER` | ToolJet | (secret) | Postgres user; leave as is. |
| `PGRST_HOST` | ToolJet | - | PostgREST address, wired to the bundled PostgREST service; leave as is. |
| `TOOLJET_DB` | ToolJet | tooljet_db | Database behind ToolJet Database (the built-in tables), created on the first boot; leave as is. |
| `TOOLJET_HOST` | ToolJet | - | Public address of ToolJet, with https://. On a custom domain, set it to https://your.domain. |
| `DISABLE_SIGNUPS` | ToolJet | true | Public sign-up stays closed; the admin invites users. Set false to let anyone with the link sign up. |
| `SECRET_KEY_BASE` | ToolJet | (secret) | Signs session cookies (128 hex characters). Generated; changing it signs everyone out. |
| `TOOLJET_DB_HOST` | ToolJet | - | ToolJet Database host; leave as is. |
| `TOOLJET_DB_PASS` | ToolJet | - | ToolJet Database password; leave as is. |
| `TOOLJET_DB_PORT` | ToolJet | 5432 | ToolJet Database port; leave as is. |
| `TOOLJET_DB_USER` | ToolJet | (secret) | ToolJet Database user; leave as is. |
| `PGRST_JWT_SECRET` | ToolJet | (secret) | Shared with PostgREST; leave as is. |
| `LOCKBOX_MASTER_KEY` | ToolJet | - | Encrypts data source credentials (64 hex characters). Generated; never change it, or saved credentials can't be read. |
| `TOOLJET_ADMIN_EMAIL` | ToolJet | admin@example.com | Email (login) of the first super admin, created on the first boot only. |
| `TOOLJET_ADMIN_PASSWORD` | ToolJet | (secret) | Password of the first super admin (12+ characters), set on the first boot only: change it in ToolJet afterwards. |
| `TOOLJET_WORKSPACE_NAME` | ToolJet | My workspace | Name of the first workspace, created with the admin. |
| `DISABLE_TOOLJET_TELEMETRY` | ToolJet | true | Stops the daily user-count ping to ToolJet's servers. Set false to send it. |
| `PGRST_DB_URI` | PostgREST | - | ToolJet Database connection; leave as is. |
| `PGRST_LOG_LEVEL` | PostgREST | info | PostgREST log level. |
| `PGRST_JWT_SECRET` | PostgREST | (secret) | Generated secret ToolJet signs its PostgREST requests with. |
| `PGRST_SERVER_HOST` | PostgREST | * | Listen on IPv4 and IPv6 (Railway's private network); leave as is. |
| `PGRST_SERVER_PORT` | PostgREST | 3001 | Private port; leave as is. |
| `PGRST_DB_PRE_CONFIG` | PostgREST | postgrest.pre_config | Settings function ToolJet creates; leave as is. |
| `POSTGRES_DB` | Postgres | tooljet_production | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/tooljet-server)
