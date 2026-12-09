# Deploy pgvector on Railway

pgvector 1.0.0 [Dec '26] | PostgreSQL 19 Vector DB for AI | pgvector-pg19

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pgvector-2)

## About

Deploy PostgreSQL 19 with pgvector 1.0.0 on Railway, from the pgvector project's official image. One service, the database alone, zero input at deploy. Embeddings, RAG retrieval, and semantic search run in plain SQL next to the relational rows they describe, so the vectors live in the database you already run.

> Need TLS, the extension pre-created, or a pinned version instead of a floating tag? Use our [PostgreSQL template](https://railway.com/deploy/postgresql-19-pgvector): the same PostgreSQL 19.0 and pgvector 1.0.0, with TLS on by default (including post-quantum hybrid key exchange) and `CREATE EXTENSION vector` already run.

The database runs as a single Railway service with a persistent volume at /var/lib/postgresql. The image is the stock pgvector image (`pgvector/pgvector:pg19`, floating tag), so a fresh deploy picks up the newest pgvector on the PG19 line, and redeploying an existing service moves it to the current patch release. Connect from your app with DATABASE_URL over the private network, or from outside Railway with DATABASE_PUBLIC_URL through the TCP proxy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:pg19` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PGURL` | - | Connection string for other services in the same project. Built from the Postgres user, generated password, private domain, and database name. |
| `POSTGRES_DB` | railway | Name of the application database created at first start. railway unless you change it. |
| `DATABASE_URL` | - | Standard connection string for apps and ORMs, over the private network. Same value as PGURL. |
| `POSTGRES_USER` | (secret) | Postgres superuser created at first start. postgres unless you change it. |
| `POSTGRES_PASSWORD` | (secret) | Generated automatically at deploy time. A URL-safe password, because it is embedded in the connection strings. |
| `DATABASE_PUBLIC_URL` | - | Public connection string through the TCP proxy, for tools outside Railway. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/pgvector-2)
