# Deploy Reading Tracker (Bookplate-based) on Railway

Self-hosted reading tracker and bookshelf with Open Library lookup

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-self-hosted-reading-tracker)

## About

This template deploys a Bookplate-based reading tracker: the unmodified upstream image plus a start script, with an app and Postgres 17. It is independent packaging, not the Bookplate project and not endorsed by it.

On Railway your library lives on a server you control, with your data, sign-in password and export backups.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| bookplate | `ghcr.io/onepush-dev/bookplate:4.4.3-r1` | Web service |
| Postgres | `postgres:17-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PUBLIC_URL` | bookplate | - | Public https address of the app (the Railway domain); used for cookies and email links. |
| `AUTH_SECRET` | bookplate | (secret) | Secret that signs session cookies; generated per deploy. |
| `DATABASE_URL` | bookplate | - | Postgres connection string, built from the Postgres service (private network). |
| `BOOKPLATE_OWNER_PASSWORD` | bookplate | (secret) | Password for the owner account admin@example.com, generated per deploy; the account is created on first start. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password of the bundled Postgres database, generated per deploy. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/uploads`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-self-hosted-reading-tracker)
