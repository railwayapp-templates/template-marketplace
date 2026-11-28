# Deploy BookOrbit on Railway

Self-hosted ebook library and reader with Kobo, KOReader and OPDS sync

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-bookorbit-ebook-library)

## About

BookOrbit is an open-source, self-hosted library for ebooks, PDFs, comics and audiobooks, with Kobo, KOReader and OPDS sync. It suits readers who want their own library.

BookOrbit is an open-source, AGPL-3.0 licensed library and reading platform for ebooks, PDFs, comics and audiobooks, and this template runs the upstream 3.6.0 release on Railway with a pgvector Postgres 18 database next to it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:0.8.7-pg18-trixie` | Database |
| BookOrbit | `ghcr.io/onepush-dev/bookorbit:3.6.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the postgres superuser (generated, 32 chars) |
| `APP_URL` | BookOrbit | - | Public HTTPS address of BookOrbit, used in emails and Kobo sync links |
| `JWT_SECRET` | BookOrbit | (secret) | Secret that signs BookOrbit login tokens (generated, 64 chars) |
| `DATABASE_URL` | BookOrbit | - | Connection string to the bundled pgvector Postgres 18 service |
| `SETUP_BOOTSTRAP_TOKEN` | BookOrbit | (secret) | One-time token pasted on the setup page to create the owner account |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-bookorbit-ebook-library)
