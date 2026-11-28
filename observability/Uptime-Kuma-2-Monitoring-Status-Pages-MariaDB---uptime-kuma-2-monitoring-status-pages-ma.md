# Deploy Uptime Kuma 2 Monitoring + Status Pages (MariaDB) on Railway

Self-hosted uptime monitoring, alerts and status pages on MariaDB.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/uptime-kuma-2-monitoring-status-pages-ma)

## About

Uptime Kuma is a self-hosted monitoring tool: it checks websites, APIs, ports, DNS, databases, Docker hosts and more every few seconds, alerts you through 90+ notification services, and publishes status pages. This template runs Uptime Kuma 2.5.12 on MariaDB 12.3 LTS, with the admin account created from a generated password.

> Community template, not affiliated with the Uptime Kuma project.

Uptime Kuma is a Node.js app with a web dashboard. Version 2 can store its data in MariaDB instead of a single SQLite file, which keeps the dashboard fast when you have many monitors and a long history. This template runs Uptime Kuma and a MariaDB service on Railway's private network, with a volume for uploads and screenshots.

A fresh Uptime Kuma normally shows a "create your admin account" page to whoever opens it first, which on a public domain could be anyone. This template creates the admin account before the web server starts, from `UPTIME_KUMA_ADMIN_USERNAME` and the generated `UPTIME_KUMA_ADMIN_PASSWORD`, so that page is never exposed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Uptime Kuma | [baranberkay96/uptime-kuma-railway](https://github.com/baranberkay96/uptime-kuma-railway) (branch: main) (root: /services/uptime-kuma) | Web service |
| MariaDB | `mariadb:12.3.3@sha256:4aaf88b3106382c8c18e49f0cec60267be618fc22f858c4503afb2a2555afed3` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | Uptime Kuma | UTC | Server time zone, e.g. Europe/Istanbul (status pages and reports use it). |
| `PORT` | Uptime Kuma | 3001 | HTTP port (public domain target and healthcheck). |
| `UPTIME_KUMA_DB_NAME` | Uptime Kuma | - | MariaDB database for Uptime Kuma. |
| `UPTIME_KUMA_DB_PORT` | Uptime Kuma | - | MariaDB port. |
| `UPTIME_KUMA_DB_TYPE` | Uptime Kuma | mariadb | mariadb (the MariaDB service, recommended) or sqlite (file on the volume). Choose before the first start; there is no automatic migration. |
| `UPTIME_KUMA_DB_HOSTNAME` | Uptime Kuma | - | MariaDB host on the private network. |
| `UPTIME_KUMA_DB_PASSWORD` | Uptime Kuma | (secret) | MariaDB password (kept in sync by reference). |
| `UPTIME_KUMA_DB_USERNAME` | Uptime Kuma | (secret) | MariaDB user. |
| `UPTIME_KUMA_ADMIN_PASSWORD` | Uptime Kuma | (secret) | Admin password, generated at deploy and applied at the first start only (min. 12 characters). Change it later in Settings > Security. |
| `UPTIME_KUMA_ADMIN_USERNAME` | Uptime Kuma | (secret) | Admin user created at the first start (letters, digits, . _ @ -). |
| `UPTIME_KUMA_ADMIN_RESET_PASSWORD` | Uptime Kuma | (secret) | true = set the admin password to UPTIME_KUMA_ADMIN_PASSWORD at the next start (lost password). Set back to false afterwards. |
| `UPTIME_KUMA_DB_POOL_MAX_CONNECTIONS` | Uptime Kuma | 10 | Maximum database connections (1-100). |
| `DB_TUNING` | MariaDB | auto | auto = size buffer pool, redo log, connections and temp tables from the container memory limit at every boot; off = MariaDB defaults. |
| `MYSQLHOST` | MariaDB | - | Private hostname of this database (mariadb.railway.internal). Used by the Data panel and other services. |
| `MYSQLPORT` | MariaDB | 3306 | MariaDB port (private network). |
| `MYSQLUSER` | MariaDB | - | User for the Data panel and the MYSQL_* URLs (the app user, not root). |
| `MYSQL_URL` | MariaDB | - | Private connection URL, same name and format as Railway MySQL. Reference it as ${{MariaDB.MYSQL_URL}}. |
| `MARIADB_URL` | MariaDB | - | Private connection URL with the mariadb:// scheme (MariaDB Node.js/Python connectors). |
| `DB_COLLATION` | MariaDB | utf8mb4_unicode_ci | Server collation (charset is always utf8mb4). utf8mb4_unicode_ci works with every MySQL client; utf8mb4_uca1400_ai_ci is MariaDB's newer default. |
| `MARIADB_USER` | MariaDB | (secret) | User created on first boot with all privileges on MARIADB_DATABASE only (Uptime Kuma connects as this user). |
| `DB_EXTRA_ARGS` | MariaDB | - | Extra mariadbd options appended to the command line, space-separated (e.g. --sql-mode=TRADITIONAL). They override the tuning file. |
| `MYSQLDATABASE` | MariaDB | - | Default database for the Data panel and the MYSQL_* URLs. |
| `MYSQLPASSWORD` | MariaDB | (secret) | Password of MYSQLUSER. |
| `MYSQL_DATABASE` | MariaDB | - | Same as MARIADB_DATABASE, under Railway MySQL's name. |
| `MARIADB_DATABASE` | MariaDB | uptime_kuma | Database created on first boot for Uptime Kuma. |
| `MARIADB_PASSWORD` | MariaDB | (secret) | App user password, generated at deploy. Changing it later needs ALTER USER as well. |
| `DB_BUFFER_POOL_MB` | MariaDB | auto | InnoDB buffer pool in MB. auto = half of DB_MEMORY_LIMIT_MB (memory is used only as data is read). |
| `DB_SLOW_QUERY_LOG` | MariaDB | off | on = log queries slower than DB_LONG_QUERY_TIME to the mysql.slow_log table. |
| `DB_LONG_QUERY_TIME` | MariaDB | 2 | Slow query threshold in seconds (decimals allowed), used when DB_SLOW_QUERY_LOG=on. |
| `DB_MAX_CONNECTIONS` | MariaDB | auto | max_connections. auto = DB_MEMORY_LIMIT_MB / 8, between 100 and 500. |
| `DB_MEMORY_LIMIT_MB` | MariaDB | 512 | RAM the tuning plans for in MB (512 suits Uptime Kuma; buffer pool = half). Raise it for thousands of monitors, or auto = the container limit. |
| `MYSQL_ROOT_PASSWORD` | MariaDB | (secret) | Same as MARIADB_ROOT_PASSWORD, under Railway MySQL's name. |
| `MARIADB_AUTO_UPGRADE` | MariaDB | 1 | Run mariadb-upgrade (after a backup of the system tables) when the image version changes. Read by the image's entrypoint. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Root password, generated at deploy (letters and digits). Not used by Uptime Kuma; keep it for administration. |

## Configuration

- **Healthcheck:** `/api/entry-page`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Start command:** `/bin/bash -c 'set -e; F=/etc/mysql/conf.d/zz-railway.cnf; X=/tmp/zz-railway.cnf; k() { v=$1; if [ $v -lt $2 ]; then v=$2; fi; if [ $v -gt $3 ]; then v=$3; fi; echo $v; }; n() { case "$1" in ""|*[!0-9]*) echo $2 ;; *) echo $1 ;; esac; }; w() { echo "$1 = $2" >> $X; }; echo "# Railway template: rewritten at every boot from the DB_* variables; DB_EXTRA_ARGS overrides it" > $X; echo "[mariadbd]" >> $X; COL="${DB_COLLATION:-utf8mb4_unicode_ci}"; case "$COL" in utf8mb4_) COL=bad ;; utf8mb4_*[!a-z0-9_]*) COL=bad ;; utf8mb4_*) ;; *) COL=bad ;; esac; if [ "$COL" = bad ]; then echo "mariadb-tune: DB_COLLATION=${DB_COLLATION} is not a utf8mb4 collation name, using utf8mb4_unicode_ci"; COL=utf8mb4_unicode_ci; fi; w character_set_server utf8mb4; w collation_server $COL; if [ "$COL" != utf8mb4_uca1400_ai_ci ]; then w character_set_collations utf8mb4=$COL; fi; w max_allowed_packet 64M; w innodb_use_native_aio 0; w ignore_db_dirs lost+found; case "${DB_SLOW_QUERY_LOG:-off}" in on|ON|On|true|TRUE|True|yes|1) SLOW=on ;; *) SLOW=off ;; esac; if [ $SLOW = on ]; then LQT="${DB_LONG_QUERY_TIME:-2}"; case "$LQT" in ""|.|*[!0-9.]*|*.*.*) LQT=2 ;; esac; w log_output TABLE; w log_slow_query ON; w log_slow_query_time $LQT; fi; if [ "${DB_TUNING:-auto}" = off ]; then echo "mariadb-tune: DB_TUNING=off, MariaDB defaults apply to memory and connections"; else H=$(( $(n "$(grep -m 1 MemTotal /proc/meminfo | tr -s " " | cut -d " " -f 2)" 1048576) / 1024 )); L=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || cat /sys/fs/cgroup/memory/memory.limit_in_bytes 2>/dev/null || echo max); M=$(( $(n "$L" $((H * 1048576))) / 1048576 )); if [ $M -gt $H ]; then M=$H; fi; B=$(k $(n "$DB_MEMORY_LIMIT_MB" $(k $M 256 8192)) 256 4194304); P=$(k $(n "$DB_BUFFER_POOL_MB" $(k $((B / 2)) 128 2097152)) 32 4194304); C=$(k $(n "$DB_MAX_CONNECTIONS" $(k $((B / 8)) 100 500)) 10 100000); T=$(k $((B / 64)) 16 64); w innodb_buffer_pool_size ${P}M; w innodb_log_file_size $(k $((P / 4)) 96 512)M; w max_connections $C; w tmp_table_size ${T}M; w max_heap_table_size ${T}M; w innodb_io_capacity 1000; w innodb_io_capacity_max 2000; echo "mariadb-tune: budget ${B}MB (container ${M}MB, host ${H}MB)"; fi; mkdir -p /etc/mysql/conf.d; install -m 644 $X $F; echo "mariadb-tune: $(grep -v "^#" $X | paste -sd " " -)"; set -f; exec docker-entrypoint.sh "$@" ${DB_EXTRA_ARGS:-}' mariadb-start mariadbd`
- **Volume:** `/var/lib/mysql`

**Category:** Observability · **Tags:** uptime-kuma, uptime, monitoring, status-page, alerts · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/uptime-kuma-2-monitoring-status-pages-ma)
