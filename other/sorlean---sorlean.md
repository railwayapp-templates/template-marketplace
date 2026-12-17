# Deploy sorlean on Railway

Open-source headless ERP: every business rule in PostgreSQL, API generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sorlean)

## About

Sorlean is an open-source, headless system of record: an ERP whose PostgreSQL schema is the product. Every business rule, permission and state machine lives once, in the database, behind an OpenAPI contract generated from that schema. A web client, an AI assistant, a public storefront and your own agents are interchangeable heads over the same rules.

This template deploys the gateway (a small Python WSGI app serving the API, the web client at `/app/` and the Help Docs at `/docs`), PostgreSQL for all business data and rules, and Redis for rate limits, browser sessions and caches. On its first start Sorlean installs its PDF engine, loads the schema (261 tables, 184 business actions, 1,020 row-level security policies), and creates your company with its country's chart of accounts and taxes, plus an administrator. The gateway connects as a role with no privileges of its own, so row-level security decides what every caller can see and do.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| sorlean | [callmefredcom/sorlean](https://github.com/callmefredcom/sorlean) | Worker |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `SORLEAN_SECRET_KEY` | sorlean | (secret) |
| `SORLEAN_GATEWAY_PASSWORD` | sorlean | (secret) |
| `REDISPASSWORD` | Redis | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `python server/bootstrap.py serve`
- **Healthcheck:** `/health`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other · **Languages:** PLpgSQL, JavaScript, Python, HTML, CSS, Typst, Shell, TypeScript

[View on Railway →](https://railway.com/deploy/sorlean)
