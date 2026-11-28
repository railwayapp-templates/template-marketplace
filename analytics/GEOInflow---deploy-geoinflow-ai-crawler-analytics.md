# Deploy GEOInflow on Railway

Self-hosted GEO analytics: track AI crawlers and AI-referred visits

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-geoinflow-ai-crawler-analytics)

## About

GEOInflow is a self-hosted web and AI crawler analytics platform for Generative Engine Optimization, for site owners, publishers, and GEO teams.

Running GEOInflow on Railway keeps analytics data in your own project. This is independent community packaging of upstream commit 13c32ec, not affiliated with or endorsed by the GEOInflow publishers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:16-alpine@sha256:aa6cb33cf4c19c765cefcf48d96176258800870a9a1e930ad126200f9d825139` | Database |
| Redis | `redis:7.4-alpine` | Database |
| geoinflow | `ghcr.io/onepush-dev/geoinflow:1.2.0-13c32ec-r3` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password of the bundled Postgres database, generated per deploy. |
| `APP_SECRET` | geoinflow | (secret) | Secret used to sign sessions and tokens; generated per deploy. |
| `DATABASE_URL` | geoinflow | - | Postgres connection string, built from the Postgres service (private network). |
| `LIEKAN_PUBLIC_URL` | geoinflow | - | Public https address of the app (the Railway domain). |
| `LIEKAN_ADMIN_PASSWORD` | geoinflow | (secret) | Password for the admin user, generated per deploy; replaces the published default on first start. |
| `TWO_FACTOR_ENCRYPTION_KEY` | geoinflow | - | 64-character hex key that encrypts two-factor secrets; generated per deploy. |
| `LIEKAN_ANALYTICS_REDIS_URL` | geoinflow | - | Redis address for the analytics queue, from the Redis service (private network). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `redis-server --bind '* -::*' --protected-mode no --maxmemory 256mb --maxmemory-policy allkeys-lru --save '' --appendonly no`
- **Healthcheck:** `/api/heartbeat`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/managed-geo`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/deploy-geoinflow-ai-crawler-analytics)
