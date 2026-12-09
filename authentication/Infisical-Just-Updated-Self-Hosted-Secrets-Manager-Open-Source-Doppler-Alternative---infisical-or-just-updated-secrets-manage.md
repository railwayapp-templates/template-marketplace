# Deploy Infisical | (Just Updated) Self-Hosted Secrets Manager, Open Source Doppler Alternative on Railway

Infisical self-hosted secrets manager with Postgres and Redis, admin preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/infisical-or-just-updated-secrets-manage)

## About

Infisical is a self-hosted secrets manager and open source Doppler and HashiCorp Vault alternative: store API keys, database URLs and certificates per project and environment, sync them to your apps with the CLI, SDKs, Kubernetes operator or Terraform provider, and keep an audit log of who read what. This template deploys Infisical on the 0.167 release line with Postgres 19 and Redis 7, and it seeds the instance administrator **before the public port ever opens**.

Infisical is a Node.js API and web app that needs Postgres for its data and Redis for queues and caching. It ships no admin account: a stock deploy is initialised through an **unauthenticated** `POST /api/v1/admin/bootstrap`, which hands the first caller a `superAdmin` account plus an organisation-admin machine token. On a public URL that is a race the deployer usually loses, and losing it is permanent: the endpoint answers `Instance has already been set up` afterwards and password recovery is an emailed link a fresh deploy has no SMTP for.

This template starts Infisical on loopback, bootstraps the administrator from the deploy's own generated password, stops it, and only then binds the public port, so the first request the internet ever sees is against an already-claimed instance. The wrapper image `ghcr.io/bon5co/infisical-railway:0.167` rolls inside the Infisical 0.167 line (a weekly build picks up each new 0.167 patch release), sizes the Node heap from the container's cgroup limit instead of the image's baked cap, turns telemetry off, and the template publishes a healthcheck on `/api/status` and puts Postgres and Redis each on their own volume. Postgres is `postgres:19-alpine` (volume mounted at `/var/lib/postgresql`, the layout Postgres 18 and later require) and Redis is `redis:7-alpine`, the newest Redis major Infisical documents support for.

### Agent contract

- Public URL: `SITE_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). The web UI and the API share it.
- Private URL: `http://infisical.railway.internal:8080`
- Credentials: `INFISICAL_ADMIN_EMAIL` and `INFISICAL_ADMIN_PASSWORD` on the `infisical` service, the instance administrator that is already created at first boot.
- Auth: sign in to the web UI (or `infisical login`) with those two values; the account login is SRP (`/api/v3/auth/login1` then `login2`), so scripts use a machine identity instead. Create one under Organization, Access Control, Machine Identities with Universal Auth, call `POST /api/v1/auth/universal-auth/login` with its `clientId` and `clientSecret` to get an `accessToken`, and send it as `Authorization: Bearer ACCESS_TOKEN` (ACCESS_TOKEN is the returned `accessToken`) on every `/api/v3/secrets/raw` call.
- Health: `GET /api/status` returns 200 (the deploy healthcheck).

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:19-alpine` | Database |
| redis | `redis:7-alpine` | Database |
| infisical | `ghcr.io/bon5co/infisical-railway:0.167` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `AUTH_SECRET` | infisical | (secret) |
| `INFISICAL_ADMIN_PASSWORD` | infisical | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/infisical-or-just-updated-secrets-manage)
