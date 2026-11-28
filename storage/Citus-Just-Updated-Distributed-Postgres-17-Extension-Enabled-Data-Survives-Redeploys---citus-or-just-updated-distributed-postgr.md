# Deploy Citus | (Just Updated) Distributed Postgres 17, Extension Enabled, Data Survives Redeploys on Railway

Citus distributed PostgreSQL 17, extension on, generated password

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/citus-or-just-updated-distributed-postgr)

## About

**Built for an LLM agent to deploy and use.** There is no setup step and nothing to fill in: a 32-character password is generated at deploy time, a database named `railway` is created, and the `citus` extension is already enabled in it. The contract below lists every URL, variable name and the one script that proves it works.

Citus turns PostgreSQL into a distributed database: tables are split into shards by a distribution column, and queries, inserts and joins run in parallel across them. It is used for multi-tenant SaaS back ends, real-time analytics and any workload that outgrows one Postgres table. This template runs a single-node Citus, so it is a plain PostgreSQL 17 you can already call `create_distributed_table` on, and the same schema can later move to a multi-node cluster.

This template runs one service, `citus`, built from the official **Citus 14.2.0 on PostgreSQL 17** image (`citusdata/citus`, pinned by digest). The image preloads the `citus` library and creates the extension in the `railway` database on first boot. In single-node mode Citus keeps all 32 shards on this node, so `create_distributed_table` works with no worker nodes. The data volume is mounted at `/var/lib/postgresql` and PGDATA stays at its default subdirectory, so the `lost+found` folder Railway puts at the volume root never lands inside the data directory. The start command runs as root so the root-owned volume is writable and prints the user id and mount owner in the deploy log. `shared_buffers`, `effective_cache_size`, `work_mem` and the worker counts are computed from the container limits, not from the host's RAM. The database port is exposed on a Railway TCP proxy; services in the same project use the private address.

### Agent contract

- Public URL: none over HTTP. The database is reached on the TCP proxy as `DATABASE_URL` (host `RAILWAY_TCP_PROXY_DOMAIN`, port `RAILWAY_TCP_PROXY_PORT`).
- Private URL: `postgresql://postgres:@citus.railway.internal:5432/railway`, exposed as `DATABASE_PRIVATE_URL`.
- Credentials: user `postgres`, password in `POSTGRES_PASSWORD`, database `railway`.
- Auth: PostgreSQL password authentication (SCRAM-SHA-256) in the connection string. A wrong password is refused. The server does not offer TLS, so use the private URL for anything sensitive.
- Health: no HTTP health path (a TCP proxy and an HTTP healthcheck cannot share a service). Readiness is `pg_isready -d "$DATABASE_URL"` returning `accepting connections`, or a successful `psql "$DATABASE_URL" -c 'select 1'`.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| citus | `citusdata/citus:14.2.0-pg17@sha256:a8e720198e83d9f8bd3884a0aeb32aa1e2b426393fba96882587c9fe607d1417` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `POSTGRES_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'eval "$(echo IyBDaXR1cyBib290OiBzaXplIFBvc3RncmVzIGZyb20gdGhlIGNvbnRhaW5lciBsaW1pdHMsIHRoZW4gaGFuZCBvdmVyIHRvIHRoZSBzdG9jayBlbnRyeXBvaW50Lgp1bnNldCBQR0hPU1QgUEdQT1JUIFBHVVNFUiBQR1BBU1NXT1JEIFBHREFUQUJBU0UKTT0kKGNhdCAvc3lzL2ZzL2Nncm91cC9tZW1vcnkubWF4IDI+L2Rldi9udWxsKTsgTT0ke006LW1heH0KWyAiJE0iID0gbWF4IF0gJiYgTT0yMTQ3NDgzNjQ4Ck1CPSQoKE0vMTA0ODU3NikpClNCPSQoKE1CLzQpKTsgWyAiJFNCIiAtbHQgMTI4IF0gJiYgU0I9MTI4CkVDPSQoKE1CKjMvNSkpOyBbICIkRUMiIC1sdCAyNTYgXSAmJiBFQz0yNTYKTVc9JCgoTUIvNSkpOyBbICIkTVciIC1sdCA2NCBdICYmIE1XPTY0OyBbICIkTVciIC1ndCAyMDQ4IF0gJiYgTVc9MjA0OApXTT0kKChNQi82NCkpOyBbICIkV00iIC1sdCA0IF0gJiYgV009NDsgWyAiJFdNIiAtZ3QgNjQgXSAmJiBXTT02NApzZXQgLS0gJChjYXQgL3N5cy9mcy9jZ3JvdXAvY3B1Lm1heCAyPi9kZXYvbnVsbCk7IFE9JHsxOi1tYXh9OyBQPSR7MjotMTAwMDAwfQppZiBbICIkUSIgPSBtYXggXTsgdGhlbiBDPTI7IGVsc2UgQz0kKChRL1ApKTsgZmkKWyAiJEMiIC1sdCAxIF0gJiYgQz0xClBNPSQoKEMvMikpOyBbICIkUE0iIC1sdCAxIF0gJiYgUE09MTsgWyAiJFBNIiAtZ3QgNCBdICYmIFBNPTQKZXhwb3J0IFBPU1RHUkVTX1VTRVI9cG9zdGdyZXMgUE9TVEdSRVNfREI9cmFpbHdheQplY2hvICJbcmFpbHdheV0gdWlkPSQoaWQgLXUpIG93bmVyPSQoc3RhdCAtYyAldTolZyAvdmFyL2xpYi9wb3N0Z3Jlc3FsKSBtZW09JHtNQn1NQiBjcHU9JEMgc2hhcmVkX2J1ZmZlcnM9JHtTQn1NQiBlZmZlY3RpdmVfY2FjaGVfc2l6ZT0ke0VDfU1CIG1haW50ZW5hbmNlX3dvcmtfbWVtPSR7TVd9TUIgd29ya19tZW09JHtXTX1NQiBkc209bW1hcCIKZXhlYyBkb2NrZXItZW50cnlwb2ludC5zaCBwb3N0Z3JlcyBcCiAgLWMgZHluYW1pY19zaGFyZWRfbWVtb3J5X3R5cGU9bW1hcCBcCiAgLWMgc2hhcmVkX2J1ZmZlcnM9JHtTQn1NQiAtYyBlZmZlY3RpdmVfY2FjaGVfc2l6ZT0ke0VDfU1CIFwKICAtYyBtYWludGVuYW5jZV93b3JrX21lbT0ke01XfU1CIC1jIHdvcmtfbWVtPSR7V019TUIgXAogIC1jIG1heF93b3JrZXJfcHJvY2Vzc2VzPSQoKEMrOCkpIC1jIG1heF9wYXJhbGxlbF93b3JrZXJzPSRDIFwKICAtYyBtYXhfcGFyYWxsZWxfd29ya2Vyc19wZXJfZ2F0aGVyPSRQTSAtYyBtYXhfcGFyYWxsZWxfbWFpbnRlbmFuY2Vfd29ya2Vycz0kUE0K | base64 -d)"'`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/citus-or-just-updated-distributed-postgr)
