# Deploy Convex Self-Hosted Backend + Dashboard (Postgres 18) on Railway

Reactive TypeScript backend with dashboard, on Postgres 18.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/convex-self-hosted-backend-dashboard-pos)

## About

Convex is a reactive backend for TypeScript apps: a document database, server functions, scheduling, file storage and live queries in one. This community template runs the self-hosted Convex backend and its dashboard on Railway with PostgreSQL 18 as the database, a volume for files and indexes, and an admin key printed in the deploy log.

With Convex you write queries, mutations and actions as TypeScript functions in a `convex/` folder, push them with `npx convex deploy`, and clients subscribe to query results that update in real time. The open-source backend is the same engine that runs Convex's cloud, packaged as a Docker image. Self-hosting it means running that backend next to a database, giving it public URLs for the API and HTTP actions, keeping its files on persistent storage, and getting an admin key for the dashboard and CLI. This template sets the public origins from Railway's domain, stores documents in PostgreSQL 18 over the private network, keeps uploaded files, modules and search indexes on a volume, checks the instance secret at every start, and prints the admin key so you do not need SSH.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Convex Backend | [baranberkay96/convex-railway](https://github.com/baranberkay96/convex-railway) (branch: main) (root: /services/backend) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Convex Dashboard | `ghcr.io/convex/convex-dashboard:9fde7cb10083b101c27cd99a83553ce59d7b2034@sha256:85c1726baa1cb10bfdce9cb2ed40a116effa001487e6eb32efe2c1063b776756` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Convex Backend | 3210 | Convex API port (public domain target and healthcheck). HTTP actions are served under /http on the same port. |
| `RUST_LOG` | Convex Backend | info | Backend log level. |
| `POSTGRES_URL` | Convex Backend | - | Postgres server over the private network (no database name: Convex adds it). |
| `INSTANCE_NAME` | Convex Backend | convex-self-hosted | Instance name; also part of the admin key and the Postgres database name (dashes become underscores). Keep it unless you create that database. |
| `DISABLE_BEACON` | Convex Backend | true | Do not send the anonymous self-hosted usage beacon to Convex. |
| `INSTANCE_SECRET` | Convex Backend | (secret) | Instance secret (64 hex characters). Generated; the admin key is derived from it. Changing it invalidates every admin key. |
| `CONVEX_SITE_ORIGIN` | Convex Backend | - | Public URL of HTTP actions (Convex Auth callbacks, webhooks). |
| `DO_NOT_REQUIRE_SSL` | Convex Backend | 1 | Connect to Postgres over the private network without TLS (Railway's self-signed Postgres certificate is rejected by the backend). Empty = require verified TLS. |
| `CONVEX_CLOUD_ORIGIN` | Convex Backend | - | Public URL of the Convex API (CONVEX_SELF_HOSTED_URL / VITE_CONVEX_URL in your app). Change it when you add a custom domain. |
| `CONVEX_LOG_ADMIN_KEY` | Convex Backend | true | Print the admin key in the deploy log at start. Set false once you have stored it. |
| `DISABLE_METRICS_ENDPOINT` | Convex Backend | true | Keep the Prometheus /metrics endpoint off on the public domain. |
| `DOCUMENT_RETENTION_DELAY` | Convex Backend | 172800 | Seconds of document history kept (2 days, upstream self-hosted default). |
| `POSTGRES_DB` | Postgres | convex_self_hosted | Database created on the first start; Convex uses the database named after INSTANCE_NAME (dashes become underscores). |
| `DATABASE_URL` | Postgres | - | Private connection URL of the Convex database. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated). |
| `CONVEX_POSTGRES_URL` | Postgres | - | Server URL without a database name, the form the Convex backend expects. |
| `PORT` | Convex Dashboard | 6791 | Dashboard port. |
| `HOSTNAME` | Convex Dashboard | 0.0.0.0 | Listen address of the dashboard server. |
| `NEXT_PUBLIC_DEPLOYMENT_URL` | Convex Dashboard | - | Backend the dashboard manages. Login needs the admin key from the backend's deploy log. |

## Configuration

- **Healthcheck:** `/version`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/convex/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`

**Category:** Other · **Tags:** convex, backend, database, realtime, typescript · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/convex-self-hosted-backend-dashboard-pos)
