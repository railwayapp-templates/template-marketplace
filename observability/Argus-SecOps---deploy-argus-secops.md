# Deploy Argus SecOps on Railway

Agentic SecOps: AI-investigated detections with approvals

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-argus-secops)

## About

Argus SecOps is a self-hosted agentic security operations platform that you can run on Railway as a set of four services: the API and console, a queue worker, Postgres and Redis.

This template runs upstream Argus at commit 6c057e1, an MIT licensed agentic security operations platform, as four Railway services: argus-api, argus-worker, argus-db on Postgres 16 and argus-redis on Redis 7.4.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| argus-redis | `ghcr.io/onepush-dev/argus-secops-redis:7.4` | Database |
| argus-worker | `ghcr.io/onepush-dev/argus-secops-worker:6c057e1` | Database |
| argus-db | `ghcr.io/onepush-dev/argus-secops-db:16` | Database |
| argus-api | `ghcr.io/onepush-dev/argus-secops:6c057e1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | argus-redis | (secret) | Generated password Redis requires from clients (requirepass). |
| `BASE_URL` | argus-worker | - | Public HTTPS URL of the api, used in notifications and links. |
| `REDIS_URL` | argus-worker | - | Private Redis connection the worker pulls jobs from. |
| `DATABASE_URL` | argus-worker | - | Restricted non-owner Postgres runtime role connection, same as the api. |
| `ADMIN_PASSWORD` | argus-worker | (secret) | Reference to the api's admin password (the worker validates the same config). |
| `SESSION_SECRET` | argus-worker | (secret) | Reference to the api's session secret. |
| `AUDIT_SIGNING_KEY` | argus-worker | - | Reference to the api's audit signing key so job actions join the same chain. |
| `DATA_ENCRYPTION_KEY` | argus-worker | - | Reference to the api's encryption key so jobs can read encrypted columns. |
| `POSTGRES_PASSWORD` | argus-db | (secret) | Generated password for the Postgres owner role argus (migrations only). |
| `ARGUS_RUNTIME_PASSWORD` | argus-db | (secret) | Generated password for the restricted argus_runtime role the app connects with. |
| `BASE_URL` | argus-api | - | Public HTTPS URL of the console, used for cookies, links and callbacks. |
| `REDIS_URL` | argus-api | - | Private Redis connection for the durable job queue, rate limits and login throttling. |
| `DATABASE_URL` | argus-api | - | Restricted non-owner Postgres runtime role connection (row-level security enforced). |
| `ADMIN_PASSWORD` | argus-api | (secret) | Generated password for the bootstrap owner admin@argus.local (TOTP enrolment follows first sign-in). |
| `SESSION_SECRET` | argus-api | (secret) | Generated key that signs browser session cookies. |
| `AUDIT_SIGNING_KEY` | argus-api | - | Generated HMAC key that signs the hash-linked audit chain; keep it stable. |
| `DATA_ENCRYPTION_KEY` | argus-api | - | Generated key for encryption at rest (TOTP secrets, credentials); never change it after first boot. |
| `ALEMBIC_DATABASE_URL` | argus-api | - | Schema-owner Postgres connection used only to run migrations at api start. |

## Configuration

- **Volume:** `/data`
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/ready`
- **Networking:** Public domain with automatic HTTPS

**Category:** Observability

[View on Railway →](https://railway.com/deploy/deploy-argus-secops)
