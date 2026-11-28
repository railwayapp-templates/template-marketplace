# Deploy ToolJet Low-Code Platform on Railway

ToolJet CE internal tools with PostgreSQL, ToolJet Database and admin

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tooljet-low-code-platform)

## About

ToolJet is an open-source low-code builder for internal tools. You drag tables, forms, charts and buttons onto pages, connect them to PostgreSQL, MySQL, REST APIs, Google Sheets and dozens of other sources through queries, and release the result as an app your team signs in to. Its built-in ToolJet Database gives apps tables without a separate database.

The template runs ToolJet Community Edition 3.21.96-lts from the official image, pinned by digest, as four services: ToolJet, PostgreSQL 16 on a 5 GB volume, PostgREST 12.2 for the ToolJet Database, and a small Caddy router that is the only public service. You enter the first admin's email when you deploy; the password is generated and shown in the ToolJet App variables. The admin is created before ToolJet can be reached, so nobody else can claim the instance, and self-service sign-up starts off.

The router also closes an upstream ToolJet 3.21.96 bug: four token-lookup routes match an arbitrary user when the token is missing, so one anonymous request can reveal the admin's email address and lock the admin out. The router passes those routes only with the token that ToolJet's own invitation and reset links carry.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PostgreSQL | `postgres:16.16-alpine@sha256:1d5b02d3a9941fbd52437db4107f8c52d6297dac553ca1e5c299ebb3756b4857` | Database |
| ToolJet | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |
| ToolJet App | `tooljet/tooljet-ce:v3.21.96-lts@sha256:0e60448c5a3498952a31ce0de0e93e3497acc6aadad31ac8c070f7ec138f61e4` | Worker |
| PostgREST | `postgrest/postgrest:v12.2.12@sha256:5f4ce744539bbba786b4e24dbbd95bdb2a956dcf568c5374995a0ff4a68f5bd2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | PostgreSQL | tooljet_production | Database created on the first boot; ToolJet uses it as its application database. |
| `POSTGRES_USER` | PostgreSQL | (secret) | PostgreSQL superuser that ToolJet and PostgREST connect as. Do not change it after the first boot. |
| `POSTGRES_PASSWORD` | PostgreSQL | (secret) | Generated PostgreSQL password. Do not change it after the first boot. |
| `PORT` | ToolJet | 8080 | Port of the public router. Railway routes the domain and health check here; keep 8080. |
| `TOOLJET_APP_ADDRESS` | ToolJet | - | Private address of the ToolJet App service that the router forwards to. |
| `TOOLJET_TRUSTED_PROXIES` | ToolJet | 100.64.0.0/10 | Railway's edge range. The router takes the visitor's address from X-Real-IP only from these peers. |
| `PORT` | ToolJet App | 3000 | Private port of ToolJet. The router and the health check use it; the start command requires 3000. |
| `PG_DB` | ToolJet App | - | Name of ToolJet's application database. |
| `PG_HOST` | ToolJet App | - | PostgreSQL host for ToolJet's application database. |
| `PG_PASS` | ToolJet App | - | PostgreSQL password for ToolJet's application database. |
| `PG_PORT` | ToolJet App | 5432 | PostgreSQL port for ToolJet's application database. |
| `PG_USER` | ToolJet App | (secret) | PostgreSQL user for ToolJet's application database. |
| `PGRST_HOST` | ToolJet App | - | Private URL of the PostgREST service that serves ToolJet Database tables. |
| `TOOLJET_DB` | ToolJet App | tooljet_db | Name of the database that holds ToolJet Database tables. ToolJet creates it on the first boot. |
| `TOOLJET_HOST` | ToolJet App | - | Public URL of ToolJet, used for links, cookies and OAuth callbacks. Set it to https://your-domain after adding a custom domain. |
| `SECRET_KEY_BASE` | ToolJet App | (secret) | Generated key that signs ToolJet sessions. Changing it signs everyone out. |
| `TOOLJET_DB_HOST` | ToolJet App | - | PostgreSQL host for the ToolJet Database. |
| `TOOLJET_DB_PASS` | ToolJet App | - | PostgreSQL password for the ToolJet Database. |
| `TOOLJET_DB_PORT` | ToolJet App | 5432 | PostgreSQL port for the ToolJet Database. |
| `TOOLJET_DB_USER` | ToolJet App | (secret) | PostgreSQL user for the ToolJet Database. |
| `PGRST_JWT_SECRET` | ToolJet App | (secret) | Secret ToolJet signs PostgREST requests with. Must equal PostgREST's PGRST_JWT_SECRET. |
| `LOCKBOX_MASTER_KEY` | ToolJet App | - | Generated 32-byte hex key that encrypts data source credentials. Never change it after the first boot, or stored credentials become unreadable. |
| `TOOLJET_ADMIN_EMAIL` | ToolJet App | - | Email address you sign in with as the first ToolJet admin. The start command creates this account on the first boot. |
| `TOOLJET_ADMIN_PASSWORD` | ToolJet App | (secret) | Generated password of the first admin. Keep it set (16 to 100 characters) or the App refuses to start; changing it later does not change the login. |
| `PORT` | PostgREST | 3001 | PostgREST admin port. Railway's health check calls /live on it. |
| `PGRST_DB_URI` | PostgREST | - | Connection to the ToolJet Database (tooljet_db) on PostgreSQL. connect_timeout=5 lets PostgREST reconnect within seconds after PostgreSQL restarts instead of waiting minutes on the old address. |
| `PGRST_JWT_SECRET` | PostgREST | (secret) | Generated secret that PostgREST requires on every request (at least 32 letters and digits). Anonymous requests are refused. |
| `PGRST_SERVER_HOST` | PostgREST | * | Listen on IPv4 and IPv6 so ToolJet reaches PostgREST over Railway's private network. |
| `PGRST_SERVER_PORT` | PostgREST | 3000 | Private API port that ToolJet calls. |
| `PGRST_DB_PRE_CONFIG` | PostgREST | postgrest.pre_config | Function ToolJet creates to expose each workspace's schema. Keep postgrest.pre_config. |
| `PGRST_ADMIN_SERVER_PORT` | PostgREST | 3001 | Private admin port that serves /live and /ready. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -ec "printf %s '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' | base64 -d | gzip -dc >/tmp/router-start.sh; exec /bin/sh /tmp/router-start.sh"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/bash -ec "printf %s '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' | base64 -d | gzip -dc >/tmp/tooljet-start.sh; cd /app; exec /usr/bin/tini -g -- /bin/bash /tmp/tooljet-start.sh"`
- **Healthcheck:** `/api/health`
- **Healthcheck:** `/live`

**Category:** Other

[View on Railway →](https://railway.com/deploy/tooljet-low-code-platform)
