# Deploy ParadeDB on Railway

One Postgres for your app data, full-text & vector search, and aggregates.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paradedb)

## About

When Postgres queries get too slow, developers usually reach for systems like Elasticsearch. [ParadeDB](https://paradedb.com) makes text and vector search, filters, facets, and joins fast in Postgres, so you can keep scaling with it.

This Railway template deploys ParadeDB Community as a single-node Postgres database. It runs the ParadeDB Docker image with persistent storage and provides private and public connection strings. You can connect using your existing Postgres clients, drivers, and tools.

Search indexes live inside Postgres and are updated transactionally with your data. There is no separate search service or ETL pipeline to manage.

Once deployed, follow the guides to [create your first index](https://www.paradedb.com/docs/start/create-your-first-index) and [run your first queries](https://www.paradedb.com/docs/start/run-queries).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ParadeDB | `paradedb/paradedb:latest` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `POSTGRES_DB` | paradedb | Default database created when image is started. |
| `DATABASE_URL` | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Start command:** `/bin/sh -c "unset PGHOST; unset PGPORT; exec docker-entrypoint.sh postgres --port=5432 -c listen_addresses=*"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage · **Verified:** Yes

[View on Railway →](https://railway.com/deploy/paradedb)
