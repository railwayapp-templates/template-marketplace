# Deploy Navidrome on Railway

Self-host Navidrome — your own music streaming server

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/navidrome-4)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/navidrome-4?utm_campaign=navidrome)

![Navidrome web player](https://raw.githubusercontent.com/INAPP-Mobile/navidrome/main/assets/navidrome-ui.png)

Navidrome is a self-hosted personal music streaming service — your own Spotify for the music you already own. This template ships Navidrome 0.65.0 (GPL-3.0) pinned by digest as a single service with its database and music library on a persistent volume — no companion database, no setup wizard, and the deploy form has zero fields.

One click deploys a single Navidrome service with a persistent volume at `/data`. The first boot seeds one tagged sample track into the music folder, so the library has something to scan and play immediately; add your own music to the same folder and hit scan. The first account you create in the web UI becomes the admin — there is no email step and no separate setup wizard. Railway's injected `PORT` is mapped onto Navidrome's `ND_PORT` on every boot, and the public URL is derived from the live domain.

What gets deployed:

- **navidrome** — Navidrome 0.65.0 (single Go binary, SQLite) with volume `/data`

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| navidrome | [INAPP-Mobile/navidrome](https://github.com/INAPP-Mobile/navidrome) | Web service |

## Configuration

- **Healthcheck:** `/app/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/navidrome-4)
