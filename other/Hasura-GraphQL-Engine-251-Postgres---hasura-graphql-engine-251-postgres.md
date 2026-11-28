# Deploy Hasura GraphQL Engine 2.51 (Postgres) on Railway

Instant GraphQL and REST APIs on Postgres, console behind admin secret.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hasura-graphql-engine-251-postgres)

## About

Hasura GraphQL Engine gives you an instant, real-time GraphQL API, and REST endpoints, over a PostgreSQL database, with role-based permissions, event triggers, scheduled triggers and remote schemas. This template runs Hasura v2.51 Community Edition with PostgreSQL 18 and an admin secret that is always on.

Hasura is a stateless Haskell server. It reads your Postgres schema and serves queries, mutations and subscriptions, enforcing row- and column-level permissions per role. Its own configuration, called metadata (tracked tables, relationships, permissions, triggers, actions), is stored in the `hdb_catalog` schema; this template keeps it in the same Postgres database as your data, which is also connected as the `default` source.

Without an admin secret, anyone who finds a Hasura URL has full admin access. This template generates `HASURA_GRAPHQL_ADMIN_SECRET`, protects the web console and admin API with it, and refuses to start open: an empty or short secret is replaced by a random one and the log explains the fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Hasura | [baranberkay96/hasura-railway](https://github.com/baranberkay96/hasura-railway) (branch: main) (root: /services/hasura) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Hasura (metadata and default source). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Hasura | 8080 | Port Hasura listens on. |
| `HASURA_GRAPHQL_DEV_MODE` | Hasura | false | Detailed internal errors in responses (keep false in production). |
| `HASURA_GRAPHQL_JWT_SECRET` | Hasura | (secret) | Optional. JWT config as JSON, e.g. {"type":"HS256","key":"..."}, for end-user auth. |
| `HASURA_GRAPHQL_SERVER_HOST` | Hasura | * | Listen on IPv4 and IPv6. |
| `HASURA_GRAPHQL_ADMIN_SECRET` | Hasura | (secret) | Admin secret for the console and admin API (16+ characters). Send it as x-hasura-admin-secret. |
| `HASURA_GRAPHQL_DATABASE_URL` | Hasura | - | Default data source connected on first start (the same Postgres). |
| `HASURA_GRAPHQL_ENABLE_CONSOLE` | Hasura | true | Serve the web console at /console (asks for the admin secret). |
| `HASURA_GRAPHQL_ENABLE_TELEMETRY` | Hasura | false | Anonymous usage telemetry. |
| `HASURA_GRAPHQL_ENABLED_LOG_TYPES` | Hasura | startup,http-log,webhook-log,websocket-log | Log types written to the Railway logs. |
| `HASURA_GRAPHQL_UNAUTHORIZED_ROLE` | Hasura | - | Optional. Role for requests without credentials (e.g. anonymous). Empty = rejected. |
| `HASURA_GRAPHQL_CONSOLE_ASSETS_DIR` | Hasura | /srv/console-assets | Serve console assets from the image instead of a CDN. |
| `HASURA_GRAPHQL_METADATA_DATABASE_URL` | Hasura | - | Postgres for Hasura metadata (hdb_catalog schema), same database as the data. |
| `HASURA_GRAPHQL_GRACEFUL_SHUTDOWN_TIMEOUT` | Hasura | 25 | Seconds to finish in-flight requests on redeploy. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Tags:** hasura, graphql, rest-api, postgres, api · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/hasura-graphql-engine-251-postgres)
