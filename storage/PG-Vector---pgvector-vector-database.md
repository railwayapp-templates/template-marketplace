# Deploy PG Vector on Railway

PostgreSQL 18 with pgvector for embeddings and AI similarity search.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pgvector-vector-database)

## About

![PostgreSQL elephant logo](https://www.postgresql.org/media/img/about/press/elephant.png)

pgvector adds vector similarity search to PostgreSQL, with **23,000+ GitHub stars**: store embeddings next to your regular data and query them with SQL. This template runs PostgreSQL 18 with pgvector on Railway, ready for RAG, semantic search and recommendations. Pinecone's Standard plan has a $50/month minimum — a pgvector database on Railway typically costs a few dollars a month.

---

A dedicated vector database means another vendor, another bill and syncing data between systems. pgvector keeps embeddings in Postgres, so filters, joins and transactions work on vectors and the rest of your data together.

On Railway, Postgres 18 with pgvector runs on a persistent volume with generated credentials, a private hostname for your apps and a public TCP proxy for tools like psql or your laptop.

**Enable the extension once.** Connect and run `CREATE EXTENSION IF NOT EXISTS vector;` in each database that needs it. Then add a `vector(1536)` (or your model's dimension) column and an HNSW index for fast search.

Typical cost: **~$2–8/month** on Railway for small to medium datasets, plus volume storage. Pinecone's Standard plan has a $50/month minimum, and Supabase Pro starts at $25/month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pgvector | `pgvector/pgvector:pg18` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `POSTGRES_DB` | railway | Name of the default database |
| `DATABASE_URL` | - | Public URL |
| `POSTGRES_USER` | (secret) | Name of the initial user |
| `PGHOST_PRIVATE` | - | Private domain |
| `PGPORT_PRIVATE` | 5432 | Private port |
| `POSTGRES_PASSWORD` | (secret) | The Postgres password |
| `DATABASE_URL_PRIVATE` | - | Private URL |

## Configuration

- **Start command:** `/bin/sh -c "unset PGPORT; docker-entrypoint.sh postgres --port=5432"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/pgvector-vector-database)
