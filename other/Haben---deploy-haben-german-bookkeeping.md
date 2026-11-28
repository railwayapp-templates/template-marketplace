# Deploy Haben on Railway

Self-hosted German bookkeeping with ELSTER, e-invoices and GoBD

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-haben-german-bookkeeping)

## About

This template deploys Haben, a self-hosted open-source bookkeeping app for German freelancers and small GmbH or UG companies (upstream: Beta).

Haben is an open-source German bookkeeping app for freelancers and small GmbH or UG companies. The app and docs are in German. Independent community packaging of the unmodified upstream images; not affiliated with or endorsed by the Haben project.

Railway handles HTTPS, volumes and private networking. Upstream restic and Caddy are not included; use Railway volume backups and pg_dump copies. Store HABEN_ENCRYPTION_KEY separately, because without it stored ELSTER certificates, PINs and bank credentials cannot be decrypted after a restore.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| haben | `ghcr.io/onepush-dev/haben:0.6.5` | Web service |
| haben-db | `ghcr.io/onepush-dev/haben-db:0.6.5` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | haben | - | Postgres connection string for the app, built from the haben-db service's private address and generated password. |
| `BETTER_AUTH_URL` | haben | - | Public HTTPS address of this app (Railway domain). Passkeys are bound to this address; update it if you add a custom domain. |
| `HABEN_SETUP_CODE` | haben | - | Generated one-time code you enter on /setup to create the owner account. Unused after the first account exists. |
| `BETTER_AUTH_SECRET` | haben | (secret) | Generated secret that signs login sessions. Keep it stable. |
| `HABEN_ENCRYPTION_KEY` | haben | - | Generated 32-byte base64 key that encrypts the ELSTER certificate, bank and API credentials. Back it up separately; without it stored credentials cannot be decrypted. |
| `POSTGRES_PASSWORD` | haben-db | (secret) | Generated password for the haben database user. The app reads it through DATABASE_URL. |

## Configuration

- **Healthcheck:** `/api/auth/ok`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/haben`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-haben-german-bookkeeping)
