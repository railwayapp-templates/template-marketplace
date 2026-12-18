# Deploy Immich with ML on Railway

Immich + ML (smart search, faces). Needs ~4 GB RAM, roughly 40 USD/month

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/immich-with-ml)

## About

This template deploys four services that are already connected over Railway's private network:
**immich-server** (API, web UI and background jobs, public HTTPS domain), **immich-machine-learning**
(CPU inference for smart search, faces and OCR), **Postgres 14 with VectorChord** and **Valkey** as job queue.

Each component runs as its own service. The photo library (`/data`), the ML model cache (`/cache`) and the
database live on persistent volumes, image versions are pinned to the official Immich release, and the database
password is generated for you. Only immich-server is public; Postgres, Valkey and the ML service stay private.

**Resource need:** plan with **about 4 GB RAM in total (roughly 40 USD/month at 10 USD per GB-month)** plus
storage for your photo library. Volumes are billed by used size.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| immich-machine-learning | [vergissberlin/railwayapp-immich](https://github.com/vergissberlin/railwayapp-immich) (root: /machine-learning) | Database |
| Postgres | [vergissberlin/railwayapp-immich](https://github.com/vergissberlin/railwayapp-immich) (root: /postgres) | Database |
| Valkey | [vergissberlin/railwayapp-immich](https://github.com/vergissberlin/railwayapp-immich) (root: /valkey) | Worker |
| immich-server | [vergissberlin/railwayapp-immich](https://github.com/vergissberlin/railwayapp-immich) (root: /server) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | Postgres | - | Private connection URL of the Immich database (database "immich"). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DB_URL` | immich-server | - | Private connection URL of the Postgres service. |
| `REDIS_HOSTNAME` | immich-server | - | Private domain of the Valkey job queue. |
| `IMMICH_MACHINE_LEARNING_URL` | immich-server | - | Private URL of the machine learning service (smart search, faces, OCR). |

## Configuration

- **Volume:** `/cache`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/server/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/immich-with-ml)
