# Deploy MediaWiki on Railway

Self-hosted wiki — the software that runs Wikipedia

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mediawiki-2)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/mediawiki-1?utm_campaign=mediawiki)

![MediaWiki main page](https://raw.githubusercontent.com/INAPP-Mobile/mediawiki/main/assets/mediawiki-main-page.png)

MediaWiki is the open-source wiki software that runs Wikipedia — collaborative pages with full revision history, file uploads, and a complete API. This template ships MediaWiki 1.43.13 (LTS) pinned by digest as a single service with its database built in (SQLite on a persistent volume), so the deploy form has one field: the admin password.

One click deploys a single MediaWiki service with a persistent volume at `/data`. The SQLite database, uploads, and settings all live on the volume — no separate database service to wire up. The first boot runs a silent CLI install, so the deploy lands on a working wiki with no wizard to click through. Railway's injected `PORT` is honored on every boot, and the public URL is derived from the live domain.

What gets deployed:

- **mediawiki** — MediaWiki 1.43.13 (PHP 8.3 + Apache) with SQLite, volume `/data`
- **Admin account** — username `Admin` with the password from the deploy form; log in at Special:UserLogin

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mediawiki | [INAPP-Mobile/mediawiki](https://github.com/INAPP-Mobile/mediawiki) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MW_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** CMS · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/mediawiki-2)
