# Deploy Noodle Gallery on Railway

Self-hosted photo library with Bucket media, sharing, and search.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/noodle-gallery)

## About

Noodle Gallery is an AGPL-3.0 community fork of Immich for self-hosted photo and video management. It adds Shared Spaces, cross-library people and search features, photo and video editing, and guided Google Photos import, and works with the Immich mobile apps for automatic backup.

This template runs Gallery as four private-networked services: the Gallery server, the Gallery machine-learning worker, Valkey, and PostgreSQL with VectorChord and pgvector. Photos and videos go to a private Railway Bucket, which costs much less per GB than a volume. Only Gallery gets a public HTTPS domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/immich-app/postgres:18-vectorchord1.5.0-pgvector0.8.7` | Database |
| Gallery | `ghcr.io/open-noodle/gallery-server:v5.12.0` | Web service |
| Gallery-ML | `ghcr.io/open-noodle/gallery-ml:v5.12.0` | Database |
| Valkey | `valkey/valkey:9.1.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | immich | Initial Gallery database name. |
| `POSTGRES_USER` | Postgres | (secret) | PostgreSQL username for Gallery. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generate a fresh PostgreSQL password per installation. |
| `POSTGRES_INITDB_ARGS` | Postgres | --data-checksums | Enable PostgreSQL data checksums on first initialization. |
| `PORT` | Gallery | 2283 | Railway HTTP port for Gallery. |
| `DB_PORT` | Gallery | 5432 | Private PostgreSQL port. |
| `REDIS_PORT` | Gallery | 6379 | Private Valkey port. |
| `DB_HOSTNAME` | Gallery | - | Private PostgreSQL hostname. |
| `DB_PASSWORD` | Gallery | (secret) | Generated PostgreSQL password reference; do not expose publicly. |
| `DB_USERNAME` | Gallery | (secret) | PostgreSQL username reference. |
| `IMMICH_PORT` | Gallery | 2283 | Gallery HTTP listener, matching the domain target port. |
| `REDIS_HOSTNAME` | Gallery | - | Private Valkey hostname. |
| `DB_DATABASE_NAME` | Gallery | - | Database name from the private PostgreSQL service. |
| `IMMICH_S3_BUCKET` | Gallery | - | Per-installation Bucket API name, not the display name. |
| `IMMICH_S3_REGION` | Gallery | - | Bucket S3 region reference. |
| `IMMICH_S3_ENDPOINT` | Gallery | - | Bucket S3 endpoint; Bucket traffic uses public networking. |
| `IMMICH_S3_SERVE_MODE` | Gallery | redirect | Deliver authorized media with presigned Bucket redirects instead of proxying downloads. |
| `IMMICH_STORAGE_BACKEND` | Gallery | s3 | Send new Gallery media to the private Railway Bucket. |
| `IMMICH_S3_ACCESS_KEY_ID` | Gallery | - | Bucket access key reference; keep private. |
| `IMMICH_MACHINE_LEARNING_URL` | Gallery | - | Gallery ML endpoint on the private network. |
| `IMMICH_S3_SECRET_ACCESS_KEY` | Gallery | (secret) | Bucket secret key reference; keep private. |
| `MACHINE_LEARNING_MODEL_REVISION` | Gallery-ML | v2 | Model export revision used by upstream's default compose file. |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/api/server/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/cache`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/noodle-gallery)
