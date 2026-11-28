# Deploy SoduWork 1.13 on Railway

SoduWork 1.13 Hub for teams and AI agents: admin at deploy, sign-up closed

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/soduwork-113)

## About

SoduWork is an open-source, self-hosted work engine for teams and their AI agents. People file requests, AI drafts acceptance criteria, an agent harness (Pi, OpenCode, Codex, Qwen Code, Kimi Code and others) does the work, a second agent reviews it, and the person who asked signs off. The Hub holds the accounts, departments, projects, requests, files and plugins, and serves the admin console; the SoduWork desktop app connects to it.

The SoduWork Hub is a Python (FastAPI) server with a web admin console, backed by PostgreSQL. A hosted Hub needs strong secrets, an admin account, public sign-up turned off, and persistent storage for uploads, the document library, repositories and runtime data. Upstream publishes no Docker image, so a template has to build it from source at a fixed release.

This template builds the Hub from the pinned v1.13.19 release, creates the admin account at deploy time, turns off public self-registration, and keeps every state folder on one volume. Postgres 18 holds the database.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SoduWork | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/soduwork/hub) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | SoduWork | 8989 | Port the Hub listens on |
| `ADMIN_PASS` | SoduWork | - | Admin password (generated). Read it here after deploy; used only when the first admin is created |
| `ADMIN_USER` | SoduWork | (secret) | Admin username, created on the first boot |
| `IM_ENABLED` | SoduWork | false | Instant-messaging ingress off until you configure it |
| `AUTH_SECRET` | SoduWork | (secret) | Signs login tokens (generated). Changing it logs everyone out |
| `REPORT_AUTO` | SoduWork | false | Automatic daily personal reports |
| `CORS_ORIGINS` | SoduWork | - | Allowed browser origins: the Hub itself and the desktop client (null) |
| `DATABASE_URL` | SoduWork | - | Postgres URL for the Hub (auto-configured, asyncpg driver) |
| `SODUWORK_ENV` | SoduWork | production | Production guardrails (strong secrets, explicit CORS) |
| `HUB_PUBLIC_URL` | SoduWork | - | Public URL of the Hub (auto-configured) |
| `JIYONG_ASSET_DIR` | SoduWork | /srv/runtime/jiyong-assets | Cloud app assets folder (on the volume) |
| `CLIENT_UPDATE_DIR` | SoduWork | /srv/app/hub-backend/client-releases | Desktop client installers folder (on the volume) |
| `DB_MIGRATION_MODE` | SoduWork | auto | Run database migrations on startup |
| `DEVICE_AUTH_COMPAT` | SoduWork | false | Legacy device registration off |
| `CONNECTOR_OAUTH_KEY` | SoduWork | (secret) | Fernet key that encrypts connector OAuth credentials (generated). Never change after first deploy |
| `LIBRARY_STORAGE_DIR` | SoduWork | uploads/library | Document library folder (under uploads on the volume) |
| `SODUWORK_CLOSE_SIGNUP` | SoduWork | true | Turn off public self-registration on the first boot (admins add users). Change it later in the admin console |
| `LIBRARY_STORAGE_BACKEND` | SoduWork | local | Document library storage (local = the volume) |
| `HUB_LOCAL_EXECUTION_ENABLED` | SoduWork | false | Run agent work on connected desktop clients or runners, not in the Hub container |
| `REPOSITORY_SYNC_INTERVAL_SECONDS` | SoduWork | 0 | GitLab/Gerrit catalog refresh interval (0 = off) |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |

## Configuration

- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** TypeScript, Shell, Dockerfile, Python, JavaScript

[View on Railway →](https://railway.com/deploy/soduwork-113)
