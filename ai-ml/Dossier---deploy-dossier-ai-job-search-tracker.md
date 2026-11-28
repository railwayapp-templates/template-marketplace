# Deploy Dossier on Railway

Self-hosted AI job search: CVs, cover letters, applications

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-dossier-ai-job-search-tracker)

## About

This template deploys Dossier, a self-hosted AI job search workspace, with Postgres 18 and a /data volume for nightly backups.

Dossier is open-source under AGPL-3.0, so you can inspect, run, and modify the code.

The AI is the one part you still pay for. Hosted model providers bill you for API usage, separate from Railway's hosting fee.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Dossier | `ghcr.io/onepush-dev/dossier:1.10.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | Dossier | UTC | Time zone for nightly backups (run at 03:00 local). Default UTC. |
| `PORT` | Dossier | 3000 | Port the Next.js server listens on and Railway routes to (3000). |
| `HOSTNAME` | Dossier | :: | Bind address; :: listens on IPv4 and IPv6 for Railway networking. |
| `DATABASE_URL` | Dossier | - | Postgres connection string, referenced from the Postgres service. |
| `DOSSIER_AI_KEY` | Dossier | - | Optional. API key for DOSSIER_AI_PROVIDER (OpenAI by default; Anthropic or Mistral). Leave empty to run without AI or add it later in Settings. |
| `DOSSIER_SECRET` | Dossier | (secret) | Signs sessions and encrypts stored API keys; generated per deploy. Changing it signs you out. |
| `DOSSIER_AI_MODEL` | Dossier | gpt-4o-mini | Default model for the AI provider (gpt-4o-mini). Overridable in Settings. |
| `DOSSIER_DATA_DIR` | Dossier | /data | Where backups and export zips are written; on the /data volume. |
| `DOSSIER_TELEMETRY` | Dossier | off | Daily anonymous usage ping: off by default in this template. |
| `DOSSIER_PUBLIC_URL` | Dossier | - | Public HTTPS address of Dossier, used for the Google OAuth redirect. |
| `DOSSIER_AI_PROVIDER` | Dossier | openai | Default AI provider: openai, anthropic, mistral, local or lmstudio. |
| `DOSSIER_JOBS_SOURCE` | Dossier | freehire | Default job search source; freehire needs no key (jsearch, adzuna, off also work). |
| `DOSSIER_LOGIN_PASSWORD` | Dossier | (secret) | Your sign-in password, generated per deploy. Hashed to argon2id at start; change it and redeploy to rotate. |
| `DOSSIER_AI_TIMEOUT_SECONDS` | Dossier | 120 | Max seconds one AI call may take (120 for hosted models). |
| `DOSSIER_BACKUP_RETENTION_DAYS` | Dossier | 14 | Days of nightly backups kept on the volume (14). |
| `POSTGRES_DB` | Postgres | railway | Database created on first start (railway). |
| `DATABASE_URL` | Postgres | - | Private connection string other services reference. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser name (postgres). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated per deploy. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-dossier-ai-job-search-tracker)
