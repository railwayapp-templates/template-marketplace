# Deploy Dainiki on Railway

Deploy and host Dainiki, a local-first Markdown journal, with Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dainiki-1)

## About

Dainiki is a quiet, text-only, local-first daily journal for the web. Entries are
plain Markdown files stored in the browser's Origin Private File System. It works
offline, requires no account for local use, and never locks your writing into a
database. Optional end-to-end encrypted sync is available with a paid
subscription.

This template deploys the Rust/Topcoat web app and a Postgres database. The app
serves the journal UI and the optional account, billing, and encrypted-sync APIs.
Postgres stores accounts, sessions, and opaque sync metadata.

Your journal entries stay on your device. No volume is required for the app, and
the server never sees plaintext entries when sync is enabled.

The template pre-fills the Postgres and app variables. After deploying, open the
generated Railway domain. You can start writing immediately without an account. To use encrypted sync, create an account and
verify your email. This template uses `AUTH_EMAIL_MODE=log`, so the verification
link appears in the `dainiki` service's deploy logs. Set `AUTH_EMAIL_MODE=resend`
with a `RESEND_API_KEY` to send real email.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| dainiki | `ghcr.io/mrsheerluck/smbl-dainiki:latest` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `PORT` | dainiki | 3000 |
| `SYNC_STORAGE` | dainiki | disabled |
| `AUTH_EMAIL_MODE` | dainiki | log |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/dainiki-1)
