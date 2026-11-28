# Deploy pgvector-pg19 on Railway

PostgreSQL 19 vector database for AI: embeddings, RAG, semantic search

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pgvector-pg19)

## About

`pgvector-pg19` is PostgreSQL 19 with the pgvector extension built in: a vector database for
AI where embeddings, RAG and semantic search run in plain SQL, next to the relational rows they
describe. It replaces a separate vector store such as Pinecone, Qdrant, Weaviate or Chroma, and
with it the second datastore you would otherwise keep in sync, back up and pay for. One click gives
you a persistent volume, a generated password, and both a private and a public connection string.

This template runs the official `pgvector/pgvector:pg19` image as a single Railway service with a
persistent volume. The `pg19` tag tracks the latest PostgreSQL 19 build - so redeploying the
service picks up patch releases automatically.

A public TCP proxy is enabled, to allow connecting from any PostgreSQL client, like `psql`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pgvector | `pgvector/pgvector:pg19` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `POSTGRES_DB` | railway | Name of the database created on first boot. |
| `DATABASE_URL` | - | [Do not change] Connection string for other services in this project, over the private network. |
| `POSTGRES_USER` | (secret) | Superuser name, created on first boot. |
| `POSTGRES_PASSWORD` | (secret) | Superuser password, set on first boot. |
| `DATABASE_PUBLIC_URL` | - | [Do not change] Connection string from outside Railway (psql, BI tools etc). Credentials are included. |

## Configuration

- **Start command:** `/bin/sh -c "unset PGPORT; docker-entrypoint.sh postgres --port=5432"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data/`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/pgvector-pg19)
