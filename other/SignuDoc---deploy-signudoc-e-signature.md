# Deploy SignuDoc on Railway

Self-hosted e-signature app to send, sign and seal PDFs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-signudoc-e-signature)

## About

This template runs SignuDoc, an MIT-licensed self-hosted e-signature app, as independent community packaging of NYLLON-SOFTWARE/SignuDoc v0.5.2 at commit 24ecc5d (Copyright 2026 Nyllon Software). It is not affiliated with or endorsed by SignuDoc, Nyllon Software, or DocuSign.

SignuDoc is an MIT-licensed e-signature app you can run yourself, so the PDFs and signatures stay in infrastructure you control.

Railway provisions both services, wires the database connection, gives you an HTTPS domain, and restarts the app if its health check at /api/auth/ok fails.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| signudoc | `ghcr.io/onepush-dev/signudoc:0.5.2` | Web service |
| postgres | `postgres:17-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `APP_URL` | signudoc | - | Public HTTPS address for links, auth callbacks and emails; update it if you add a custom domain |
| `SETUP_TOKEN` | signudoc | (secret) | Generated secret the first-run /setup page asks for, so nobody else can claim the install |
| `DATABASE_URL` | signudoc | - | Postgres connection string, built from the bundled postgres service |
| `BETTER_AUTH_SECRET` | signudoc | (secret) | Generated key that signs sessions and encrypts the sealing key; keep it stable |
| `RETENTION_JOB_SECRET` | signudoc | (secret) | Generated secret that closes the daily cleanup route to everyone but the built-in scheduler |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated Postgres superuser password |

## Configuration

- **Healthcheck:** `/api/auth/ok`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-signudoc-e-signature)
