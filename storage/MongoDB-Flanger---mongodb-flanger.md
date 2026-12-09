# Deploy MongoDB + Flanger on Railway

MongoDB 7.0 that lowers high memory usage by dropping unused page cache

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mongodb-flanger)

## About

Is your Railway database's memory usage high even when it's idle, especially after a backup or dump? Railway bills the page cache as memory. Flanger drops the cache your database isn't using.

MongoDB that bills less memory. This is the official `mongo:7.0` image with **Flanger** wrapping the server. Flanger watches which cached file data the database re-reads and drops the rest.

Railway bills a service's memory as the kernel counts it, and that count includes the **page cache**. For MongoDB, WiredTiger keeps its own cache and also reads through the kernel's page cache, so the same data is held twice, and a `mongodump` pulls whole collections into the cache. That cache stays billed after the workload stops touching it.

Flanger drops it at a pace bounded by the disk's measured IO headroom, and backs off when what it dropped comes back. The database starts first and keeps running whatever Flanger does, and signals are passed through, so a redeploy is a clean shutdown. Only file cache is touched, never the database's own memory: dropped cache is re-read from the volume if needed, and dirty pages are never dropped.

In a 5-minute run with a `mongodump` and point reads, memory ended at 1.65 GB instead of 2.7 GB, with 1.0 GB evicted and nothing re-read. That was measured in a test container, not on Railway. Your saving depends on your workload: data that is re-read all the time stays cached.

**Measured cost:** on scan-heavy YCSB E, 10 strictly interleaved runs each (test container, not Railway) showed no measurable difference: median 12.5k ops/s without Flanger and 12.4k with, p99 1.79 ms in both. Read-only YCSB C swung too widely between runs to measure a cost. If throughput matters more to you than memory, test it on your workload; `FLANGER_OFF=1` turns it off.

An earlier release kept evicting and re-reading small files on idle databases. That is fixed: over 24 hours on an idle Railway Postgres deployment, Flanger evicted 9 MB, against 615 MB in 19 hours before the fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MongoDB | `ghcr.io/housek/flanger-mongo:stable-7.0` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MONGOPORT` | 27017 |
| `MONGOPASSWORD` | (secret) |
| `MONGO_INITDB_ROOT_PASSWORD` | (secret) |
| `MONGO_INITDB_ROOT_USERNAME` | (secret) |

## Configuration

- **Start command:** `/usr/local/bin/flanger -- docker-entrypoint.sh mongod --ipv6 --bind_ip ::,0.0.0.0 --setParameter diagnosticDataCollectionEnabled=false`
- **TCP Proxies:** 27017
- **Volume:** `/data/db`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/mongodb-flanger)
