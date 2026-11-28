# Deploy Mage AI | (Just Updated) Data Pipeline Tool, Generated Owner Login, Postgres Backed on Railway

Mage AI data pipeline tool with Postgres metadata, generated owner login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mage-ai-or-just-updated-data-pipeline-to)

## About

**Built for an LLM agent to deploy and use.** There is no manual deploy step and nothing to fill in: the owner password and the database password are generated at deploy time, the owner account is created from variables at first boot, the contract below lists every URL and variable name, and one working script logs in over the API and lists pipelines. No `admin@admin.com` / `admin` login exists on this deploy.

Mage AI is an open-source data pipeline tool: build, schedule and monitor ETL, streaming and dbt pipelines from a notebook-style editor in Python, SQL and R. This template runs the official `mageai/mageai` image pinned by digest, with Postgres holding Mage's metadata so schedules and run history survive redeploys.

This template runs two services: the official **mageai/mageai** image (pinned by digest, project in `/home/src/default_repo`, volume at `/home/src`, binds Railway's `$PORT`) and **Postgres** (private, password protected, volume at `/var/lib/postgresql`) as the metadata database. Authentication is on: the first owner is created from `DEFAULT_OWNER_EMAIL` and `DEFAULT_OWNER_PASSWORD`, and every API call without a valid token is refused. The start command also removes stale numpy 2.x files that the upstream image ships next to numpy 1.26 (they break `import scipy.special` on Railway hosts, so the stock image crash-loops there).

### Agent contract

- Public URL: `https://`, on the `mage` service (set `MAGE_URL` to it)
- Private URL: `http://mage.railway.internal:8080`
- Credentials: `DEFAULT_OWNER_EMAIL` and `DEFAULT_OWNER_PASSWORD` on the `mage` service. The metadata database password is `POSTGRES_PASSWORD` on the `postgres` service.
- Auth: `POST /api/sessions` with header `X-API-KEY` (Mage's built-in API key, in the script) and the owner email and password returns a JWT. The JWT payload carries the real token in its `token` field; send that as `Authorization: Bearer ` with the same `X-API-KEY` on every call.
- Health: `GET /api/status` returns 200 with no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:17.10-trixie` | Database |
| mage | `mageai/mageai:0.9.80@sha256:73c8e808070ef55ffe263544809197820f38ca621349b5a8ed7d6366cb861cc8` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `DEFAULT_OWNER_PASSWORD` | mage | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'S=/usr/local/lib/python3.10/site-packages; rm -rf $S/numpy/_core $S/numpy-2.2.6.dist-info; export ENV=production USER_CODE_PATH=/home/src/default_repo DEFAULT_OWNER_USERNAME=admin OMP_NUM_THREADS=4 OPENBLAS_NUM_THREADS=4 MKL_NUM_THREADS=4; exec /app/run_app.sh mage start default_repo --port "$PORT"'`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/src`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mage-ai-or-just-updated-data-pipeline-to)
