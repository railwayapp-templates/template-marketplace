# Deploy Immich | (Just Updated) Self-Hosted Google Photos Alternative, Photo and Video Backup on Railway

Self-hosted Immich photo and video backup with AI search and Postgres 19

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/immich-or-just-updated-google-photos-alt)

## About

**Built for an LLM agent to deploy and use.** Immich is the open source, self-hosted Google Photos alternative: a photo and video library with a timeline, albums, shared links, mobile apps for iOS and Android with automatic backup, and AI features (semantic search, face detection and People grouping, OCR text search, duplicate detection) running on your own domain and your own storage. This template deploys Immich 3 with machine learning switched on, PostgreSQL 19 with the VectorChord extension, and Valkey 9. The deploy form has no fields to fill: the admin password and the database and cache passwords are generated, and the administrator account exists before the public port opens.

Immich is a Node.js server backed by PostgreSQL with the VectorChord vector extension and a Redis-compatible cache, plus a separate machine-learning service that runs the CLIP, face-recognition and OCR models. Photos and videos are written to disk, so the server needs a persistent volume; the database and the cache each get their own. The server migrates its schema forward on boot, and Immich does not support downgrades.

Four services deploy together: **immich-server**, a thin wrapper on the official `immich-server` image on its major line (`ghcr.io/bon5co/immich-railway:3`, rebuilt weekly) with a volume at `/data`; **immich-machine-learning**, the official container on its major line (`ghcr.io/immich-app/immich-machine-learning:v3`) with a model-cache volume at `/cache`; **postgres**, a wrapper around `ghcr.io/immich-app/postgres` on PostgreSQL major line 19 with VectorChord 1 (`ghcr.io/bon5co/immich-postgres-railway:19`, rebuilt weekly from the newest 19-vectorchord1 release, because that image publishes no bare major tag) with a volume at `/var/lib/postgresql`; and **redis**, `valkey/valkey:9` with a volume at `/data`, append-only persistence and a password. Immich documents Postgres 14 or newer below 20 and VectorChord 0.3 or newer below 2.0, and the weekly build stays inside both ranges.

**What the wrapper fixes.** On a stock Immich deployment the setup endpoint `POST /api/auth/admin-sign-up` has no authentication of its own: the first person to reach the public URL becomes the admin, permanently, and Immich ships no environment variable or headless command to seed one, so the deployer is locked out with no working reset. The wrapper seeds the admin from the deploy's generated secret before the public port opens, re-applies the password on every boot (a redeploy is a working password reset), refuses to start with an empty password, binds Immich to loopback and fronts it with a small nginx that opens the platform's injected `PORT` only after the admin exists and passes very large uploads and the realtime websocket through untouched.

**Using it.** Open the generated domain and sign in with the values of `IMMICH_ADMIN_EMAIL` (default `admin@` plus the generated domain) and `IMMICH_ADMIN_PASSWORD` from the immich-server service variables. Install the mobile app, point it at your domain and turn on automatic backup.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `immich-server` service)
- Private URL: `http://immich-server.railway.internal:8080`
- Credentials: the variables `IMMICH_ADMIN_EMAIL` and `IMMICH_ADMIN_PASSWORD` on the `immich-server` service
- Auth: `POST /api/auth/login` with a JSON body of `email` and `password` returns an `accessToken`; send it as `Authorization: Bearer TOKEN` on every other call under `/api/`
- Health: `GET /api/server/ping` returns 200 and `pong` without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `valkey/valkey:9` | Database |
| immich-machine-learning | `ghcr.io/immich-app/immich-machine-learning:v3` | Database |
| postgres | `ghcr.io/bon5co/immich-postgres-railway:19` | Database |
| immich-server | `ghcr.io/bon5co/immich-railway:3` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | redis | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `DB_PASSWORD` | immich-server | (secret) |
| `REDIS_PASSWORD` | immich-server | (secret) |
| `IMMICH_ADMIN_PASSWORD` | immich-server | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R valkey:valkey /data && exec docker-entrypoint.sh valkey-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Volume:** `/cache`
- **Volume:** `/var/lib/postgresql`
- **Networking:** Public domain with automatic HTTPS

**Category:** Storage

[View on Railway →](https://railway.com/deploy/immich-or-just-updated-google-photos-alt)
