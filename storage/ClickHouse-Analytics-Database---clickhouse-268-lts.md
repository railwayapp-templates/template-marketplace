# Deploy ClickHouse Analytics Database on Railway

Real-time analytics database with HTTPS, TLS native port and backups.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/clickhouse-268-lts)

## About

ClickHouse is an open-source column-oriented database for real-time analytics: it scans billions of rows per second and compresses data heavily. This community template runs ClickHouse Analytics Database with a password-protected HTTPS endpoint, the native protocol over TLS through a TCP proxy, bounded system logs, and daily backups to a Railway Bucket with ClickHouse's own `BACKUP` command.

A single ClickHouse server is simple to start but needs care in production: the default user has no password, system log tables grow until the disk is full, caches assume a large machine, the native protocol is unencrypted, and backups need a place to go. This template replaces the default user with a generated admin login, puts TTLs on every system log table, sizes the caches from the service's memory limit, enables the native protocol on port 9440 with a self-signed certificate for outside clients, logs to Railway's log viewer, and runs a nightly `BACKUP ... TO S3` into a Bucket with retention and a tested restore path.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse Backup | [baranberkay96/clickhouse-railway](https://github.com/baranberkay96/clickhouse-railway) (branch: main) (root: /services/backup) | Worker |
| ClickHouse | [baranberkay96/clickhouse-railway](https://github.com/baranberkay96/clickhouse-railway) (branch: main) (root: /services/clickhouse) | TCP service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `RESTORE_RUN` | ClickHouse Backup | latest | Restore only (start command /usr/local/bin/clickhouse-backup restore): run folder, or latest. |
| `BACKUP_PREFIX` | ClickHouse Backup | clickhouse | Folder in the bucket; each run writes {prefix}/{UTC timestamp}/. |
| `CLICKHOUSE_DB` | ClickHouse Backup | - | Default database for restores. |
| `RESTORE_TARGET` | ClickHouse Backup | - | Restore only: NEW database name. Empty = {database}_restored; existing databases are never touched. |
| `BACKUP_KEEP_MIN` | ClickHouse Backup | 3 | Always keep at least this many complete runs, whatever their age. |
| `CLICKHOUSE_HOST` | ClickHouse Backup | - | ClickHouse private hostname. |
| `CLICKHOUSE_PORT` | ClickHouse Backup | - | ClickHouse HTTP port. |
| `CLICKHOUSE_USER` | ClickHouse Backup | (secret) | Account that runs BACKUP/RESTORE (kept in sync by reference). |
| `BACKUP_MAX_HOURS` | ClickHouse Backup | 12 | Give up waiting for one BACKUP or RESTORE after this many hours. |
| `BACKUP_S3_BUCKET` | ClickHouse Backup | - | Railway Bucket that stores the backups. |
| `BACKUP_S3_REGION` | ClickHouse Backup | - | Bucket region. |
| `RESTORE_DATABASE` | ClickHouse Backup | - | Restore only: database to restore. Empty = CLICKHOUSE_DB. |
| `BACKUP_S3_ENDPOINT` | ClickHouse Backup | - | Bucket S3 endpoint (ClickHouse writes to it path-style). |
| `BACKUP_WAIT_SECONDS` | ClickHouse Backup | 600 | How long a run waits for ClickHouse before failing. |
| `CLICKHOUSE_PASSWORD` | ClickHouse Backup | (secret) | Password of that account. |
| `BACKUP_RETENTION_DAYS` | ClickHouse Backup | 14 | Delete complete runs older than this many days. |
| `BACKUP_S3_ACCESS_KEY_ID` | ClickHouse Backup | - | Bucket access key (sent to ClickHouse in the BACKUP statement; ClickHouse masks it in its logs). |
| `BACKUP_S3_FORCE_PATH_STYLE` | ClickHouse Backup | false | rclone only (listing and retention). Keep false for Railway Buckets. |
| `BACKUP_S3_SECRET_ACCESS_KEY` | ClickHouse Backup | (secret) | Bucket secret key. |
| `PORT` | ClickHouse | 8123 | ClickHouse HTTP port: public HTTPS domain, healthcheck (/ping), /play SQL console and /dashboard. |
| `CLICKHOUSE_DB` | ClickHouse | railway | Database created on the first boot. |
| `CLICKHOUSE_URL` | ClickHouse | - | HTTP interface over the private network (clickhouse-js, clickhouse-connect, JDBC via http). |
| `CLICKHOUSE_HOST` | ClickHouse | - | Private hostname for other services. |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | Admin user created at boot (replaces ClickHouse's passwordless 'default' user). |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Password of CLICKHOUSE_USER, generated at deploy. Re-applied at every boot. Under 12 characters locks the login (see the deploy log). |
| `CLICKHOUSE_LOG_LEVEL` | ClickHouse | information | Server log level in the Railway log: error, warning, information, debug or trace. |
| `CLICKHOUSE_NATIVE_URL` | ClickHouse | - | Native protocol over the private network (clickhouse-go, clickhouse-client --host). |
| `CLICKHOUSE_PUBLIC_URL` | ClickHouse | - | HTTPS interface from outside Railway (port 443). |
| `CLICKHOUSE_EXTRA_CONFIG_XML` | ClickHouse | - | Optional extra server settings: a complete ClickHouse XML config document (clickhouse root element) written to config.d at boot. |
| `CLICKHOUSE_PUBLIC_NATIVE_URL` | ClickHouse | - | Native protocol with TLS through the TCP proxy (self-signed certificate; egress is billed). |
| `CLICKHOUSE_LOG_RETENTION_DAYS` | ClickHouse | 7 | Days the system log tables (query_log, part_log, metric_log, trace_log, ...) keep rows. |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | ClickHouse | 1 | 1 = CLICKHOUSE_USER may create users, roles and quotas with SQL (CREATE USER ...). |

## Configuration

- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 9440
- **Volume:** `/var/lib/clickhouse`

**Category:** Storage · **Tags:** clickhouse, olap, analytics, columnar, database · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/clickhouse-268-lts)
