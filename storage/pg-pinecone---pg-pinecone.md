# Deploy pg-pinecone on Railway

Open-source search on Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pg-pinecone)

## About

[pg_pinecone](https://github.com/pinecone-io/pg_pinecone) is an open-source Postgres extension for vector & full-text search on the data you already store, built on the engine Pinecone runs at scale. You use the same SQL as pgvector. A filter such as a tenant applies during the search, and the rows stay in Postgres. When a table needs more scale, send its search to Pinecone as a [remote backend](https://www.pinecone.io/blog/introducing-pg-pinecone/). Your queries stay the same.

This template deploys PostgreSQL 18 with pg_pinecone installed. Railway keeps the data on a volume and gives you a connection URL. The `railway` database already has the extensions enabled.

Use `DATABASE_URL` from other services in the project. Use `DATABASE_PUBLIC_URL` from your own computer.

```sql
CREATE TABLE items (
    id bigint PRIMARY KEY,
    embedding vector(3)
);

INSERT INTO items VALUES (1, '[1,2,3]'), (2, '[4,5,6]'), (3, '[7,8,9]');

SELECT pinecone.create_index('items', 'embedding');

SELECT id FROM items ORDER BY embedding <=> '[1,2,4]' LIMIT 2;
```

That search runs inside Postgres.

A Pinecone API key adds a few optional tools. Turn them on one at a time:

- A remote backend, when you need more scale
- `embed()`, to turn text into vectors from SQL
- Keyword search, and search that combines keywords with vectors
- `rerank()`, to put the best results first

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pg-pinecone | `pineconeteam/pg_pinecone:pg18` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `POSTGRES_DB` | railway | Database name created on first boot. The default is railway. |
| `DATABASE_URL` | - | Private connection URL for other services in this Railway project. |
| `POSTGRES_USER` | (secret) | Database username. The default is postgres. |
| `POSTGRES_PASSWORD` | (secret) | Database password. Railway generates a new one for each deploy. |
| `DATABASE_PUBLIC_URL` | - | Connection URL for tools on your own computer. |

## Configuration

- **Start command:** `/bin/sh -c 'unset PGHOST PGPORT; mkdir -p /docker-entrypoint-initdb.d; printf "%s\n" "CREATE EXTENSION IF NOT EXISTS vector;" "CREATE EXTENSION IF NOT EXISTS pg_pinecone;" > /docker-entrypoint-initdb.d/00-pg-pinecone.sql; exec docker-entrypoint.sh postgres -c shared_preload_libraries=pg_pinecone --port=5432'`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/pg-pinecone)
