# Deploy Exponential on Railway

Open-source workspace for goals, projects, meetings and your AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/exponential)

## About

Exponential is an open-source workspace for running your work: projects and actions, goals and OKRs, meetings, decisions and a CRM, all linked together. AI features such as meeting summaries and semantic search are optional. This template gives you your own private install, with your data in your own database.

The template starts three services: the Exponential app, a scheduler that runs its background jobs on a timer, and Postgres with the pgvector extension for your data. Every secret is generated for you, and no API key is needed to get started. On each start the app applies any pending database migrations, so the first deploy takes a few minutes. When it is up, the app's logs show a one-time setup token: use it at your install's /setup page to become the admin. Email sign-in, OAuth and AI keys can be added later as variables on the app service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | `ghcr.io/exponential-im/exponential-app:latest` | Web service |
| scheduler | `ghcr.io/exponential-im/exponential-scheduler:latest` | Worker |
| postgres | `pgvector/pgvector:pg16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | app | 3000 | Port the app listens on |
| `AUTH_SECRET` | app | (secret) | Signs sign-in sessions. Generated for you; changing it signs everyone out. |
| `CRON_SECRET` | app | (secret) | Lets the scheduler call the app’s background jobs. Generated for you. |
| `DATABASE_URL` | app | - | Connection to the Postgres service. Set for you. |
| `NEXTAUTH_URL` | app | - | The app’s public address, used in links and sign-in. Set from the Railway domain. |
| `AUTH_LOG_SIGN_IN_CODES` | app | true | Writes the admin’s sign-in codes to the logs until you set up email. Anyone who can read the logs can sign in as the admin. |
| `DATABASE_ENCRYPTION_KEY` | app | - | Encrypts stored integration credentials. Generated for you; don’t change it, or stored credentials become unreadable. |
| `CRON_SECRET` | scheduler | (secret) | Must match the app’s CRON_SECRET. Set for you. |
| `SCHEDULER_TARGET_URL` | scheduler | - | The app’s private address, which the scheduler calls. Set for you. |
| `POSTGRES_DB` | postgres | exponential | Database name. Leave as is. |
| `DATABASE_URL` | postgres | - | Connection string the app uses. Set for you. |
| `POSTGRES_USER` | postgres | (secret) | Database user. Leave as is. |
| `POSTGRES_PASSWORD` | postgres | (secret) | Database password. Generated for you. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/exponential)
