# Deploy OarChat on Railway

Open-source Rust Slack alternative with unlimited seats and Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/oarchat)

## About

OarChat is an open-source (AGPLv3), self-hosted Slack alternative built with a single-binary Rust server (~30 MB idle RAM) and PostgreSQL. It provides channels, threads, direct messages, full-text search, file sharing, SSO, unlimited seats, and 1-click Slack and Mattermost export migration, paired with native desktop (macOS, Windows, Linux) and mobile apps.

Hosting OarChat requires only two lightweight services: the prebuilt multi-arch OarChat Rust container (`ghcr.io/oarchat/oarchat:1.0.5`) and a PostgreSQL database connected over Railway's private network. This template automatically provisions PostgreSQL, attaches a persistent `/data/files` volume for uploaded attachments, generates a unique 64-character hex `JWT_SECRET`, exposes HTTPS over port `8091` with `/readyz` healthchecks, and enables `OARCHAT_SELF_HOSTED=true` and `DB_MANAGED_CONFIG=true` so your workspace boots cleanly without manual environment setup.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OarChat | `ghcr.io/oarchat/oarchat:1.0.5` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | OarChat | 8091 | HTTP port the OarChat Rust server listens on. |
| `APP_ENV` | OarChat | production | Runtime environment mode (production). |
| `FILES_DIR` | OarChat | /data/files | Mount path for uploaded workspace attachments and avatars. |
| `JWT_SECRET` | OarChat | (secret) | Auto-generated 64-character hex signing secret for session tokens. |
| `APP_BASE_URL` | OarChat | - | Public HTTPS URL of your OarChat workspace. |
| `DATABASE_URL` | OarChat | - | Private PostgreSQL connection string wired to the Postgres service. |
| `STORAGE_BACKEND` | OarChat | local | File upload storage backend (local volume or optional S3/R2). |
| `DB_MANAGED_CONFIG` | OarChat | true | Allows dynamic workspace and mail configuration from the Ops Console. |
| `OARCHAT_ADMIN_BIND` | OarChat | 127.0.0.1:9091 | Loopback bind address for the isolated Ops Console. |
| `OARCHAT_SELF_HOSTED` | OarChat | true | Enables AGPLv3 self-hosted mode with unlimited seats and local storage. |
| `PUBLIC_API_BASE_URL` | OarChat | - | Public HTTPS base URL used by desktop and mobile clients. |
| `TRUSTED_PROXY_CIDRS` | OarChat | 100.64.0.0/10,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,127.0.0.1/32 | Internal proxy CIDRs allowed to forward client IP headers. |
| `TRUST_PROXY_HEADERS` | OarChat | true | Trusts forwarded client IP and HTTPS headers from Railway edge proxy. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/files`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/oarchat)
