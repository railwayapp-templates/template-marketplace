# Deploy pgvector on Railway

pgvector 0.8.7 [Dec '26]| Postgres 18 Vector DB (AI Embeddings, RAG) |pgvector-pg18

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pgvector-2)

## About

Deploy PostgreSQL 18 with pgvector 0.8.7 on Railway, from the pgvector project's official image. One service, the database alone, zero input at deploy. The image is the stock pgvector build (pgvector/pgvector:pg18, floating tag), so a deploy picks up the newest pgvector on the PG18 line.

The database runs as a single Railway service with a persistent volume at /var/lib/postgresql. Connect from another service in the same project with DATABASE_URL (also exposed as PGURL), or from outside Railway with DATABASE_PUBLIC_URL through the TCP proxy on port 5432. After deploy, run CREATE EXTENSION vector in your application database, then create a vector column and query it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:pg18` | Database |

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
