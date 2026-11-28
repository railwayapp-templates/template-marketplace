# Deploy Karrio shipping on Railway

Open-source shipping operations with API, dashboard, worker, and Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/karrio-shipping)

## About

Deploy the Karrio community shipping API and dashboard with a detached worker, PostgreSQL, and authenticated Redis. Railway generates the administrator and service secrets and keeps both data services private.

Karrio provides a unified API for carrier rates, shipping labels, tracking, webhooks, and connection management. This template packages the open-source community deployment as two public applications and three private supporting services, with durable PostgreSQL and Redis storage.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Karrio PostgreSQL | `postgres:17.12-alpine@sha256:f9cf3e1f0066f0eb0c48707d864f0ac5941e9ff454a072077d97a4d278d07d73` | Database |
| Karrio Redis | `redis:8.10.3-alpine@sha256:7958cfbb9d152f87dadfbc89f1b0b15938f0b81ff8982feb327476f4911935c3` | Database |
| Karrio Dashboard | `karrio/dashboard:2026.1.33@sha256:6fbc020aa5205cd6dad24fd0ade58153eaf55f16fb91e96322f9dcdf81440544` | Web service |
| Karrio Worker | `karrio/server:2026.1.33@sha256:d855bf731c973dfd0add95f6e722c458891a68dfb4945c36c68aba52d63eac90` | Worker |
| Karrio API | `karrio/server:2026.1.33@sha256:d855bf731c973dfd0add95f6e722c458891a68dfb4945c36c68aba52d63eac90` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Karrio PostgreSQL | karrio | - |
| `POSTGRES_USER` | Karrio PostgreSQL | (secret) | - |
| `POSTGRES_PASSWORD` | Karrio PostgreSQL | (secret) | Generated password for Karrio's private database. |
| `REDIS_PASSWORD` | Karrio Redis | (secret) | Generated password for the private durable task queue. |
| `PORT` | Karrio Dashboard | 3002 | - |
| `KARRIO_URL` | Karrio Dashboard | - | Server-side Karrio API URL, over HTTPS on the API's public domain because the API redirects plain HTTP. |
| `DASHBOARD_PORT` | Karrio Dashboard | 3002 | - |
| `AUTH_TRUST_HOST` | Karrio Dashboard | true | - |
| `NEXTAUTH_SECRET` | Karrio Dashboard | (secret) | Generated dashboard session signing secret. |
| `NEXT_PUBLIC_DASHBOARD_URL` | Karrio Dashboard | - | Public dashboard URL. |
| `NEXT_PUBLIC_KARRIO_PUBLIC_URL` | Karrio Dashboard | - | Public browser-facing Karrio API URL. |
| `USE_HTTPS` | Karrio Worker | True | - |
| `DEBUG_MODE` | Karrio Worker | False | - |
| `REDIS_HOST` | Karrio Worker | - | Private authenticated Redis task queue. |
| `REDIS_PORT` | Karrio Worker | 6379 | - |
| `SECRET_KEY` | Karrio Worker | (secret) | Django and JWT signing secret shared with the API. |
| `ALLOW_SIGNUP` | Karrio Worker | false | - |
| `ALLOWED_HOSTS` | Karrio Worker | * | - |
| `DASHBOARD_URL` | Karrio Worker | - | Dashboard URL that account-email links may point to. |
| `DATABASE_HOST` | Karrio Worker | - | Private PostgreSQL hostname. |
| `DATABASE_PORT` | Karrio Worker | 5432 | - |
| `REDIS_PASSWORD` | Karrio Worker | (secret) | - |
| `DATABASE_ENGINE` | Karrio Worker | postgresql_psycopg2 | - |
| `DETACHED_WORKER` | Karrio Worker | True | - |
| `DATABASE_PASSWORD` | Karrio Worker | (secret) | - |
| `DATABASE_USERNAME` | Karrio Worker | (secret) | - |
| `OTEL_SDK_DISABLED` | Karrio Worker | true | - |
| `PORT` | Karrio API | 5002 | - |
| `USE_HTTPS` | Karrio API | True | - |
| `DEBUG_MODE` | Karrio API | False | - |
| `REDIS_HOST` | Karrio API | - | Private Redis hostname used by the background task queue. |
| `REDIS_PORT` | Karrio API | 6379 | - |
| `SECRET_KEY` | Karrio API | (secret) | Generated Django and JWT signing secret shared with the worker. |
| `ADMIN_EMAIL` | Karrio API | admin@example.com | Initial administrator email; change it after first sign-in. |
| `ALLOW_SIGNUP` | Karrio API | false | - |
| `ALLOWED_HOSTS` | Karrio API | * | - |
| `DASHBOARD_URL` | Karrio API | - | Dashboard URL that account-email links and carrier OAuth results may point to. |
| `DATABASE_HOST` | Karrio API | - | Private PostgreSQL hostname. |
| `DATABASE_PORT` | Karrio API | 5432 | - |
| `ADMIN_PASSWORD` | Karrio API | (secret) | Generated password for the initial administrator. |
| `REDIS_PASSWORD` | Karrio API | (secret) | - |
| `DATABASE_ENGINE` | Karrio API | postgresql_psycopg2 | - |
| `DETACHED_WORKER` | Karrio API | True | - |
| `KARRIO_HTTP_PORT` | Karrio API | 5002 | - |
| `DATABASE_PASSWORD` | Karrio API | (secret) | - |
| `DATABASE_USERNAME` | Karrio API | (secret) | - |
| `KARRIO_PUBLIC_URL` | Karrio API | - | Public API URL used in instance metadata and callbacks. |
| `OTEL_SDK_DISABLED` | Karrio API | true | - |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -ec 'test -n "$REDIS_PASSWORD" && chown redis:redis /data && chmod 700 /data && find /data -mindepth 1 -maxdepth 1 ! -name lost+found -exec chown -R redis:redis {} + && umask 077 && rm -f /tmp/redis.conf && printf "requirepass \"%s\"\n" "$(printf %s "$REDIS_PASSWORD" | od -An -v -tx1 | tr -d " \n" | sed "s/../\\\\x&/g")" > /tmp/redis.conf && chown redis:redis /tmp/redis.conf && exec setpriv --reuid redis --regid redis --clear-groups redis-server /tmp/redis.conf --dir /data --appendonly yes'`
- **Volume:** `/data`
- **Start command:** `/bin/sh ./entrypoint`
- **Healthcheck:** `/signin`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/bash -ec 'until karrio migrate --check; do sleep 3; done; exec /bin/bash ./worker'`
- **Start command:** `/bin/bash ./entrypoint`
- **Healthcheck:** `/status/`

**Category:** Other

[View on Railway →](https://railway.com/deploy/karrio-shipping)
