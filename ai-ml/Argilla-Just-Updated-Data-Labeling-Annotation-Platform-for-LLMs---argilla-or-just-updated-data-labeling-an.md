# Deploy Argilla | (Just Updated) Data Labeling & Annotation Platform for LLMs on Railway

Argilla LLM data labeling & annotation platform, Postgres + Elasticsearch

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/argilla-or-just-updated-data-labeling-an)

## About

Argilla is an open-source data labeling and annotation platform for LLM feedback. Teams use it to
collect human preference data, rank and rate model outputs, label text for classification and
extraction, and build instruction-tuning and RLHF datasets, with a Python SDK and a REST API for
loading records and reading annotations back.

This deployment differs from the one-container quickstart image in four ways that matter once real
annotators depend on it.

**Your datasets survive a redeploy.** The quickstart image keeps its database and search index
inside one container filesystem. Here Postgres and Elasticsearch each have a volume, so annotations,
datasets and users are still there after a redeploy or a restart.

**The owner account exists before the first request.** The owner user, its password and its API key
are created at boot from `PASSWORD` and `API_KEY`, both generated for you. Nobody has to open the UI
and register first, and anonymous registration is refused.

**The image is pinned, not `latest`.** Argilla 2.8.0 is pinned by digest, because the Argilla
server migrates its schema forward on boot and an unrequested upgrade on redeploy is not a feature.

**Elasticsearch is password protected on the private network.** The search index is a private
service with a generated `ELASTIC_PASSWORD`; only the Argilla server and worker are given the URL.

Argilla 2.x is a FastAPI server backed by PostgreSQL for metadata, Elasticsearch 8 for dataset search
and filtering, and Redis plus a background worker for queued jobs. This template deploys all five
pieces as five Railway services: `argilla` (the public web UI and API), `worker`, `postgres`, `redis`
and `elasticsearch`.

The server waits for Postgres, Redis and Elasticsearch to answer before it starts, so first boot
needs no ordering from you, and it honours Railway's injected `$PORT`. The healthcheck is
`GET /`, which is served without credentials.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `argilla` service)
- Private URL: `http://argilla.railway.internal:8080`
- Credentials: the variables `API_KEY` and `PASSWORD` on the `argilla` service; the owner user name is `argilla` (add a `USERNAME` variable to change it before the first boot)
- Auth: send the API key as the header `X-Argilla-Api-Key: $API_KEY`. A write without the header answers `401`, and a write with a wrong key answers `401`. The web UI logs in with the user name `argilla` and `PASSWORD`.
- Health: `GET /` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `redis:7.4-alpine` | Database |
| worker | `ghcr.io/bon5co/argilla-railway@sha256:b01e48c5277dbeb405e4340e8d6b1b3dc273f0a1777abae791e74d2ab32c2014` | Worker |
| postgres | `postgres:17.10-alpine` | Database |
| elasticsearch | `ghcr.io/bon5co/argilla-elasticsearch-railway@sha256:8b2bb6c6aefdbac0f240b53e5e50f8168ace9adbe55b0aabd8340bc2d9e8fa44` | Database |
| argilla | `ghcr.io/bon5co/argilla-railway@sha256:b01e48c5277dbeb405e4340e8d6b1b3dc273f0a1777abae791e74d2ab32c2014` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `ELASTIC_PASSWORD` | elasticsearch | (secret) |
| `API_KEY` | argilla | (secret) |
| `PASSWORD` | argilla | (secret) |

## Configuration

- **Start command:** `/bin/bash /home/argilla/railway-entrypoint.sh python -m argilla_server worker --num-workers 2`
- **Volume:** `/var/lib/postgresql`
- **Volume:** `/usr/share/elasticsearch/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/argilla-or-just-updated-data-labeling-an)
