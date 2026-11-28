# Deploy SoduWork on Railway

Self-hosted Hub where teams and their AI agents share work

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/soduwork)

## About

SoduWork is an open-source, self-hosted engine for teams and their AI agents. A central Hub keeps issues, plugins, chat history, a shared library and model settings, while the SoduWork desktop client runs agents (Pi, Codex, Claude Code and more) on each person's machine and reports back to the Hub.

This template runs the SoduWork Hub, built from the official `ops/self-host/Dockerfile`, next to a Railway PostgreSQL database. The Hub serves the admin console and the API on one public HTTPS domain. Uploads, the library, workspaces and repository mirrors are kept on a Railway volume mounted at `/data`, so they survive redeploys. The admin password, signing secret and connector encryption key are generated for you at deploy time. After the first deploy, open the domain, sign in as `admin` with the `ADMIN_PASS` value from the SoduWork service's Variables tab, add a model provider under Model catalog, then point the desktop clients of your team at the same address.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| SoduWork | [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) (branch: main) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | SoduWork | 8989 | Port the SoduWork Hub listens on. |
| `ADMIN_PASS` | SoduWork | - | Password of the first super admin (generated; used only when the users table is empty). |
| `ADMIN_USER` | SoduWork | (secret) | Username of the first super admin. |
| `AUTH_SECRET` | SoduWork | (secret) | Signing key for login tokens. |
| `REPORT_AUTO` | SoduWork | false | Automatic daily reports off. |
| `CORS_ORIGINS` | SoduWork | - | Origins allowed to call the Hub (null is used by the desktop client). |
| `DATABASE_URL` | SoduWork | - | Async PostgreSQL connection string for the Hub. |
| `SODUWORK_ENV` | SoduWork | production | Production mode: strong secrets and PostgreSQL are enforced. |
| `HUB_PUBLIC_URL` | SoduWork | - | Public HTTPS address of the Hub. |
| `JIYONG_ASSET_DIR` | SoduWork | /data/runtime/jiyong-assets | Asset folder on the volume. |
| `CLIENT_UPDATE_DIR` | SoduWork | /srv/app/hub-backend/client-releases | Folder for desktop client update packages (on the volume). |
| `DB_MIGRATION_MODE` | SoduWork | auto | Run database migrations at start. |
| `DEVICE_AUTH_COMPAT` | SoduWork | false | Legacy device auth off (required in production). |
| `SODUWORK_DATA_ROOT` | SoduWork | /data/runtime | Runtime data folder on the volume. |
| `CONNECTOR_OAUTH_KEY` | SoduWork | (secret) | Fernet key that encrypts connector OAuth tokens. |
| `LIBRARY_STORAGE_DIR` | SoduWork | uploads/library | Library folder (inside the volume). |
| `LIBRARY_STORAGE_BACKEND` | SoduWork | local | Store library files on the volume. |
| `HUB_LOCAL_EXECUTION_ENABLED` | SoduWork | false | Agents run in desktop clients, not on the Hub. |
| `REPOSITORY_SYNC_INTERVAL_SECONDS` | SoduWork | 0 | Repository catalog auto sync off. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "for d in uploads downloads client-releases workspaces releases; do mkdir -p /data/$d && rm -rf /srv/app/hub-backend/$d && ln -s /data/$d /srv/app/hub-backend/$d; done; mkdir -p /data/repos /data/runtime && rm -rf /srv/app/repos && ln -s /data/repos /srv/app/repos && cd /srv/app/hub-backend && exec python -m uvicorn app.main:app --host 0.0.0.0 --port 8989"`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** JavaScript, Python, CSS, HTML, Shell, NSIS, PowerShell, TypeScript, Dockerfile, Batchfile, Mako

[View on Railway →](https://railway.com/deploy/soduwork)
