# Deploy Unleash | (Just Updated) Feature Flag Server, REST API, Admin and SDK Tokens Ready on Railway

Unleash feature flags server with Postgres, REST API and ready SDK tokens

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/unleash-or-just-updated-feature-flag-ser)

## About

**Built for an LLM agent to deploy and use.** There is no setup wizard and nothing to fill in: the admin password and three API tokens (admin, backend SDK, frontend SDK) are generated at deploy time and are valid from the first boot. The contract below lists every URL, variable name and the one script that proves it works.

Unleash is an open-source feature flag and feature toggle server: gradual rollouts, A/B tests, kill switches, targeting strategies and environments, with SDKs for most languages that poll its API. This template runs Unleash together with a PostgreSQL database.

This template runs two services. `unleash` is the official **Unleash Server 8.3.1** image (`unleashorg/unleash-server`, pinned by digest). It is stateless: flags, projects, users and tokens all live in PostgreSQL. `postgres` is the official **postgres:17** image (pinned by digest) with a volume at `/var/lib/postgresql`, reachable only on the private network. The `unleash` start command waits for the database, then starts the stock server with the admin user, the public URL and the three API tokens taken from the service variables, so the same values apply after every redeploy. Allow about a minute for the first deploy to turn healthy.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` of the `unleash` service, used as `UNLEASH_URL`. It serves the admin UI at `/`, the admin API under `/api/admin`, the SDK API under `/api/client` and `/api/frontend`.
- Private URL: `http://unleash.railway.internal:8080`
- Credentials: admin UI login `admin` with the password in `UNLEASH_DEFAULT_ADMIN_PASSWORD`; API tokens in `UNLEASH_ADMIN_API_TOKEN` (full admin API access), `UNLEASH_BACKEND_API_TOKEN` (server-side SDKs, project `default`, environment `development`) and `UNLEASH_FRONTEND_API_TOKEN` (client-side SDKs, same scope).
- Auth: send the raw token in the `Authorization` header with the prefix shown below, no `Bearer`. Admin: `Authorization: *:*.UNLEASH_ADMIN_API_TOKEN`. Backend SDK: `Authorization: default:development.UNLEASH_BACKEND_API_TOKEN`. Frontend SDK: the same form with `UNLEASH_FRONTEND_API_TOKEN`.
- Health: `GET /health` returns 200 with `{"health":"GOOD"}` and no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| unleash | `unleashorg/unleash-server:8.3.1@sha256:025cd8b003a70cceb88427ca393c377ca6503a210d95fdee54d21610d51f7ed0` | Web service |
| postgres | `postgres:17@sha256:31ba9c94a03ada9988f2bb493a22a75eef3a185884533e5cdbcd498ea835b08f` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `DATABASE_PASSWORD` | unleash | (secret) |
| `UNLEASH_ADMIN_API_TOKEN` | unleash | (secret) |
| `UNLEASH_BACKEND_API_TOKEN` | unleash | (secret) |
| `UNLEASH_FRONTEND_API_TOKEN` | unleash | (secret) |
| `UNLEASH_DEFAULT_ADMIN_PASSWORD` | unleash | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'export DATABASE_USERNAME=postgres DATABASE_NAME=postgres DATABASE_SSL=false UNLEASH_DEFAULT_ADMIN_USERNAME=admin UNLEASH_URL="https://$RAILWAY_PUBLIC_DOMAIN" INIT_ADMIN_API_TOKENS="*:*.$UNLEASH_ADMIN_API_TOKEN" INIT_BACKEND_API_TOKENS="default:development.$UNLEASH_BACKEND_API_TOKEN" INIT_FRONTEND_API_TOKENS="default:development.$UNLEASH_FRONTEND_API_TOKEN"; until nc -z "$DATABASE_HOST" 5432; do sleep 2; done; exec docker-entrypoint.sh node dist/server.js'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/unleash-or-just-updated-feature-flag-ser)
