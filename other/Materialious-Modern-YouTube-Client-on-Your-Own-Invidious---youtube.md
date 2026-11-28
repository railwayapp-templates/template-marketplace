# Deploy Materialious | Modern YouTube Client on Your Own Invidious on Railway

Material Design YouTube client with your own Invidious backend

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/youtube)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/youtube?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=materialious)

[Materialious](https://github.com/Materialious/Materialious) is a modern Material Design client for YouTube, built on Invidious. You get a clean, fast YouTube without ads or tracking. It has accounts that sync subscriptions, history and settings across devices, SponsorBlock segment skipping, DeArrow titles and thumbnails, Return YouTube Dislike counts, chapters, playlists and watch parties. This template runs Materialious with its own private Invidious backend, so you don't depend on a public instance.

The stack is four services: Materialious, Invidious, Invidious Companion and Postgres.

- **Materialious** (`wardpearce/materialious-full`, pinned) is the app you open. It includes the built-in account system and a CORS proxy, so Invidious needs no extra proxy configuration. Accounts, subscriptions and history are stored in SQLite on a volume. Subscriptions and history are end-to-end encrypted with a key derived from your password.
- **Invidious** (`quay.io/invidious/invidious`, pinned) fetches video data from YouTube. It has its own public domain because your browser streams video from it.
- **Companion** fetches the video streams and proof-of-origin tokens for Invidious. It runs on the private network only.
- **Postgres** stores Invidious data. Invidious sign-ups are turned off, since you use Materialious accounts.

**Sign-ups close after you register.** On first boot, sign-ups are open only until the `ADMIN_USERNAME` account (default `admin`) exists. A small wrapper ([source](https://github.com/two-workspaces/materialious)) then restarts Materialious with sign-ups closed. That account also gets the admin panel. The app and its video proxy need a login, so strangers can't use your instance.

**Small footprint.** Measured idle: Materialious ~130 MB, Postgres ~90 MB, Invidious ~35 MB, plus Companion. It runs on the Free plan.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Materialious | `ghcr.io/two-workspaces/materialious:7926629` | Web service |
| Companion | `quay.io/invidious/invidious-companion:2026.09.19-bb3b37f` | Worker |
| Postgres | `postgres:16-alpine` | Database |
| Invidious | `ghcr.io/two-workspaces/materialious/invidious:7926629` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Materialious | 3000 | Port Materialious listens on. |
| `ORIGIN` | Materialious | - | Public URL of Materialious. Change it when you add a custom domain. |
| `COOKIE_SECRET` | Materialious | (secret) | Signs login cookies. Changing it signs everyone out. |
| `ADMIN_USERNAME` | Materialious | (secret) | Your Materialious username (3-18 chars). Sign-ups stay open only until this account registers, and it gets the admin panel. |
| `DATABASE_CONNECTION_URI` | Materialious | sqlite:///materialious-data/materialious.db | Accounts, subscriptions and history live in SQLite on the volume. |
| `PUBLIC_DEFAULT_INVIDIOUS_INSTANCE` | Materialious | - | Your own Invidious, used for all video data. |
| `PORT` | Companion | 8282 | Port Companion listens on (referenced from Invidious config) |
| `SERVER_SECRET_KEY` | Companion | (secret) | Shared secret with Invidious. Must reference Invidious's variable, NOT be independently generated. |
| `POSTGRES_DB` | Postgres | railway | Default database created on first boot. Static. |
| `DATABASE_URL` | Postgres | - | Full Postgres connection string for clients that expect a single URL. Composed from references — auto-updates if the password is regenerated. |
| `POSTGRES_USER` | Postgres | (secret) | Postgres superuser name. Static; matches the upstream Postgres image's default convention. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated Postgres password. Sealed at deploy time. Referenced by PGPASSWORD and DATABASE_URL — do not change after first deploy or existing connections will break. |
| `PORT` | Invidious | 3000 | Port Invidious listens on (also referenced from INVIDIOUS_CONFIG). |
| `HMAC_KEY` | Invidious | - | Auto-generated HMAC secret used to sign user session cookies. Do NOT change after first deploy — all signed-in sessions will be invalidated. |
| `INVIDIOUS_CONFIG` | Invidious | - | Full Invidious config in YAML. Database credentials, companion wiring, and domain are all references — leave them alone. |
| `INVIDIOUS_COMPANION_KEY` | Invidious | - | Auto-generated shared secret authenticating the Invidious↔Companion link. Companion.SERVER_SECRET_KEY references this value. |

## Configuration

- **Healthcheck:** `/api/config`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/materialious-data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v1/stats`

**Category:** Other

[View on Railway →](https://railway.com/deploy/youtube)
