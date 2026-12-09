# Deploy Postgres + Flanger on Railway

Postgres 18 that lowers high memory usage by dropping unused page cache

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postgres-flanger)

## About

Is your Railway database's memory usage high even when it's idle, especially after a backup or dump? Railway bills the page cache as memory. Flanger drops the cache your database isn't using.

Postgres 18 that bills less memory. This is Railway's own Postgres image (`postgres-ssl:18`, same `wrapper.sh`, SSL, volume layout and variables as the stock Postgres template) with **Flanger** as the entrypoint. Flanger watches which cached file data Postgres re-reads and drops the rest.

Railway bills a service's memory as the kernel counts it, and that count includes the **page cache**: table and index files Postgres has read stay cached and billed after the workload stops touching them. After a backup, a bulk load or a one-off report, a database can sit at several times the memory it needs.

Flanger drops that cache at a pace bounded by the disk's measured IO headroom, and backs off when what it dropped comes back. Postgres starts first and keeps running whatever Flanger does. Signals are passed through, so a redeploy is a clean `database system is shut down`, not crash recovery. Only file cache is touched, never Postgres memory: dropped cache is re-read from the volume if needed, and dirty pages are never dropped.

Measured on Railway on 2026 Oct 26 with `pgbench -i -s 10` (a 157 MB database), 10 minutes after the load:

| | value |
|---|---|
| memory billed at peak, during the load | 574 MB |
| memory billed 10 minutes later | 180 MB |
| page cache still held | 13 MB |
| evicted | 174.5 MB |
| re-read from disk afterwards | 0.23 MB (0.13 %) |

What remains is mostly Postgres's own `shared_buffers`, which Flanger never touches. Your saving depends on your workload: data that is re-read all the time stays cached.

**Measured cost:** on write-heavy pgbench TPC-B, 10 strictly interleaved runs each (test container, not Railway) showed no measurable difference: mean 2,692 tps without Flanger and 2,687 with, and median p99 9.8 ms against 7.3 ms. Read-only pgbench showed no difference either. An earlier 5-run comparison had suggested up to 5% lower throughput; the larger sample did not bear it out. If throughput matters more to you than memory, test it on your workload; `FLANGER_OFF=1` turns it off.

Over 24 hours on a mostly idle Railway deployment (2026 Nov 01–02, Flanger 0.20.0), memory held at 160 MB with about 1 MB of page cache. Flanger evicted 9 MB in that time, mostly at startup, against 615 MB in 19 hours on the first release, which kept re-reading small catalog files it had just dropped. It used about 0.1% of a CPU core.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `ghcr.io/housek/flanger-postgres:stable-18` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `POSTGRES_DB` | railway |
| `POSTGRES_USER` | (secret) |
| `POSTGRES_PASSWORD` | (secret) |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/postgres-flanger)
