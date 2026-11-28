# Deploy Dossier on Railway

Self-hosted job search with tailored resumes, cover letters, and tracking.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dossier-3)

## About

Dossier is an open-source, self-hosted job search app. It keeps one career profile, reads each job posting, drafts a tailored resume and cover letter from facts you actually have, and tracks every application from draft to offer. Sign in with one password, and keep your data in your own PostgreSQL database. Licensed AGPL-3.0.

Hosting Dossier on Railway takes two services: the official Dossier image and a Railway-managed PostgreSQL database. One volume at `/data` keeps nightly JSON backups and export files across redeploys. On every boot the app applies its Prisma migrations, seeds the built-in resume themes, and serves the web UI on port `3000`; health is reported at `/api/health` only when the database answers. Dossier expects an argon2id password hash, which Railway cannot compute, so the template's start command hashes the plain password you set in the service variables before the app starts. AI, job sources, Gmail, and Calendar are configured in the app after first sign-in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Dossier | `ghcr.io/aientech/dossier:v1.15.2` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | Dossier | Asia/Jakarta | Optional. Time zone for the 03:00 nightly backup and dates written into documents. Change to the deployer's zone. |
| `PORT` | Dossier | 3000 | Required. Port Dossier listens on; must match the public networking port. |
| `DATABASE_URL` | Dossier | - | Required. Railway-managed PostgreSQL, over the private network. |
| `DOSSIER_SECRET` | Dossier | (secret) | Required. At least 32 random characters. Signs sessions and encrypts saved API keys; never change it after first start. |
| `DOSSIER_PUBLIC_URL` | Dossier | - | Recommended. Public HTTPS address, used for Google OAuth redirects, MCP links, and notification links. |
| `DOSSIER_ADMIN_PASSWORD` | Dossier | (secret) | Required. Plain sign-in password, hashed at container start. Replace with your own before deploying, or copy this value from Railway after deploy. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `/bin/sh -c 'export DOSSIER_PASSWORD="$(printf "%s" "$DOSSIER_ADMIN_PASSWORD" | hash-password 2>/dev/null)"; unset DOSSIER_ADMIN_PASSWORD; exec ./start.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/dossier-3)
