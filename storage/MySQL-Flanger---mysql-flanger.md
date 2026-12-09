# Deploy MySQL + Flanger on Railway

MySQL 8.4 that lowers high memory usage by dropping unused page cache

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mysql-flanger)

## About

Is your Railway database's memory usage high even when it's idle, especially after a backup or dump? Railway bills the page cache as memory. Flanger drops the cache your database isn't using.

MySQL that bills less memory. This is the official `mysql:8.4` image with **Flanger** wrapping the server. Flanger watches which cached file data the database re-reads and drops the rest.

Railway bills a service's memory as the kernel counts it, and that count includes the **page cache**. For MySQL, dumps and other large reads can leave file data in that cache, and it stays billed after the workload stops touching it.

Flanger drops it at a pace bounded by the disk's measured IO headroom, and backs off when what it dropped comes back. The database starts first and keeps running whatever Flanger does, and signals are passed through, so a redeploy is a clean shutdown. Only file cache is touched, never the database's own memory: dropped cache is re-read from the volume if needed, and dirty pages are never dropped.

In a 5-minute run with a `mysqldump` and point queries, memory ended at 547 MB instead of 1,240 MB, with 556 MB evicted and nothing re-read. That was measured in a test container, not on Railway. Your saving depends on your workload: data that is re-read all the time stays cached.

An earlier release kept evicting and re-reading small files on idle databases. That is fixed: over 24 hours on an idle Railway Postgres deployment, Flanger evicted 9 MB, against 615 MB in 19 hours before the fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `ghcr.io/housek/flanger-mysql:stable-8.4` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MYSQLPORT` | 3306 |
| `MYSQLUSER` | root |
| `MYSQLPASSWORD` | (secret) |
| `MYSQL_DATABASE` | railway |
| `MYSQL_ROOT_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/usr/local/bin/flanger -- docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **TCP Proxies:** 3306
- **Volume:** `/var/lib/mysql`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/mysql-flanger)
