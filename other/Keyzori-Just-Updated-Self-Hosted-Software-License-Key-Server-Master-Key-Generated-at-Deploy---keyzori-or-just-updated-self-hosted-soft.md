# Deploy Keyzori | (Just Updated) Self-Hosted Software License Key Server, Master Key Generated at Deploy on Railway

Keyzori license key server with REST API, Postgres, Redis and master key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/keyzori-or-just-updated-self-hosted-soft)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the root master key and both database passwords are generated at deploy time, PostgreSQL stores the licences on a volume, and every write answers `401` until the master key is sent. Keyzori is an open-source, self-hosted software licensing server: issue license keys with expiry dates, usage limits and device or IP caps, and check them from your app with one request.

This template runs three services: **keyzori** (the licensing API on one public domain), **postgres** (PostgreSQL 18 with a volume mounted at `/var/lib/postgresql`) and **redis** (Redis 8, password protected, no persistence, as upstream runs it). Licences, users, items and API keys live in PostgreSQL, so they survive redeploys of any service.

**Ready from boot.** Keyzori refuses to start without a root key of the exact shape `kz_key_` followed by 64 hexadecimal characters. This template generates it into the `KZ_MASTER_KEY` variable, and the database role the server uses is created on the first PostgreSQL boot, so a fresh deploy answers `/health` with PostgreSQL and Redis both up and needs no human step.

**Using it.** Create a licence with `POST /licenses`, enable it with `POST /licenses/enable` (new licences start disabled), then check it from your software with `POST /validate`. The create call returns the licence credential once; store it straight away. A rejected licence still answers HTTP 200, so read the `code` field (`VALID`, `LICENSE_DISABLED`, `LICENSE_INVALID`). Use the master key only to set up scoped API keys for everyday access.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `keyzori` service)
- Private URL: `http://keyzori.railway.internal:8080`
- Credentials: the variable `KZ_MASTER_KEY` on the `keyzori` service (there is no username)
- Auth: send `Authorization: Bearer $KZ_MASTER_KEY` on every management call, with a unique `Idempotency-Key` header on writes; a write without the key or with a wrong key answers `401`. `/validate` needs no key, it takes the licence credential in the body.
- Health: `GET /health` returns 200 with `{"healthy":true,"postgresql":true,"redis":true}`

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| keyzori | `ghcr.io/bon5co/keyzori-railway:2.0.3@sha256:2b26fa89a210febc14da9e5f0a42f3ed960ed280dc5169376d5c1c2a4768cd84` | Web service |
| redis | `redis:8.2.1@sha256:5fa2edb1e408fa8235e6db8fab01d1afaaae96c9403ba67b70feceb8661e8621` | Database |
| postgres | `ghcr.io/bon5co/keyzori-postgres-railway:18.0@sha256:5a498ee98bb837ae36c749005aa2ae896d021e754103e2d0a364cefa2c7c0ad2` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | redis | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `KZ_SERVER_DATABASE_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --save "" --appendonly no'`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/keyzori-or-just-updated-self-hosted-soft)
