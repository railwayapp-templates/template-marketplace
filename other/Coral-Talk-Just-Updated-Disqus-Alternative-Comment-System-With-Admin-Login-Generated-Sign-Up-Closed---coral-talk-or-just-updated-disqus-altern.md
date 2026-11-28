# Deploy Coral Talk | (Just Updated) Disqus Alternative, Comment System With Admin Login Generated, Sign-Up Closed on Railway

Coral Talk self-hosted comment system, Disqus alternative, MongoDB, Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/coral-talk-or-just-updated-disqus-altern)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin login, the signing secret and the database and Redis passwords are generated, the server cannot start without them, and the admin account exists before the first request. Coral Talk is a self-hosted comment system for news sites and blogs, an open-source alternative to Disqus with threaded comments, a moderation queue, user and story management, an embeddable comment stream and a GraphQL API.

This template runs three services: **coral**, the upstream Coral Talk image (v9.11.9) pinned by digest through a thin wrapper, **mongo**, a MongoDB 8.0 database with a volume at `/data/db` that holds comments, users and the tenant, and **redis**, a Redis 8 instance with a volume at `/data` that holds the cache, rate limits and job queues. Coral keeps nothing on its own disk, so the `coral` service has no volume. One public domain serves the comment stream, the admin at `/admin` and the GraphQL API. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /api/health`.

**What the wrapper fixes.** Upstream has no first account until someone opens the `/install` page in a browser, and that page is public until it is used: whoever reaches a fresh deploy first becomes the owner. Every setting (MongoDB and Redis addresses, signing secret) is also a variable to type. The wrapper bakes the fixed settings into the image so the deploy form is empty, starts the server on a loopback port, installs the tenant and the admin account from `ADMIN_EMAIL` and `ADMIN_PASSWORD`, closes public registration through the settings API, and only then starts the real server on `PORT`, so the install page is never reachable from outside. It refuses to start without a strong admin password and signing secret, and a restart leaves the existing account and settings unchanged. It also patches the sign-up handler to answer 403 where upstream answers HTTP 500 for a closed registration. Read from the upstream source and checked on a Railway deploy: sign-up answers 403, a second install answers `TENANT_INSTALLED_ALREADY`, the generated login signs in. Not reproduced on a Railway control of an incumbent listing.

**Using it.** Open the domain's `/admin` and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD`, then add your site's origin under Configure > General and embed the comment stream script on your pages. Everything is stored in MongoDB, so redeploys keep it.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `coral` service)
- Private URL: `http://coral.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `coral` service (plain text; `ADMIN_EMAIL` is `admin@` plus the public domain)
- Auth: `POST /api/auth/local` with `{"email","password"}` returns `{"token":"JWT"}`; send it as `Authorization: Bearer JWT` to the GraphQL API at `POST /api/graphql` with `Content-Type: application/json`. A wrong password answers `401`; a GraphQL call without a token answers HTTP 400 `RAW_QUERY_NOT_AUTHORIZED`.
- Health: `GET /api/health` returns 200 `OK` without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |
| coral | `ghcr.io/bon5co/coral-railway:9.11.9@sha256:8311d925d69951873907f8aa37162b99e8aca38c2ff1c3f8056452aee3180a70` | Web service |
| mongo | `mongo:8.0@sha256:bdc216e9d5a6ec2cfdac789b5832fdab64cd32055f59885cae918a92de63c361` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | redis | (secret) |
| `ADMIN_PASSWORD` | coral | (secret) |
| `MONGO_PASSWORD` | coral | (secret) |
| `REDIS_PASSWORD` | coral | (secret) |
| `SIGNING_SECRET` | coral | (secret) |
| `MONGO_INITDB_ROOT_PASSWORD` | mongo | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data --maxmemory 256mb --maxmemory-policy volatile-lru'`
- **Volume:** `/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then G=$(awk -v m=$M "BEGIN{g=m/4/1073741824; if (g<0.25) g=0.25; printf \"%.2f\", g}"); else G=0.5; fi; export MONGO_INITDB_ROOT_USERNAME=root; echo "[railway] uid=$(id -u) wiredTigerCacheGB=$G owner=$(stat -c %u:%g /data/db)"; exec docker-entrypoint.sh mongod --ipv6 --bind_ip_all --wiredTigerCacheSizeGB $G'`
- **Volume:** `/data/db`

**Category:** Other

[View on Railway →](https://railway.com/deploy/coral-talk-or-just-updated-disqus-altern)
