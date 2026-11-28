# Deploy Storypane on Railway

CMS with separate editor and delivery, PostgreSQL, and private media.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/storypane)

## About

A collaborative, open-source CMS for the websites you build. Give editors structured pages, live previews, shared editing, and scheduled releases. Give developers linked dev spaces for schema changes and reviewed promotion to production.

This template provisions **Storypane (editor), Delivery (published API), PostgreSQL, and a private media bucket** in your Railway workspace. Editor and delivery services use the same installation, space databases, and private storage. Each space has its own database and role. No Clerk account, SMTP service, or terminal setup is required.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Delivery | [lkuich/storypane](https://github.com/lkuich/storypane) | Web service |
| Storypane | [lkuich/storypane](https://github.com/lkuich/storypane) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Delivery | 3000 | - |
| `STORYPANE_SERVICE` | Delivery | delivery | - |
| `BETTER_AUTH_SECRET` | Delivery | (secret) | - |
| `S3_SECRET_ACCESS_KEY` | Delivery | (secret) | - |
| `PORT` | Storypane | 3000 | - |
| `AUTH_PROVIDER` | Storypane | local | - |
| `BETTER_AUTH_SECRET` | Storypane | (secret) | - |
| `S3_FORCE_PATH_STYLE` | Storypane | false | - |
| `S3_SECRET_ACCESS_KEY` | Storypane | (secret) | - |
| `STORYPANE_ADMIN_NAME` | Storypane | - | Your name, shown on the first Storypane administrator account. |
| `STORYPANE_ADMIN_EMAIL` | Storypane | - | Email you will use to sign in to Storypane. No SMTP setup is required. |
| `INSTALLATION_DB_PASSWORD` | Storypane | (secret) | - |
| `STORYPANE_ADMIN_PASSWORD` | Storypane | (secret) | Choose a unique 12–128 character password. Sign in with it after deployment, then remove the three ADMIN variables. Redeploys never reset your account. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/ready`
- **Networking:** Public domain with automatic HTTPS

**Category:** CMS · **Languages:** TypeScript, CSS, JavaScript, Shell, PLpgSQL, Astro, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/storypane)
