# Deploy Immich on Railway

Self-hosted photo and video library: server, ML, Postgres and Valkey.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/immich-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/immich-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=immich)

[Immich](https://github.com/immich-app/immich) is a self-hosted photo and video library, an open-source alternative to Google Photos: back up your phone automatically with the Immich mobile apps, browse a timeline, albums and a map, share albums with links, and find pictures by what is in them or who is in them. This template runs the official Immich images (pinned) with Immich's own Postgres, Valkey for the job queue, the machine learning service, and an administrator account created for you on the first boot.

- **Yours from the first second.** A fresh Immich makes whoever signs up first its administrator. Here the administrator is created from `IMMICH_ADMIN_EMAIL` and the generated `IMMICH_ADMIN_PASSWORD` on a private port before the public one opens, and the setup endpoint is switched off for good. There is no public sign-up: the administrator adds users.
- **Four services.** Immich (web app, API and background jobs), Machine-Learning (smart search, face recognition, OCR), Postgres with Immich's VectorChord extension, and Valkey. Photos, videos, thumbnails and the database live on Railway volumes, so they survive redeploys and upgrades.
- **Works without machine learning.** If the Machine-Learning service has too little memory it stays idle with a message instead of being killed in a loop; Immich treats it as unavailable, and uploads, the timeline and albums keep working.
- **A clear page instead of a crash loop.** If the admin login is missing, the volume isn't attached, the database can't be reached, or the Immich service has less than 1.5 GB of memory, the service shows a page that says what to fix and starts nothing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Machine-Learning | [two-workspaces/immich](https://github.com/two-workspaces/immich) (root: /ml) | Database |
| Postgres | `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0@sha256:bcf63357191b76a916ae5eb93464d65c07511da41e3bf7a8416db519b40b1c23` | Database |
| Valkey | `valkey/valkey:9.0.8-alpine` | Database |
| Immich | [two-workspaces/immich](https://github.com/two-workspaces/immich) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `ML_MEMORY_FLOOR_MB` | Machine-Learning | 1400 | Below this memory limit machine learning stays off (the server keeps working without it) instead of being killed in a loop. |
| `MACHINE_LEARNING_MODEL_TTL` | Machine-Learning | 300 | Seconds a model stays loaded after its last use; 0 keeps models loaded. |
| `POSTGRES_DB` | Postgres | immich | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password, set on the first boot; do not change it afterwards. |
| `POSTGRES_INITDB_ARGS` | Postgres | --data-checksums | Options for the first initialisation. |
| `VALKEY_PASSWORD` | Valkey | (secret) | Generated password for Immich's job queue. |
| `TZ` | Immich | Etc/UTC | Time zone for dates in logs and jobs, e.g. Europe/Berlin. |
| `PORT` | Immich | 2283 | Port Immich listens on inside the container; leave it at 2283. |
| `DB_URL` | Immich | - | Database connection, wired to the bundled Postgres; leave as is. |
| `REDIS_PORT` | Immich | 6379 | Job queue port; leave as is. |
| `REDIS_HOSTNAME` | Immich | - | Job queue host, wired to the bundled Valkey; leave as is. |
| `REDIS_PASSWORD` | Immich | (secret) | Job queue password, wired to the bundled Valkey; leave as is. |
| `IMMICH_ADMIN_NAME` | Immich | Admin | Display name of the first administrator. |
| `IMMICH_ADMIN_EMAIL` | Immich | admin@example.com | Email (login) of the first administrator, created on the first boot. Change it in Immich afterwards if you like. |
| `IMMICH_ADMIN_PASSWORD` | Immich | (secret) | Password of the first administrator (12+ characters), used on the first boot only: change it in Immich afterwards. |
| `IMMICH_MACHINE_LEARNING_URL` | Immich | - | Machine learning service (smart search, faces, OCR), wired to the bundled one; leave as is. |

## Configuration

- **Volume:** `/cache`
- **Start command:** `/usr/local/bin/immich-docker-entrypoint.sh postgres -c config_file=/etc/postgresql/postgresql.conf -c shared_buffers=128MB -c dynamic_shared_memory_type=mmap`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh valkey-server --requirepass $VALKEY_PASSWORD --save '' --appendonly no"`
- **Healthcheck:** `/api/server/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/immich-server)
