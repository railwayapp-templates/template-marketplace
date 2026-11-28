# Deploy HeyForm | (Just Updated) Typeform Alternative, Form Builder With Admin Login Generated, Sign-Up Closed on Railway

HeyForm self-hosted form builder, Typeform alternative, MongoDB and Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/heyform-or-just-updated-typeform-alterna)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin login, the session and encryption keys and the database and Redis passwords are generated, the server cannot start without them, and the admin account exists before the first request. HeyForm is a self-hosted conversational form and survey builder, an open-source alternative to Typeform and Google Forms for collecting submissions on your own domain.

This template runs three services: **heyform**, the upstream HeyForm community-edition image (v3.0.7) pinned by digest through a thin wrapper, **mongo**, a MongoDB 8.0 database with a volume at `/data/db` that holds forms, submissions and accounts, and **redis**, a Redis 8 instance with a volume at `/data` that holds sessions and rate limits. The `heyform` service has a volume at `/app/packages/server/static/upload` for uploaded files. One public domain serves the app and its GraphQL API. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /health`.

**What the wrapper fixes.** Upstream gives a self-hosted deployer no way to create the first account once registration is closed, and every setting (database, Redis, session and encryption keys) is a variable to type. The wrapper bakes the fixed settings into the image so the deploy form is empty, closes public registration, refuses to start without a strong admin password and three keys of at least 24 characters, and creates the admin account at boot with an idempotent database insert from `ADMIN_EMAIL` and `ADMIN_PASSWORD` (a restart leaves an existing account unchanged). Read from the upstream source and checked on a Railway deploy: sign-up answers `Registration is disabled`, the generated login signs in. Not reproduced on a Railway control of an incumbent listing.

**Using it.** Open the domain and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD`. Create a workspace and a form; everything is stored in MongoDB, so redeploys keep it.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `heyform` service)
- Private URL: `http://heyform.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `heyform` service (plain text; `ADMIN_EMAIL` is `admin@` plus the public domain)
- Auth: GraphQL at `POST /graphql` with `Content-Type: application/json` and an `x-device-id` header of your choosing on every call. `query{login(input:{email,password})}` returns `true` and sets the `HEYFORM_SESSION` cookie; send that cookie back on later calls. HeyForm answers HTTP 200 for a refused call and puts the refusal in the body (`UNAUTHORIZED`, `Registration is disabled`).
- Health: `GET /health` returns 200 without credentials; `GET /health/ready` reports `"mongo":"up","redis":"up"`

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mongo | `mongo:8.0@sha256:bdc216e9d5a6ec2cfdac789b5832fdab64cd32055f59885cae918a92de63c361` | Database |
| redis | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |
| heyform | `ghcr.io/bon5co/heyform-railway:3.0.7@sha256:5328891d19b20ec7fdc4bd7a8299e07dd6918af0e18286f3f05e38cc658186a5` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MONGO_INITDB_ROOT_PASSWORD` | mongo | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `ADMIN_PASSWORD` | heyform | (secret) |
| `MONGO_PASSWORD` | heyform | (secret) |
| `REDIS_PASSWORD` | heyform | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then G=$(awk -v m=$M "BEGIN{g=m/4/1073741824; if (g<0.25) g=0.25; printf \"%.2f\", g}"); else G=0.5; fi; export MONGO_INITDB_ROOT_USERNAME=root; echo "[railway] uid=$(id -u) wiredTigerCacheGB=$G owner=$(stat -c %u:%g /data/db)"; exec docker-entrypoint.sh mongod --ipv6 --bind_ip_all --wiredTigerCacheSizeGB $G'`
- **Volume:** `/data/db`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data --maxmemory 256mb --maxmemory-policy volatile-lru'`
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/packages/server/static/upload`

**Category:** Other

[View on Railway →](https://railway.com/deploy/heyform-or-just-updated-typeform-alterna)
