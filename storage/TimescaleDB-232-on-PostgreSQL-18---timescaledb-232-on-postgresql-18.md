# Deploy TimescaleDB 2.32 on PostgreSQL 18 on Railway

Time-series Postgres with TimescaleDB, PgBouncer and daily backups.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/timescaledb-232-on-postgresql-18)

## About

TimescaleDB turns PostgreSQL into a time-series database: hypertables partition data by time automatically, native compression shrinks old data, and continuous aggregates keep rollups fresh. This community template runs TimescaleDB 2.32 on PostgreSQL 18 with PgBouncer pooling, TLS for outside connections and daily backups to a Railway Bucket.

A production TimescaleDB needs memory settings that match the machine, enough background workers for compression, retention and continuous-aggregate jobs, a connection pooler for many writers, and backups that can actually be restored. This template uses Timescale's official image (which also ships pgvector), writes its tuning file from the service's memory and CPU limits at every boot, enables `pg_stat_statements`, generates a TLS certificate for the TCP proxy, and adds PgBouncer plus a cron job that dumps every database to a Bucket with retention. Restores use Timescale's documented `timescaledb_pre_restore()` / `timescaledb_post_restore()` steps and were tested on Railway.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| TimescaleDB | [baranberkay96/timescaledb-railway](https://github.com/baranberkay96/timescaledb-railway) (branch: main) (root: /services/timescaledb) | Database |
| TimescaleDB Backup | [baranberkay96/timescaledb-railway](https://github.com/baranberkay96/timescaledb-railway) (branch: main) (root: /services/backup) | Worker |
| PgBouncer | `edoburu/pgbouncer:v1.26.1-p0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | TimescaleDB | 8080 | Port of the healthcheck helper (private only; PostgreSQL listens on 5432). |
| `TS_TUNING` | TimescaleDB | auto | auto = size memory, WAL and parallel workers from the service limits at every boot; off = PostgreSQL defaults. |
| `POSTGRES_DB` | TimescaleDB | railway | Database created on first boot, with the timescaledb and pg_stat_statements extensions. |
| `DATABASE_URL` | TimescaleDB | - | Direct connection over the private network: migrations, bulk ingest (COPY, timescaledb-parallel-copy), LISTEN/NOTIFY. |
| `TS_CPU_LIMIT` | TimescaleDB | auto | CPUs the tuning plans for. auto = the service CPU quota capped at 8. |
| `POSTGRES_USER` | TimescaleDB | (secret) | Superuser created on first boot. |
| `DATABASE_POOL_URL` | TimescaleDB | - | Pooled connection through PgBouncer (transaction mode, private network). Use it for application queries. |
| `POSTGRES_PASSWORD` | TimescaleDB | (secret) | Superuser password, generated at deploy (32 letters, URL-safe). Changing it later needs ALTER USER as well. |
| `TS_MAX_CONNECTIONS` | TimescaleDB | 100 | max_connections. Apps should connect through PgBouncer (DATABASE_POOL_URL). |
| `TS_MEMORY_LIMIT_MB` | TimescaleDB | auto | RAM the tuning plans for. auto = the service limit capped at 8192 MB; set a number after raising memory. |
| `DATABASE_PUBLIC_URL` | TimescaleDB | - | Connection from outside Railway through the TCP proxy, TLS required (self-signed certificate; egress is billed). |
| `TIMESCALEDB_LICENSE` | TimescaleDB | timescale | timescale = all community features (compression, continuous aggregates, retention jobs) under the Timescale License; apache = Apache-2.0 features only. |
| `TIMESCALEDB_TELEMETRY` | TimescaleDB | off | off or basic: TimescaleDB's anonymous usage telemetry. |
| `TS_MAX_BACKGROUND_WORKERS` | TimescaleDB | 16 | timescaledb.max_background_workers: compression, retention and continuous-aggregate jobs running at once. |
| `PGAPPNAME` | TimescaleDB Backup | timescaledb-backup | application_name shown in pg_stat_activity while a backup runs. |
| `RESTORE_RUN` | TimescaleDB Backup | latest | Restore only (start command /usr/local/bin/timescaledb-backup restore): run folder to restore, or latest. |
| `BACKUP_PREFIX` | TimescaleDB Backup | timescaledb | Folder in the bucket; each run writes {prefix}/{UTC timestamp}/. |
| `RESTORE_TARGET` | TimescaleDB Backup | - | Restore only: NEW database to restore into. Empty = {database}_restored; an existing database is never overwritten. |
| `BACKUP_KEEP_MIN` | TimescaleDB Backup | 3 | Always keep at least this many complete runs, whatever their age. |
| `BACKUP_DATABASES` | TimescaleDB Backup | - | Databases to dump, comma-separated. Empty = every database that accepts connections. |
| `BACKUP_S3_BUCKET` | TimescaleDB Backup | - | Railway Bucket that stores the backups. |
| `BACKUP_S3_REGION` | TimescaleDB Backup | - | Bucket region. |
| `RESTORE_DATABASE` | TimescaleDB Backup | - | Restore only: database to restore from that run. Empty = PGDATABASE. |
| `PGCONNECT_TIMEOUT` | TimescaleDB Backup | 10 | Seconds before a connection attempt gives up (the job retries while TimescaleDB starts). |
| `BACKUP_COMPRESSION` | TimescaleDB Backup | zstd:3 | pg_dump --compress value for the custom-format dumps (zstd:3, gzip:6, lz4, none). |
| `BACKUP_S3_ENDPOINT` | TimescaleDB Backup | - | Bucket S3 endpoint. |
| `BACKUP_WAIT_SECONDS` | TimescaleDB Backup | 300 | How long a run waits for TimescaleDB to accept connections before failing. |
| `BACKUP_RETENTION_DAYS` | TimescaleDB Backup | 14 | Delete complete runs older than this many days. |
| `BACKUP_S3_ACCESS_KEY_ID` | TimescaleDB Backup | - | Bucket access key. |
| `BACKUP_S3_FORCE_PATH_STYLE` | TimescaleDB Backup | false | Keep false: Railway Buckets use virtual-hosted-style URLs. true only for buckets whose Credentials tab says path-style. |
| `BACKUP_S3_SECRET_ACCESS_KEY` | TimescaleDB Backup | (secret) | Bucket secret key. |
| `DB_HOST` | PgBouncer | - | TimescaleDB private hostname that PgBouncer forwards to. |
| `DB_PORT` | PgBouncer | - | TimescaleDB port. |
| `DB_USER` | PgBouncer | (secret) | TimescaleDB superuser; written to PgBouncer's userlist and used as auth_user, so other roles can log in through the pool too. |
| `AUTH_TYPE` | PgBouncer | scram-sha-256 | Client authentication; matches PostgreSQL's SCRAM password encryption. |
| `POOL_MODE` | PgBouncer | transaction | transaction = a server connection per transaction (best multiplexing). Use session for apps that need session state. |
| `ADMIN_USERS` | PgBouncer | - | Users allowed to run SHOW POOLS / SHOW STATS on the pgbouncer admin database. |
| `DB_PASSWORD` | PgBouncer | (secret) | Password of that user (kept in sync by reference). |
| `LISTEN_ADDR` | PgBouncer | 0.0.0.0,:: | Listen on IPv4 and IPv6 (Railway's private DNS returns both; some clients try IPv6 first). |
| `LISTEN_PORT` | PgBouncer | 6432 | PgBouncer port on the private network. |
| `MAX_CLIENT_CONN` | PgBouncer | 1000 | Maximum client connections to PgBouncer. |
| `DATABASE_POOL_URL` | PgBouncer | - | Pooled connection string for your apps (also exposed on the TimescaleDB service). No TLS: it stays on the private network. |
| `DEFAULT_POOL_SIZE` | PgBouncer | 20 | Server connections per database/user pair; keep the total under TimescaleDB max_connections (TS_MAX_CONNECTIONS, 100 by default). |
| `MAX_PREPARED_STATEMENTS` | PgBouncer | 200 | Protocol-level prepared statements tracked per connection, so drivers that prepare statements work in transaction mode. 0 disables. |

## Configuration

- **Healthcheck:** `/healthz`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage · **Tags:** timescaledb, postgres, postgresql, time-series, iot · **Languages:** Shell, Dockerfile, Python

[View on Railway →](https://railway.com/deploy/timescaledb-232-on-postgresql-18)
