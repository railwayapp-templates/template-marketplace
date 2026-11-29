# Deploy PostgreSQL19 on Railway

Postgres19 + pgvector with SSL on by default

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postgresql-19-pgvector)

## About

# PostgreSQL 19 + pgvector — Railway Template

PostgreSQL **19.0** with **builtin pgvector support for AI
work**: pgvector 0.8.7 is included for AI workloads, vector
search, and embeddings, and the `vector` extension is created
in your database at first start. Plain Postgres use is
completely unaffected: if you never touch the vector
extension, this is simply PostgreSQL 19 with TLS on by
default. Ready to deploy on Railway. Single node, SCRAM
authentication, persistent volume.

## Why this exists

PostgreSQL 19 went generally available on 19 November 2026, and
Railway had no standalone PostgreSQL 19 template; its own
database template still runs 18. This template shipped on day
one with its own image built from **PGDG** packages, because
Docker Hub's official `postgres` image had no 19 tags yet and
waiting would have wasted the release window. The official tags
landed on 20 November 2026 and the template moved onto the
official image the same day, keeping pgvector from PGDG. On
23 November 2026 the base moved again, to the pgvector
project's own image, which is PostgreSQL 19.0 with pgvector
built in by the team that maintains it: the more trustworthy
base for a template other people deploy, and one less install
step to go wrong. On 27 November 2026 the base moved back
to the official `postgres:19.0` image plus pgvector 0.8.7
from PGDG, on Ahmed's call: he prefers the official base
image. The template now deploys a prebuilt image,
`ghcr.io/adeelahmedkhan/postgres-19-pgvector:19.0`, built by
GitHub Actions from this repo's Dockerfile. PostgreSQL 14 reached end of life on
12 November 2026, so 19 is both the new-project default and
the upgrade target.

What is new in 19: REPACK is now a core command for online table
rebuilds, and WAIT gives read-your-writes consistency on
standbys. A few late features were reverted before release
(SQL/PGQ graph queries among them), so this template claims
nothing about those.

## What you get

- PostgreSQL 19.0 with pgvector 0.8.7, on the official
  `postgres:19.0` image (pinned by tag and digest in the
  Dockerfile) plus pgvector 0.8.7 from PGDG, the PostgreSQL
  project's own apt repository
- Deploys from a prebuilt image,
  `ghcr.io/adeelahmedkhan/postgres-19-pgvector:19.0`, built by
  GitHub Actions from this repo's Dockerfile; no build runs
  at deploy time
- pgvector 0.8.7 installed for AI work (vector search,
  embeddings), with `CREATE EXTENSION vector` already run in
  your application database. If you don't need vectors,
  ignore it: plain Postgres works exactly as usual
- SCRAM-SHA-256 password authentication; a wrong password is
  rejected, verified in testing
- TLS on by default: the server generates a self-signed
  certificate on first start (kept on the volume, so it survives
  restarts, and valid for 3,650 days, so there is no renewal
  step) and accepts encrypted connections with
  `sslmode=require`. Set `PG_SSL=off` to disable it. Plain
  connections keep working either way.
- Optional first-boot dump import: point
  `POSTGRES_INIT_DUMP_URL` at a `.sql` or `.sql.gz` dump, or
  paste one base64-encoded in `POSTGRES_INIT_DUMP_BASE64`, and
  it is applied once, on the first start against an empty data
  directory. A broken dump fails the first boot loudly instead
  of leaving a half-imported database behind.
- Optional scheduled backups: this repo includes a small
  add-on service (`services/backup/`) you can deploy
  alongside the database. It runs `pg_dump` daily at 03:15
  UTC into a Railway Bucket, verifies each archive is
  readable before uploading, and keeps the newest 14 dumps
  (`BACKUP_RETENTION_COUNT`). It is not part of the template
  deploy itself.
- A persistent volume at `/var/lib/postgresql` (the image keeps data in its versioned subdirectory, `19/docker`)
- The standard Postgres variable contract: `POSTGRES_USER`,
  `POSTGRES_PASSWORD`, `POSTGRES_DB`

## Variables

| Variable | Value |
| --- | --- |
| `POSTGRES_USER` | `postgres` unless you change it |
| `POSTGRES_PASSWORD` | Generated at deploy time by the template |
| `POSTGRES_DB` | `railway` unless you change it |
| `PG_SSL` | `on` by default; `off` disables TLS |
| `POSTGRES_INIT_DUMP_URL` | Optional; empty means no import |
| `POSTGRES_INIT_DUMP_BASE64` | Optional; empty means no import |
| `BACKUP_RETENTION_COUNT` | `14` on the optional backup add-on |

Connect from another service in the same project with the
reference variable `DATABASE_URL` (the same value is also
exposed as `PGURL`). From outside Railway, use
`DATABASE_PUBLIC_URL`, which routes through the TCP proxy
the template enables on port 5432. For an encrypted
connection add `?sslmode=require` to the connection string;
the certificate is self-signed, so `sslmode=verify-full`
cannot validate it. Clients set to verify-full by default
(some drivers, including Prisma without parameters and
psycopg) should use `sslmode=require`, or set `PG_SSL=off`
if TLS is not needed.

The vector extension is already created in your database,
so you can go straight to work:

```sql
CREATE TABLE items (id bigserial PRIMARY KEY, embedding vector(3));
INSERT INTO items (embedding) VALUES ('[1,2,3]'), ('[4,5,6]');
SELECT * FROM items ORDER BY embedding <=> '[3,1,2]' LIMIT 5;
```

What runs in your project: one service, the database, with
its persistent volume. Nothing else runs unless you add it.

Restoring an add-on backup: download a dump from the bucket
and run `pg_restore` into the target database. The add-on's
logs list every archive it uploads.

## Honest scope

- Single node. No replication, high availability, or failover.
- The optional backup add-on produces scheduled `pg_dump`
  archives, **not** point-in-time recovery: a restore lands
  at the moment of the dump, not at an arbitrary moment
  between dumps.
- TLS uses a self-signed certificate, the same trade Railway's
  own SSL Postgres image makes. It encrypts traffic; it does
  not prove the server's identity to a verifying client.
- No major-version auto upgrade. Moving to a future major
  version is a dump and restore; the optional backup add-on
  makes that a routine operation rather than an emergency.
- Patch releases (19.1 and later) arrive when the version pins
  in the Dockerfile are bumped, not silently. Watch the repo.

## Verification

Base change, 2026-11-27: the image base moved back to the
official `postgres:19.0` image plus pgvector 0.8.7 from PGDG
(Ahmed's call: he prefers the official base image), and the
template now deploys the prebuilt image
`ghcr.io/adeelahmedkhan/postgres-19-pgvector:19.0`, built by
GitHub Actions from this repo's Dockerfile. This new base was
live-verified the same day: a fresh deploy of the prebuilt
image on Railway confirmed PostgreSQL 19.0, pgvector 0.8.7,
a TLS 1.3 session over `sslmode=require`, a nearest-neighbour
query returning the correct ordering, and an identical
re-probe after a service restart. The test project was
deleted afterwards.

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
