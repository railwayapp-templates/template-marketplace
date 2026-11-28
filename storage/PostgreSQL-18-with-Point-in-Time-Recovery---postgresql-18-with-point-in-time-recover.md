# Deploy PostgreSQL 18 with Point-in-Time Recovery on Railway

Postgres 18 with continuous WAL backups to a bucket, PgBouncer and restore.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postgresql-18-with-point-in-time-recover)

## About

PostgreSQL 18 with point-in-time recovery (PITR) from the first boot: every WAL segment goes to a Railway Bucket, base backups run on a schedule with retention, a cron job checks that backups really work, and a restore slot rebuilds the database as of any moment in the window. Community template, with PgBouncer.

Daily dumps can lose a day of data, and they cannot bring back the state just before a bad migration or an accidental `DELETE`. PITR keeps base backups plus the continuous write-ahead log, so the database can be replayed to a chosen second. Railway's own Postgres image (`postgres-ssl:18`) already contains pgBackRest and the archiving, backup and restore logic behind Railway's managed PITR. This template switches it on at deploy, with the archive in a Bucket inside your project, and adds the operating pieces: an independent health check, a one-variable restore that never touches the live database, memory-based tuning, `pg_stat_statements` and connection pooling.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Postgres Restore | [baranberkay96/postgres-pitr-railway](https://github.com/baranberkay96/postgres-pitr-railway) (branch: main) (root: /services/pitr) | Database |
| PITR Monitor | [baranberkay96/postgres-pitr-railway](https://github.com/baranberkay96/postgres-pitr-railway) (branch: main) (root: /services/pitr) | Worker |
| PgBouncer | `edoburu/pgbouncer:v1.26.1-p0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PG_TUNING` | Postgres | auto | auto = size memory, parallelism and WAL settings from the container limits at every boot (pitr-tuning.conf); off = Postgres defaults. |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot; pg_stat_statements is created in it. |
| `DATABASE_URL` | Postgres | - | Direct connection over the private network. Use it for migrations and session features (LISTEN/NOTIFY, advisory locks, SET). |
| `PG_CPU_LIMIT` | Postgres | auto | CPUs the tuning plans for (parallel workers). auto = the container CPU quota capped at 8. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot. |
| `WAL_ARCHIVE_KEY` | Postgres | - | Access key of the bucket. |
| `WAL_ARCHIVE_PATH` | Postgres | /pgbackrest | Folder in the bucket; each cluster archives to {path}/cluster-{system id}. |
| `DATABASE_POOL_URL` | Postgres | - | Pooled connection through PgBouncer (transaction mode, private network only). Use it for application queries. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated at deploy (letters only, so it is URL-safe). Changing it later needs ALTER USER as well. |
| `PG_MEMORY_LIMIT_MB` | Postgres | auto | RAM the tuning plans for. auto = the container limit capped at 8192 MB; set a number after raising the service's memory. |
| `WAL_ARCHIVE_BUCKET` | Postgres | - | Bucket for WAL and base backups. Setting it turns on archiving in Railway's image (pgBackRest); removing it turns archiving off. |
| `WAL_ARCHIVE_REGION` | Postgres | - | Region of the bucket (used to sign S3 requests). |
| `WAL_ARCHIVE_SECRET` | Postgres | (secret) | Secret key of the bucket. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Connection from outside Railway through the TCP proxy (egress is billed). Add sslmode=require; the certificate is self-signed. |
| `WAL_ARCHIVE_ENDPOINT` | Postgres | - | S3 endpoint of the bucket. |
| `POSTGRES_ARCHIVE_TIMEOUT` | Postgres | 60 | Seconds before Postgres closes a WAL segment that has changes, so idle periods still reach the bucket (recovery point objective). Higher = fewer files. |
| `WAL_ARCHIVE_S3_URI_STYLE` | Postgres | host | host = virtual-hosted URLs (Railway Buckets' default). Use path only if the bucket's Credentials tab asks for path-style. |
| `WAL_BACKUP_RETENTION_DIFF` | Postgres | 14 | Differential backups kept. |
| `WAL_BACKUP_RETENTION_FULL` | Postgres | 4 | Full backups kept, with the WAL they need; 4 weekly fulls = about 3 to 4 weeks of point-in-time recovery. |
| `WAL_BACKUP_DIFF_INTERVAL_HOURS` | Postgres | 24 | Differential backup every N hours (daily); shortens WAL replay on restore. 0 disables. |
| `WAL_BACKUP_FULL_INTERVAL_HOURS` | Postgres | 168 | Full base backup every N hours (weekly). 0 disables the schedule; the first full always runs. |
| `PITR_ROLE` | Postgres Restore | restore | Role of the PITR tools image in this service. |
| `POSTGRES_DB` | Postgres Restore | - | Same default database as Postgres. |
| `DATABASE_URL` | Postgres Restore | - | Connection to the restored copy over the private network (works once a restore has finished). |
| `POSTGRES_USER` | Postgres Restore | (secret) | Same superuser as Postgres (the restored copy keeps the source's roles and passwords). |
| `POSTGRES_PASSWORD` | Postgres Restore | (secret) | Same password as Postgres. |
| `PITR_RESTORE_FENCE` | Postgres Restore | true | true = write that marker commit when Postgres is reachable, so the target time is always reachable on idle databases. |
| `WAL_RECOVER_FROM_KEY` | Postgres Restore | - | Bucket access key, same as Postgres. |
| `WAL_RECOVER_FROM_PATH` | Postgres Restore | - | Archive folder. The restore picks the cluster-* history that covers the target; set a full .../cluster-{id} path to force one. |
| `PITR_FENCE_WAIT_SECONDS` | Postgres Restore | 300 | How long to wait for the marker's WAL to reach the bucket. |
| `WAL_RECOVER_FROM_BUCKET` | Postgres Restore | - | Bucket to restore from (read only; this service never archives). |
| `WAL_RECOVER_FROM_REGION` | Postgres Restore | - | Bucket region, same as Postgres. |
| `WAL_RECOVER_FROM_SECRET` | Postgres Restore | (secret) | Bucket secret key, same as Postgres. |
| `PITR_RESTORE_TARGET_TIME` | Postgres Restore | - | Empty = idle. Set a UTC time (e.g. 2026-10-31T09:15:00Z) or latest and deploy: the empty volume is filled with Postgres' data as of that moment. Ignored once the volume holds a copy (wipe it to restore again). |
| `PITR_SOURCE_DATABASE_URL` | Postgres Restore | - | Live Postgres, used to mark the newest point (one empty commit and a WAL switch) before restoring. Optional; restores from the bucket alone if unreachable. |
| `WAL_RECOVER_FROM_ENDPOINT` | Postgres Restore | - | S3 endpoint, same as Postgres. |
| `WAL_RECOVER_FROM_S3_URI_STYLE` | Postgres Restore | - | S3 URL style, same as Postgres. |
| `PGAPPNAME` | PITR Monitor | pitr-monitor | application_name shown in pg_stat_activity during a check. |
| `PITR_ROLE` | PITR Monitor | monitor | Role of the PITR tools image in this service. |
| `PITR_HEARTBEAT` | PITR Monitor | true | true = commit one empty logical message per run and wait until it is archived (end-to-end check; keeps idle databases restorable up to the last run). No table is written. |
| `WAL_ARCHIVE_KEY` | PITR Monitor | - | Bucket access key, same as Postgres. |
| `WAL_ARCHIVE_PATH` | PITR Monitor | - | Archive folder, same as Postgres. |
| `PGCONNECT_TIMEOUT` | PITR Monitor | 10 | Seconds before a connection attempt gives up. |
| `PITR_WAIT_SECONDS` | PITR Monitor | 300 | How long a run waits for Postgres to accept connections. |
| `WAL_ARCHIVE_BUCKET` | PITR Monitor | - | Bucket the Postgres service archives to (read only here). |
| `WAL_ARCHIVE_REGION` | PITR Monitor | - | Bucket region, same as Postgres. |
| `WAL_ARCHIVE_SECRET` | PITR Monitor | (secret) | Bucket secret key, same as Postgres. |
| `WAL_ARCHIVE_ENDPOINT` | PITR Monitor | - | S3 endpoint, same as Postgres. |
| `PITR_BACKUP_GRACE_HOURS` | PITR Monitor | 12 | Extra hours a scheduled backup may take before the run fails. |
| `WAL_ARCHIVE_S3_URI_STYLE` | PITR Monitor | - | S3 URL style, same as Postgres. |
| `PITR_ARCHIVE_WAIT_SECONDS` | PITR Monitor | 180 | How long a run waits for the heartbeat to reach the bucket (keep above POSTGRES_ARCHIVE_TIMEOUT). |
| `WAL_BACKUP_DIFF_INTERVAL_HOURS` | PITR Monitor | - | Differential backup schedule of Postgres; the newest backup may be this old plus PITR_BACKUP_GRACE_HOURS. |
| `WAL_BACKUP_FULL_INTERVAL_HOURS` | PITR Monitor | - | Full backup schedule of Postgres; the newest full may be this old plus PITR_BACKUP_GRACE_HOURS. |
| `PITR_FIRST_BACKUP_GRACE_MINUTES` | PITR Monitor | 120 | After a new cluster is created, missing archives or backups are only warnings for this long. |
| `DB_HOST` | PgBouncer | - | Postgres private hostname that PgBouncer forwards to. |
| `DB_PORT` | PgBouncer | - | Postgres port. |
| `DB_USER` | PgBouncer | (secret) | Postgres superuser; written to PgBouncer's userlist and used as auth_user, so other roles can log in through the pool too. |
| `AUTH_TYPE` | PgBouncer | scram-sha-256 | Client authentication; matches Postgres' SCRAM password encryption. |
| `POOL_MODE` | PgBouncer | transaction | transaction = a server connection per transaction (best multiplexing). Use session for apps that need session state. |
| `ADMIN_USERS` | PgBouncer | - | Users allowed to run SHOW POOLS / SHOW STATS on the pgbouncer admin database. |
| `DB_PASSWORD` | PgBouncer | (secret) | Password of that user (kept in sync by reference). |
| `LISTEN_ADDR` | PgBouncer | * | Listen on all IPv4 and IPv6 addresses (Railway's private network can be IPv6-only). |
| `LISTEN_PORT` | PgBouncer | 6432 | PgBouncer port on the private network. |
| `MAX_CLIENT_CONN` | PgBouncer | 1000 | Maximum client connections to PgBouncer. |
| `DATABASE_POOL_URL` | PgBouncer | - | Pooled connection string for your apps (also exposed on the Postgres service). No TLS: it stays on the private network. |
| `DEFAULT_POOL_SIZE` | PgBouncer | 20 | Server connections per database/user pair; keep the total under Postgres max_connections (500 on Railway's image). |
| `MAX_PREPARED_STATEMENTS` | PgBouncer | 200 | Protocol-level prepared statements tracked per connection, so drivers that prepare statements work in transaction mode. 0 disables. |

## Configuration

- **Start command:** `/usr/bin/tini -g -- /bin/bash -c 'set -e; D="${PGDATA%/}"; F="$D/pitr-tuning.conf"; C="$D/postgresql.conf"; I=/docker-entrypoint-initdb.d; X=/tmp/pitr-tuning.conf; R="${WAL_RECOVER_FROM_BUCKET:-}${POSTGRES_RECOVERY_TARGET_TIME:-}${POSTGRES_RECOVERY_TARGET_XID:-}"; if [ -n "$R" ] && [ -n "${WAL_ARCHIVE_BUCKET:-}" ] && [ -s "$D/PG_VERSION" ] && [ ! -e "$D/.pgbackrest_restored" ] && [ ! -e "$D/.pitr_staging" ] && [ ! -e "$D/.pitr_configured" ]; then echo "pitr-guard: WAL_RECOVER_FROM_* or POSTGRES_RECOVERY_TARGET_* is set on this live database; ignoring it so this data directory is never rewound in place. Set PITR_RESTORE_TARGET_TIME on the Postgres Restore service instead, and remove these variables here." >&2; unset WAL_RECOVER_FROM_BUCKET WAL_RECOVER_FROM_ENDPOINT WAL_RECOVER_FROM_REGION WAL_RECOVER_FROM_KEY WAL_RECOVER_FROM_SECRET WAL_RECOVER_FROM_PATH WAL_RECOVER_FROM_S3_URI_STYLE POSTGRES_RECOVERY_TARGET_TIME POSTGRES_RECOVERY_TARGET_XID; fi; echo "CREATE EXTENSION IF NOT EXISTS pg_stat_statements;" > $I/zz-pitr-extensions.sql; k() { v=$1; if [ $v -lt $2 ]; then v=$2; fi; if [ $v -gt $3 ]; then v=$3; fi; echo $v; }; n() { case "$1" in ""|*[!0-9]*) echo $2 ;; *) echo $1 ;; esac; }; w() { echo "$1 = $2" >> $X; }; if [ "${PG_TUNING:-auto}" = off ]; then rm -f $F $I/zz-pitr-conf.sh; echo "pitr-tune: PG_TUNING=off, Postgres defaults apply"; else H=$(( $(n "$(grep -m 1 MemTotal /proc/meminfo | tr -s " " | cut -d " " -f 2)" 1048576) / 1024 )); M=$(( $(n "$(cat /sys/fs/cgroup/memory.max 2>/dev/null)" $((H * 1048576))) / 1048576 )); if [ $M -gt $H ]; then M=$H; fi; B=$(k $(n "$PG_MEMORY_LIMIT_MB" $(k $M 256 8192)) 256 4194304); N=$(nproc); read -r Q P 2>/dev/null < /sys/fs/cgroup/cpu.max || Q=max; case "$Q" in ""|*[!0-9]*) ;; *) N=$(k $(( (Q + P - 1) / P )) 1 $N) ;; esac; N=$(k $(n "$PG_CPU_LIMIT" $(k $N 1 8)) 1 256); V=$(( $(n "$(df -Pk "${D%/*}" 2>/dev/null | tail -n 1 | tr -s " " | cut -d " " -f 2)" 5242880) / 1024 )); Z=pglz; L=$(ldd "$(command -v postgres)" 2>/dev/null || true); case "$L" in *libzstd*) Z=zstd ;; *liblz4*) Z=lz4 ;; esac; PW=$(k $N 2 64); echo "# PITR template: rewritten at every boot from budget ${B}MB (container ${M}MB), ${N} cpus, volume ${V}MB; ALTER SYSTEM overrides it" > $X; w shared_buffers $(k $((B / 4)) 128 1048576)MB; w effective_cache_size $((B * 3 / 4))MB; w maintenance_work_mem $(k $((B / 16)) 64 1024)MB; w work_mem $(k $((B / 256)) 4 64)MB; w min_dynamic_shared_memory $(k $((B / 32)) 32 512)MB; w max_worker_processes $(k $((PW + 4)) 8 128); w max_parallel_workers $PW; w max_parallel_workers_per_gather $(k $((N / 2)) 0 2); w max_parallel_maintenance_workers $(k $((N / 2)) 1 4); w random_page_cost 1.1; w effective_io_concurrency 200; w maintenance_io_concurrency 200; w track_io_timing on; w wal_compression $Z; w checkpoint_timeout 15min; w max_wal_size $(k $((V / 16)) 1024 8192)MB; chmod 644 $X; if [ -f $D/PG_VERSION ] && [ -f $C ]; then install -o postgres -g postgres -m 600 $X $F; grep -qsF "include_if_exists = pitr-tuning.conf" $C || echo "include_if_exists = pitr-tuning.conf" >> $C; sync $F $C 2>/dev/null || true; else echo "cp $X $F && chmod 600 $F && { grep -qsF pitr-tuning.conf $C || echo include_if_exists = pitr-tuning.conf >> $C; }" > $I/zz-pitr-conf.sh; fi; echo "pitr-tune: $(paste -sd " " $X)"; fi; exec /usr/local/bin/wrapper.sh "$@"' pitr-start postgres -p 5432 -c listen_addresses=*`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage · **Tags:** postgres, postgresql, pitr, point-in-time-recovery, pgbackrest · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/postgresql-18-with-point-in-time-recover)
