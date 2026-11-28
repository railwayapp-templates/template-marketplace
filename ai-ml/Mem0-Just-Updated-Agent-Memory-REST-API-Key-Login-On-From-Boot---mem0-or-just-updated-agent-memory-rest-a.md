# Deploy Mem0 | (Just Updated) Agent Memory REST API, Key Login On From Boot on Railway

Mem0 agent-memory REST API on pgvector, API key generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mem0-or-just-updated-agent-memory-rest-a)

## About

Mem0 is an open-source memory layer for AI agents: it extracts facts from conversations, stores them as vectors, and returns the relevant ones on search. This template runs the Mem0 self-hosted REST server on a pgvector Postgres database with an API key that is generated on deploy, so an agent can store and recall memories over HTTP.

This template deploys two services: the Mem0 REST server (FastAPI, built from the upstream `server/` directory at release 2.2.1 and published as `ghcr.io/bon5co/mem0-railway`) and `pgvector/pgvector:pg17`, both pinned by digest. Upstream's own Docker Hub image stopped updating in 2025, so this image is built from the release tag against the matching `mem0ai` package. Memories are stored in Postgres on a volume at `/var/lib/postgresql`; the server's history database lives on a second volume at `/data`, so a redeploy loses nothing.

Authentication is on from the first request. `ADMIN_API_KEY` is generated on deploy and enforced by the server, so every `/memories`, `/search` and `/configure` call without the `X-API-Key` header gets 401. On boot the wrapper waits for Postgres, creates the `mem0_app` auth database and the `vector` extension if they are missing, and runs the migrations before the server listens, so there is no manual setup step. Telemetry is off. The one value only you can supply is `OPENAI_API_KEY`: Mem0 calls an OpenAI-compatible API to extract facts and to embed them, and the container refuses to start with a clear log line if the key is empty. The defaults are `gpt-5-mini` and `text-embedding-3-small`. To use a gateway or another provider, add `OPENAI_BASE_URL`, `MEM0_DEFAULT_LLM_MODEL` and `MEM0_DEFAULT_EMBEDDER_MODEL` as service variables and redeploy.

### Agent contract

- Public URL: `https://` followed by the service domain `RAILWAY_PUBLIC_DOMAIN` (variable `MEM0_PUBLIC_URL` holds the full URL)
- Private URL: `http://mem0.railway.internal:8080` (variable `MEM0_PRIVATE_URL`)
- Credentials: variable `ADMIN_API_KEY` (generated); `OPENAI_API_KEY` is the one value you provide in the deploy form
- Auth: `X-API-Key: $ADMIN_API_KEY` on every call except the docs
- Health: `GET /docs` returns 200 with no credentials (the server has no separate health route)
- API: `POST /memories`, `POST /search`, `GET /memories`, `GET /memories/{id}`, `PUT /memories/{id}`, `DELETE /memories/{id}`; interactive reference at `/docs`

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mem0 | `ghcr.io/bon5co/mem0-railway:2.2.1@sha256:9752e1ee25907446b6e4c0a2112170e7ea4cd1aa8ee260b005443a3d6b322865` | Web service |
| pgvector | `pgvector/pgvector:pg17@sha256:ac08538c6f8b9904c33c8224c5e5706dbe760aca29db1d096972b4052c22a75d` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `JWT_SECRET` | mem0 | (secret) |
| `ADMIN_API_KEY` | mem0 | (secret) |
| `OPENAI_API_KEY` | mem0 | (secret) |
| `POSTGRES_PASSWORD` | mem0 | (secret) |
| `POSTGRES_PASSWORD` | pgvector | (secret) |

## Configuration

- **Healthcheck:** `/docs`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/mem0-or-just-updated-agent-memory-rest-a)
