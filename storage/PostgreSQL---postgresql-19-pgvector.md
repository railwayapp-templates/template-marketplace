# Deploy PostgreSQL on Railway

PostgreSQL 19 LTS| Postgre w/ SSL & optional pgvector| Postgres19 [Nov'26]

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postgresql-19-pgvector)

## About

Deploy PostgreSQL 19.0 (Postgre) with pgvector 0.8.7 preinstalled on Railway. One service, the database alone, zero input at deploy. The database runs a prebuilt image (ghcr.io/ninja-templates/postgres-19-pgvector:19.0) built from the official postgres:19.0 image plus pgvector 0.8.7 from PGDG, with the vector extension already created in your application database.

The database runs as a single Railway service with a persistent volume at /var/lib/postgresql. TLS is on by default: the server generates a self-signed certificate on first start, kept on the volume and valid for 3,650 days. Connect from another service in the same project with DATABASE_URL (also exposed as PGURL), or from outside Railway with DATABASE_PUBLIC_URL through the TCP proxy on port 5432. Set PG_SSL=off to disable TLS.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/ninja-templates/postgres-19-pgvector:19.0@sha256:20493d4e7a1d6074c36cf129060c6b0e48be5d7a69d4c57748124c1207217d7b` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PGURL` | - | Full PostgreSQL connection URL for this database. |
| `PG_SSL` | on | on: self-signed TLS, accepts sslmode=require; off disables TLS |
| `POSTGRES_DB` | railway | Name of the default database created at first start. |
| `POSTGRES_USER` | (secret) | Username for the PostgreSQL superuser account. |
| `POSTGRES_PASSWORD` | (secret) | Password for the PostgreSQL superuser. A random password is generated for each deploy. |
| `POSTGRES_INIT_DUMP_URL` | - | Optional https URL of a .sql or .sql.gz dump, applied once at first start on an empty data directory |
| `POSTGRES_INIT_DUMP_BASE64` | - | Optional base64-encoded pg_dump SQL (plain or gzipped), applied once at first start on an empty data directory |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/postgresql-19-pgvector)
