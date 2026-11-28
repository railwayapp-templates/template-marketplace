# Deploy YugabyteDB on Railway

PostgreSQL-compatible distributed SQL, secure from boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/yugabytedb)

## About

YugabyteDB is an open-source, PostgreSQL-compatible **distributed SQL database**: it speaks the PostgreSQL wire protocol, so your existing Postgres drivers and SQL keep working, while adding horizontal scale, Raft-based replication, and a Cassandra-compatible API (YCQL). This template deploys a **single-node universe, secure from first boot**: TLS certificates are generated automatically, authentication is enforced, the default credentials are rotated to a generated password, and everything lives on a persistent volume so redeploys never lose data.

Hosting YugabyteDB on Railway runs the official `yugabytedb/yugabyte:2026.1.2.0-b137` image (plus a thin boot wrapper) as a private-network service with a persistent volume at `/home/yugabyte/yb_data`. That directory holds the database, the auto-generated TLS certificates, and the yugabyted state — so the universe survives redeploys and restarts with the same identity and encryption keys.

`yugabyted start --secure` gives you:

- **YSQL** — the PostgreSQL-compatible API on port **5433** (inside the private network).
- **YCQL** — the Cassandra-compatible API on port **9042**.
- **yugabyted web UI** on port **15433** (private by default).
- **TLS everywhere** and **password authentication** — no insecure mode, ever.

On first boot, upstream writes random passwords for the default users (`yugabyte` for YSQL, `cassandra` for YCQL) to a file inside the data directory. The wrapper immediately rotates both to the generated `YSQL_PASSWORD` and deletes that file — your credentials exist only in the database and your service variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| yugabytedb | `wotonews/yugabytedb:v2026.1.2.0-1` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `YSQL_URL` | - | Composed PostgreSQL-wire connection string over the private network — do not edit. |
| `YSQL_PASSWORD` | (secret) | Password for the default YSQL (yugabyte) and YCQL (cassandra) users. Auto-generated; rotate later with ALTER ROLE. |

## Configuration

- **Volume:** `/home/yugabyte/yb_data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/yugabytedb)
