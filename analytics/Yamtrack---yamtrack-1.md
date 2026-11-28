# Deploy Yamtrack on Railway

Self-hosted media tracker for movies, TV, anime and games

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/yamtrack-1)

## About

Yamtrack is a self-hosted media tracker for movies, TV shows, anime, manga, video games, books, comics, and board games — your own private Trakt-style library with ratings, progress, a calendar of upcoming releases, and imports from Trakt, Simkl, AniList, and IMDb. One click deploys the official image (ghcr.io/fuzzygrim/yamtrack v0.26.3, AGPL-3.0) with a Redis 8 companion: the admin account is seeded on first boot, search works out of the box with upstream's shared metadata keys, and your library survives redeploys. The deploy form has two generated fields — a Django secret key and an admin password — and one auto-wired Redis host, nothing else to fill in. On first boot the admin account (`admin` + your generated password) is created automatically and open registration is closed; log in, search for a movie or show, and add it to your library.

Yamtrack runs as one Python + Django service from the official image, pinned by digest, plus a Redis 8 companion service. The SQLite database lives on a Railway volume (`/yamtrack/db`) and the Redis append-only file on its own volume (`/data`); both survive redeploys. Railway's injected `PORT` is remapped onto nginx by the wrapper entrypoint on every boot (0.26.3 predates upstream's `YAMTRACK_INTERNAL_PORT` support), CSRF trusted origins are derived from the live public domain, and the healthcheck is upstream's own `/health/` (unauthenticated, 200). The marketplace incumbents ship the moving `:latest` tag, a three-service Postgres stack, and open registration with no seeded admin; this template fixes the usual failure modes (pinned digest, PORT remap, volume persistence for the SQLite database, generated secret + auto-seeded admin, registration closed by default).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | [INAPP-Mobile/yamtrack](https://github.com/INAPP-Mobile/yamtrack) (root: redis) | Database |
| yamtrack | [INAPP-Mobile/yamtrack](https://github.com/INAPP-Mobile/yamtrack) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SECRET` | (secret) |
| `YAMTRACK_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Volume:** `/data`
- **Healthcheck:** `/health/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/yamtrack/db`

**Category:** Analytics · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/yamtrack-1)
