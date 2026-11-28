# Deploy PG postgis & pg_vector on Railway

PostgreSQL with pgvector and PostGIS for AI embeddings and geospatial data

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pg-postgis-and-pgvector)

## About

A production-ready PostgreSQL database with two of the most popular extensions preinstalled: **pgvector** for storing and searching vector embeddings, and **PostGIS** for geospatial data and queries. Ideal for AI apps that also need location awareness, such as semantic search over places, RAG with geo filters, or recommendation engines.

This template runs a single PostgreSQL service on a persistent Railway volume, so your data survives redeploys and restarts. Credentials are generated automatically and exposed as service variables, so you can reference them from any other service in your project. Both extensions ship in the image; you only need to enable them once per database.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | [Rooler-ai/postgres-ha](https://github.com/Rooler-ai/postgres-ha) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `POSTGRES_DB` | railway | Default database created when image is started. |
| `DATABASE_URL` | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | (secret) | Password to connect to DB |

## Configuration

- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage · **Languages:** Rust, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/pg-postgis-and-pgvector)
