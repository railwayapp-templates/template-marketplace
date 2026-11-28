# Deploy KaraKeep | (Just Updated) Bookmark Manager and Read-Later App, Pocket Alternative, Admin Preset on Railway

KaraKeep self-hosted bookmark manager and read-later app with REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/karakeep-or-just-updated-bookmark-manage)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin login, the session signing key, the search key and the browser token are generated at deploy time, Meilisearch and a headless Chrome run beside the app, and public sign-up is closed once the admin exists. KaraKeep is an open-source, self-hosted bookmark manager and read-later app, a Pocket alternative: save links, notes and images, search them in full text, archive pages and read them later.

This template runs three services: **karakeep** (the web app and its REST API on one public domain, with a volume at `/data` for the database, archived pages and assets), **search** (Meilisearch with a volume at `/meili_data` for the full-text index) and **chrome** (a headless Chrome the app drives over the private network to crawl pages and take screenshots). Bookmarks and settings live in the `/data` volume, so they survive redeploys of any service.

**Ready from boot.** Stock KaraKeep leaves sign-up open, so the first stranger to reach a fresh public URL becomes the owner. This template creates the administrator named by the generated `ADMIN_EMAIL` and `ADMIN_PASSWORD` on first boot, on a loopback-only server before the public port opens, and from then on runs with sign-up disabled. The account exists once and a redeploy does not repeat it.

**Using it.** Sign in to the web interface at the public URL with the same email and password. For the API, exchange the email and password for an API key with the `apiKeys.exchange` call and send the key as a Bearer header; then `POST /api/v1/bookmarks` saves a link. Uploading assets, AI tagging and summaries need an inference provider key such as `OPENAI_API_KEY`, added as a variable on the karakeep service; everything else works without one.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `karakeep` service)
- Private URL: `http://karakeep.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `karakeep` service
- Auth: `POST /api/trpc/apiKeys.exchange` with a JSON body `{"json":{"keyName","email","password"}}` returns an API key under `result.data.json.key`; send it as `Authorization: Bearer $KEY`. A write without a key or with a wrong key answers `401`, and sign-up answers `403`.
- Health: `GET /api/health` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| search | `getmeili/meilisearch:v1.36.0@sha256:203a0854738be101bfdada825ac3cbf95e5681bc849757b6bc199e4cfae98faa` | Database |
| chrome | `ghcr.io/browserless/chromium:v2.55.0` | Worker |
| karakeep | `ghcr.io/bon5co/karakeep-railway:0.34.1@sha256:f520e45ee979a560ada1251fcedfecb9e4a953ce971232d39067a4c8a4c60b68` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `TOKEN` | chrome | (secret) |
| `ADMIN_PASSWORD` | karakeep | (secret) |
| `NEXTAUTH_SECRET` | karakeep | (secret) |

## Configuration

- **Start command:** `/bin/meilisearch --http-addr [::]:7700 --no-analytics`
- **Volume:** `/meili_data`
- **Start command:** `/bin/sh -c 'HOST=:: PORT=3000 exec ./scripts/start.sh'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/karakeep-or-just-updated-bookmark-manage)
