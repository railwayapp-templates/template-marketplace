# Deploy Artalk on Railway

Artalk — self-hosted comments for blogs and sites

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/artalk-1)

## About

Artalk is a self-hosted comment system for blogs and websites: a 40 KB embeddable widget, an admin moderation sidebar, multi-site support, spam protection, and notifications — your comments live on infrastructure you control, not a third-party service. One click deploys the official image (artalk/artalk-go v2.10.1, MIT) as a single service with an embedded SQLite database. The deploy form has one generated field — an admin password — and nothing else to fill in. On first boot the admin account (`admin` / `admin@example.com` + your generated password) and the default site ("Artalk Blog") are created automatically; log in and embed the widget on your blog with three lines of JavaScript.

Artalk runs as one Go-binary service from the official image, pinned by digest. The config, SQLite database, and uploads live on a Railway volume (`/data`) and survive redeploys. The binary boots in about a second and runs in well under 256 MB, so it fits easily on the Hobby plan with no companion services. Railway's injected `PORT` is mapped onto the server via `ATK_PORT` on every boot, and the healthcheck is `/api/v2/version` (unauthenticated, 200). The stock image hardcodes `--port 23366`, which Railway never routes to — the other Artalk template on the marketplace sits at 0% health for exactly that reason; this wrapper fixes it. (The `--port` CLI flag is a dead flag in Artalk v2 — registered but never read — so `ATK_PORT` is the only mechanism that moves the listen port.)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| artalk | [INAPP-Mobile/artalk](https://github.com/INAPP-Mobile/artalk) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ATK_ADMIN_USERS_0_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/v2/version`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** CMS · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/artalk-1)
