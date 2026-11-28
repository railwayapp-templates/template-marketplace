# Deploy FreeAPI Hub Learn APIs by Doing on Railway

Learn APIs by doing: apihub + MongoDB, zero prompts, per-deploy secrets

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/freeapi-hub-learn-apis-by-doing)

## About

Two services on Railway's private network. `freeapi-app` is a source build (Dockerfile builder, `node:24-alpine` digest-pinned base) of the vendored apihub tree at upstream commit `3163bf09d9ee23e29378c402ae4d581e544d6c9f` — pinned so builds are reproducible even if upstream moves. `Mongo` is the official `mongo:8` image (`sha256:05b334b0a7a78fe913caac0cd2e1ecccf4da515d9a3a44be911b6ea3734c17cd`) with a volume at `/data/db` and **no public domain** — reachable only from your project's private network. The app connects with a `MONGODB_URI` expression that always points at the current Mongo service over the private network.

The app listens on the Railway-injected port with a public domain targeting 8080 and a platform healthcheck (unauthenticated, 200) — a deployment only goes live once the app and its Mongo connection are actually up. All three auth secrets are `secret(64)` expressions, resolved once per environment (stable across redeploys) and generated fresh for every new deployment.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Mongo | `mongo:8@sha256:05b334b0a7a78fe913caac0cd2e1ecccf4da515d9a3a44be911b6ea3734c17cd` | Database |
| freeapi-app | [lNamelessl/freeapi-railway-template](https://github.com/lNamelessl/freeapi-railway-template) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ACCESS_TOKEN_SECRET` | (secret) |
| `REFRESH_TOKEN_SECRET` | (secret) |
| `EXPRESS_SESSION_SECRET` | (secret) |

## Configuration

- **Volume:** `/data/db`
- **Start command:** `sh -c 'export CORS_ORIGIN="*" NODE_ENV=production ACCESS_TOKEN_EXPIRY=1d REFRESH_TOKEN_EXPIRY=10d && exec node src/index.js'`
- **Healthcheck:** `api/v1/healthcheck`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** JavaScript, Dockerfile, HTML

[View on Railway →](https://railway.com/deploy/freeapi-hub-learn-apis-by-doing)
