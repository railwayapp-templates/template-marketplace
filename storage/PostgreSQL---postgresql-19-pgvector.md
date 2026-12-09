# Deploy PostgreSQL on Railway

PostgreSQL 19 LTS| Postgre w/ SSL & optional pgvector| Postgres19 [Nov'26]

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postgresql-19-pgvector)

## About

Deploy PostgreSQL 19.0 (Postgre) with pgvector 1.0.0 preinstalled on Railway. One service, the database alone, zero input at deploy. The database runs a prebuilt image (ghcr.io/ninja-templates/postgres-19-pgvector:19.0) built from the official postgres:19.0 image plus pgvector 1.0.0 built from source, with the vector extension already created in your application database.

The database runs as a single Railway service with a persistent volume at /var/lib/postgresql. TLS is on by default: the server generates a self-signed certificate on first start, kept on the volume and valid for 3,650 days. Connect from another service in the same project with DATABASE_URL (also exposed as PGURL), or from outside Railway with DATABASE_PUBLIC_URL through the TCP proxy on port 5432. Set PG_SSL=off to disable TLS. TLS 1.3 key exchange offers the post-quantum hybrid X25519MLKEM768 (IETF RFC 10024) first, so clients that support it negotiate hybrid post-quantum key exchange; older clients fall back to X25519.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/ninja-templates/postgres-19-pgvector:19.0@sha256:6a4aecbad0834ef33510bffa72f6b17cf0d0da610285393942ab62e3b50e463d` | Database |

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
