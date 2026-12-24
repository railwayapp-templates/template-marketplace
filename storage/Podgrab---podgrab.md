# Deploy Podgrab on Railway

Self-hosted podcast manager that auto-downloads episodes

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/podgrab)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/podgrab?utm_campaign=podgrab)

![Podgrab home screen](https://raw.githubusercontent.com/INAPP-Mobile/podgrab/main/assets/screenshot.jpg)

Podgrab is a self-hosted podcast manager and archiver: it watches
the shows you follow, automatically downloads new episodes as soon
as they go live, and serves them in a built-in player. Add podcasts
through the built-in iTunes search, by direct RSS feed URL, or by
OPML import — the MP3 files land on your own volume.

**After deploy:** open the service **Variables** tab, read the
generated `PASSWORD`, and sign in with username **`podgrab`**.

What gets deployed:

- **Podgrab 1.0.0** — official upstream image, pinned by digest
- **Persistent volume at `/data`** — database in `/data/config`,
  downloaded episodes in `/data/assets`
- **Basic auth on by default** — generated password, zero-field
  deploy form
- **Healthcheck proxy** — answers Railway's `/healthz` check while
  Podgrab's own routes stay behind auth

One service, no companions: a single Go binary with an embedded
SQLite database. Upstream expects two directories — config (the
database and backups) and data (downloaded episodes and artwork) —
so this template puts both on one Railway volume at `/data` and
runs as root so the root-owned volume is writable.

When a password is set, Podgrab puts every route behind HTTP basic
auth, which leaves Railway nothing unauthenticated to healthcheck.
A tiny reverse proxy therefore owns Railway's injected port,
answers `/healthz`, and forwards everything else — the player
websocket and episode downloads included — to Podgrab internally.
Your instance is never open to the public internet.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| podgrab | [INAPP-Mobile/podgrab](https://github.com/INAPP-Mobile/podgrab) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage · **Languages:** Dockerfile, Go, Shell

[View on Railway →](https://railway.com/deploy/podgrab)
