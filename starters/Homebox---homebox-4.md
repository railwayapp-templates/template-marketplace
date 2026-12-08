# Deploy Homebox on Railway

Self-hosted home inventory — track items, locations and warranties

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/homebox-4)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/homebox-4?utm_campaign=homebox)

![Homebox dashboard](https://raw.githubusercontent.com/INAPP-Mobile/homebox/main/assets/homebox-dashboard.png)

Homebox is the inventory and organization system built for the home user — track where things are, when you bought them, whether they're still under warranty, and what's attached to them. One click deploys it as a single service with a persistent volume.

Homebox is a single Go binary with SQLite — no database companion to pay for or maintain. This template wraps the maintained upstream image (`sysadminsmedia/homebox` v0.27.1, the continuation of the archived hay-kot/homebox), pinned by digest.

What gets deployed:

- **Homebox** — the app service, image pinned by digest, volume at `/data` (SQLite database + uploads)
- **One generated form field** — the API-key pepper (`HBOX_AUTH_API_KEY_PEPPER`), required since v0.26; the binary refuses to start without it
- **Boot-derived wiring** — the web port is mapped from Railway's injected `$PORT` and the public hostname from `RAILWAY_PUBLIC_DOMAIN` on every boot

Register the first account on the public URL — it becomes the admin — then set `HBOX_OPTIONS_ALLOW_REGISTRATION=false` to close signup.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| homebox | [INAPP-Mobile/homebox](https://github.com/INAPP-Mobile/homebox) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `HBOX_AUTH_API_KEY_PEPPER` | (secret) |

## Configuration

- **Healthcheck:** `/api/v1/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Starters · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/homebox-4)
