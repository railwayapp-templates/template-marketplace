# Deploy Teldrive — Telegram Cloud Drive on Railway

Your own Telegram cloud drive — Teldrive 2.0.13 + Postgres, one click

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/teldrive-telegram-cloud-drive)

## About

Two services are provisioned:

- **Teldrive** — the official `ghcr.io/tgdrive/teldrive` image, pinned by digest to release **2.0.13** (deployed amd64 manifest `sha256:507482449da4cae005183a885f8492cf3da45459501e9501dc8e57a4626fa0dd`, child of the release index `sha256:f1f221bd8c635b732257564798189520c5d5fd2331aa1bf86fdc81c856d41948`, commit `c9c366aa`). It serves the web UI and API on port 8080 behind a public Railway domain and answers `/health/ready` (checks PostgreSQL connectivity, migrations, and runtime state) plus `/health/live` without authentication.
- **Postgres** — `ghcr.io/railwayapp-templates/postgres-ssl` release 18, pinned by digest (`sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863`), with a persistent volume at `/var/lib/postgresql/data` and `PGDATA` pointed at a `pgdata` subdirectory. It is reachable only over Railway's private network — no public domain.

Teldrive runs its own schema migrations on boot inside the `teldrive` schema, so a fresh deploy needs no manual migration step. Redeploys are safe: the Postgres volume keeps all file metadata and encrypted Telegram sessions, and migrations are non-destructive across restarts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Teldrive | `ghcr.io/tgdrive/teldrive@sha256:507482449da4cae005183a885f8492cf3da45459501e9501dc8e57a4626fa0dd` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `POSTGRES_PASSWORD` | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/usr/bin/teldrive serve --http-address=0.0.0.0:8080 --database-connect-timeout=5m`
- **Healthcheck:** `health/ready`
- **Networking:** Public domain with automatic HTTPS

**Category:** Storage

[View on Railway →](https://railway.com/deploy/teldrive-telegram-cloud-drive)
