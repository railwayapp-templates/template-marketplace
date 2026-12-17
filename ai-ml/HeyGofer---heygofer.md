# Deploy HeyGofer on Railway

Open source Grok Bot and OpenClaw alternative with its own computer

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/heygofer)

## About

HeyGofer is an open source Grok Bot and OpenClaw alternative: an AI helper with its own computer. You text it from
Telegram or Slack, and it browses and signs in to sites, connects to Gmail, GitHub, Notion and 1,600+ apps or any MCP
server, and asks before it sends, books or pays. Website: https://heygofer.app. Source: https://github.com/KnightCodeAI/heygofer (AGPL-3.0).

The template runs the HeyGofer API and its background worker from the published image, with Railway's PostgreSQL and a
Railway bucket for files. Sign-ups are closed to everyone but the owner's address, which you enter when deploying.
Secrets are generated for you. The gofers' computers run on E2B, so add an E2B API key to let them browse. Sign in
with your address; until mail is set up, the sign-in code is in the api service's Deploy Logs. Model use runs on your
own AI provider account. Guide: https://heygofer.app/self-host

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| api | `ghcr.io/knightcodeai/bots:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| worker | `ghcr.io/knightcodeai/bots:latest` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | api | 8080 | Port the API listens on. Leave as is. |
| `SIGNUPS` | api | closed | closed: only OWNER_EMAIL can sign up. Leave as is. |
| `S3_BUCKET` | api | - | Bucket name, from the Railway bucket. Leave as is. |
| `S3_REGION` | api | - | Bucket region, from the Railway bucket. Leave as is. |
| `APP_ORIGIN` | api | - | Public address of the app. Change it if you add your own domain. |
| `E2B_API_KEY` | api | (secret) | Optional. Your E2B API key, so each bot gets its own cloud computer (e2b.dev). |
| `OWNER_EMAIL` | api | - | The email address that signs in as the owner. Sign-ups stay closed to everyone else. |
| `S3_ENDPOINT` | api | - | Bucket endpoint, from the Railway bucket. Leave as is. |
| `DATABASE_URL` | api | - | Runtime database login, built from Postgres. Leave as is. |
| `BOTS_WEB_ROOT` | api | /app/apps/web/dist | Where the web app's files are in the image. Leave as is. |
| `S3_PATH_STYLE` | api | false | false for Railway buckets; true only for an older bucket whose Credentials tab says path-style. |
| `ENCRYPTION_KEY` | api | - | Generated key that encrypts files and secrets. Keep a copy outside Railway: backups cannot be read without it. |
| `SESSION_SECRET` | api | (secret) | Generated secret that signs sign-in sessions. Leave as is. |
| `S3_ACCESS_KEY_ID` | api | - | Bucket access key, from the Railway bucket. Leave as is. |
| `COMPUTER_PROVIDER` | api | e2b | Where the gofers' computers run: e2b on Railway, which has no Docker socket. Leave as is. |
| `S3_SECRET_ACCESS_KEY` | api | (secret) | Bucket secret key, from the Railway bucket. Leave as is. |
| `DATABASE_MIGRATION_URL` | api | - | Admin database address, used to run migrations before each deploy. Leave as is. |
| `BOTS_DB_RUNTIME_PASSWORD` | api | (secret) | Generated password for the runtime database login. Leave as is. |
| `POSTGRES_DB` | Postgres | railway | Set by Railway's PostgreSQL template. Leave as is. |
| `DATABASE_URL` | Postgres | - | Set by Railway's PostgreSQL template. Leave as is. |
| `POSTGRES_USER` | Postgres | (secret) | Set by Railway's PostgreSQL template. Leave as is. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Set by Railway's PostgreSQL template. Leave as is. |
| `SIGNUPS` | worker | - | Copied from the api service. Leave as is. |
| `S3_BUCKET` | worker | - | Copied from the api service. Leave as is. |
| `S3_REGION` | worker | - | Copied from the api service. Leave as is. |
| `APP_ORIGIN` | worker | - | Copied from the api service. Leave as is. |
| `E2B_API_KEY` | worker | (secret) | Copied from the api service. Leave as is. |
| `OWNER_EMAIL` | worker | - | Copied from the api service. Leave as is. |
| `S3_ENDPOINT` | worker | - | Copied from the api service. Leave as is. |
| `DATABASE_URL` | worker | - | Copied from the api service. Leave as is. |
| `S3_PATH_STYLE` | worker | - | Copied from the api service. Leave as is. |
| `ENCRYPTION_KEY` | worker | - | Copied from the api service. Leave as is. |
| `SESSION_SECRET` | worker | (secret) | Copied from the api service. Leave as is. |
| `S3_ACCESS_KEY_ID` | worker | - | Copied from the api service. Leave as is. |
| `COMPUTER_PROVIDER` | worker | - | Copied from the api service. Leave as is. |
| `S3_SECRET_ACCESS_KEY` | worker | (secret) | Copied from the api service. Leave as is. |
| `DATABASE_MIGRATION_URL` | worker | - | Copied from the api service. Leave as is. |
| `BOTS_DB_RUNTIME_PASSWORD` | worker | (secret) | Copied from the api service. Leave as is. |

## Configuration

- **Start command:** `node apps/api/dist/main.js`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `node apps/worker/dist/main.js`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/heygofer)
