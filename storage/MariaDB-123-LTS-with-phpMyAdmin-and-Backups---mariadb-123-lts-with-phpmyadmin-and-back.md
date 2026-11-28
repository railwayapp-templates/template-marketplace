# Deploy MariaDB 12.3 LTS with phpMyAdmin and Backups on Railway

MySQL-compatible MariaDB LTS, tuned, with phpMyAdmin and daily backups.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mariadb-123-lts-with-phpmyadmin-and-back)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mariadb-123-lts-with-phpmyadmin-and-back?referralCode=20H68q)

MariaDB is an open-source relational database that speaks the MySQL protocol and SQL dialect. This community template runs MariaDB 12.3 LTS on Railway with Railway-MySQL-compatible connection variables, memory-aware tuning, a pre-connected phpMyAdmin web UI and daily verified backups to a Railway Bucket.

A production MariaDB needs more than the container. The InnoDB buffer pool should match the memory the service actually has, the character set should work with every MySQL driver your apps use, the admin UI must not become an open door, and the data needs copies outside the volume. This template pins the 12.3 long-term-support release, sizes the buffer pool, redo log and connection limit from the container's memory limit at every boot, uses utf8mb4 with a MySQL-compatible collation, listens on IPv4 and IPv6, and exposes the same variable names as Railway's MySQL, so apps written for it connect without code changes. A cron job writes compressed, read-back-verified `mariadb-dump` backups with retention.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB Backup | [baranberkay96/mariadb-railway](https://github.com/baranberkay96/mariadb-railway) (branch: main) (root: /services/backup) | Worker |
| phpMyAdmin | `phpmyadmin:5.2.3-apache` | Web service |
| MariaDB | `mariadb:12.3.3` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `BACKUP_TLS` | MariaDB Backup | verify | verify = TLS with MariaDB's password-based certificate check; require = TLS without the check; off = plain TCP (private network only). |
| `BACKUP_PREFIX` | MariaDB Backup | mariadb | Folder in the bucket; each run writes {prefix}/{UTC timestamp}/. |
| `BACKUP_VERIFY` | MariaDB Backup | true | true = read each dump back from the bucket and check its zstd checksums and the mariadb-dump footer. |
| `BACKUP_DB_HOST` | MariaDB Backup | - | MariaDB private hostname. |
| `BACKUP_DB_PORT` | MariaDB Backup | - | MariaDB port. |
| `BACKUP_DB_USER` | MariaDB Backup | (secret) | Account used for the dumps; root is needed to read every database and the account list. |
| `BACKUP_KEEP_MIN` | MariaDB Backup | 3 | Always keep at least this many complete runs, whatever their age. |
| `BACKUP_DATABASES` | MariaDB Backup | - | Databases to dump, comma-separated. Empty = every database except information_schema, performance_schema, sys and mysql. |
| `BACKUP_S3_BUCKET` | MariaDB Backup | - | Railway Bucket that stores the backups. |
| `BACKUP_S3_REGION` | MariaDB Backup | - | Bucket region. |
| `BACKUP_ZSTD_LEVEL` | MariaDB Backup | 3 | zstd compression level, 1 (fast) to 19 (small). |
| `BACKUP_DB_PASSWORD` | MariaDB Backup | (secret) | Password of that account (kept in sync by reference). |
| `BACKUP_S3_ENDPOINT` | MariaDB Backup | - | Bucket S3 endpoint. |
| `BACKUP_WAIT_SECONDS` | MariaDB Backup | 300 | How long a run waits for MariaDB to accept connections before failing. |
| `BACKUP_RETENTION_DAYS` | MariaDB Backup | 14 | Delete complete runs older than this many days. |
| `BACKUP_S3_ACCESS_KEY_ID` | MariaDB Backup | - | Bucket access key. |
| `BACKUP_S3_FORCE_PATH_STYLE` | MariaDB Backup | false | Keep false: Railway Buckets use virtual-hosted-style URLs. true only for buckets whose Credentials tab says path-style. |
| `BACKUP_S3_SECRET_ACCESS_KEY` | MariaDB Backup | (secret) | Bucket secret key. |
| `PORT` | phpMyAdmin | 80 | Port Apache listens on; the public domain and the healthcheck use it. |
| `PMA_HOST` | phpMyAdmin | - | MariaDB host on the private network; phpMyAdmin is pre-connected to it. |
| `PMA_PORT` | phpMyAdmin | - | MariaDB port. |
| `MEMORY_LIMIT` | phpMyAdmin | 512M | PHP memory limit per request (imports and exports of large tables). |
| `UPLOAD_LIMIT` | phpMyAdmin | 64M | Largest file the Import tab accepts (PHP upload and POST size). |
| `PMA_ALLOW_ROOT` | phpMyAdmin | false | true allows the MariaDB root account to log in through the web UI. Keep false and log in as the app user unless you need server-wide admin. |
| `HIDE_PHP_VERSION` | phpMyAdmin | true | Do not send the PHP version in HTTP headers. |
| `PMA_APACHE_WORKERS` | phpMyAdmin | 10 | Maximum concurrent Apache/PHP workers (each up to MEMORY_LIMIT). Raise for many simultaneous users. |
| `PMA_USER_CONFIG_BASE64` | phpMyAdmin | PD9waHAKLyoKICogcGhwTXlBZG1pbiBzZXR0aW5ncyBhZGRlZCBieSB0aGUgUmFpbHdheSB0ZW1wbGF0ZSAiTWFyaWFEQiAxMi4zIExUUyB3aXRoCiAqIHBocE15QWRtaW4gYW5kIEJhY2t1cHMiLgogKgogKiBUaGUgb2ZmaWNpYWwgaW1hZ2UncyAvZXRjL3BocG15YWRtaW4vY29uZmlnLmluYy5waHAgY29uZmlndXJlcyBvbmUgc2VydmVyCiAqIGZyb20gUE1BX0hPU1QgLyBQTUFfUE9SVCAoY29va2llIGxvZ2luLCBhcmJpdHJhcnkgc2VydmVycyBvbmx5IHdoZW4KICogUE1BX0FSQklUUkFSWT0xKSBhbmQgdGhlbiBpbmNsdWRlcyAvZXRjL3BocG15YWRtaW4vY29uZmlnLnVzZXIuaW5jLnBocCB3aXRoCiAqICRpIHBvaW50aW5nIGF0IHRoYXQgc2VydmVyLiBUaGUgaW1hZ2UncyBlbnRyeXBvaW50IHdyaXRlcyB0aGlzIGZpbGUgdGhlcmUKICogZnJvbSB0aGUgUE1BX1VTRVJfQ09ORklHX0JBU0U2NCB2YXJpYWJsZSBhdCBldmVyeSBzdGFydC4KICoKICogRWRpdCB0aGlzIGZpbGUsIHRoZW4gcnVuIGBweXRob24zIHRvLXRlbXBsYXRlLnB5IC0td3JpdGVgIHRvIHJlZnJlc2gKICogUE1BX1VTRVJfQ09ORklHX0JBU0U2NCBpbiB0ZW1wbGF0ZS5qc29uLgogKi8KCiRyYWlsd2F5RW52VHJ1ZSA9IFsnMScsICd0cnVlJywgJ3llcycsICdvbiddOwoKLyogTWFyaWFEQidzIHJvb3QgYWNjb3VudCBjYW5ub3QgbG9nIGluIHRocm91Z2ggdGhlIHdlYiBVSSB1bmxlc3MgUE1BX0FMTE9XX1JPT1Q9dHJ1ZS4gKi8KJGNmZ1snU2VydmVycyddWyRpXVsnQWxsb3dSb290J10gPSBpbl9hcnJheSgKICAgIHN0cnRvbG93ZXIodHJpbSgoc3RyaW5nKSBnZXRlbnYoJ1BNQV9BTExPV19ST09UJykpKSwKICAgICRyYWlsd2F5RW52VHJ1ZSwKICAgIHRydWUKKTsKCi8qIEV2ZXJ5IGxvZ2luIG5lZWRzIGEgcGFzc3dvcmQgKHRoZSBpbWFnZSdzIGNvbmZpZy5pbmMucGhwIGFsbG93cyBlbXB0eSBvbmVzKS4gKi8KJGNmZ1snU2VydmVycyddWyRpXVsnQWxsb3dOb1Bhc3N3b3JkJ10gPSBmYWxzZTsKCi8qIE5ldmVyIG9mZmVyIGEgZnJlZS10ZXh0IHNlcnZlciBmaWVsZCwgd2hhdGV2ZXIgUE1BX0FSQklUUkFSWSBzYXlzLiAqLwokY2ZnWydBbGxvd0FyYml0cmFyeVNlcnZlciddID0gZmFsc2U7CgovKiBEbyBub3Qgc2hvdyBNYXJpYURCIGhvc3QgbmFtZXMgb3IgZHJpdmVyIGVycm9ycyBvbiB0aGUgbG9naW4gcGFnZS4gKi8KJGNmZ1snU2VydmVycyddWyRpXVsnaGlkZV9jb25uZWN0aW9uX2Vycm9ycyddID0gdHJ1ZTsKCi8qIEZhaWxlZCBsb2dpbnMgYXJlIHdyaXR0ZW4gdG8gdGhlIHNlcnZpY2UgbG9nICgidXNlciBkZW5pZWQ6IC4uLiIpLiAqLwokY2ZnWydBdXRoTG9nJ10gPSAncGhwJzsKJGNmZ1snQXV0aExvZ1N1Y2Nlc3MnXSA9IGZhbHNlOwoKLyogTm8gZXJyb3IgcmVwb3J0cyB0byBwaHBteWFkbWluLm5ldCwgbm8gR2l0IHJldmlzaW9uIG9yIHBocGluZm8oKSBpbiB0aGUgVUkuICovCiRjZmdbJ1NlbmRFcnJvclJlcG9ydHMnXSA9ICduZXZlcic7CiRjZmdbJ1Nob3dHaXRSZXZpc2lvbiddID0gZmFsc2U7CiRjZmdbJ1Nob3dQaHBJbmZvJ10gPSBmYWxzZTsKCnVuc2V0KCRyYWlsd2F5RW52VHJ1ZSk7Cg== | Template hardening for phpMyAdmin (root login switch, no empty passwords, no arbitrary servers, failed logins logged). Base64 of config.user.inc.php in the template repo; the image writes it at start. |
| `DB_TUNING` | MariaDB | auto | auto = size buffer pool, redo log, connections and temp tables from the container memory limit at every boot; off = MariaDB defaults. |
| `MYSQLHOST` | MariaDB | - | Private hostname of this database (mariadb.railway.internal). Used by the Data panel and other services. |
| `MYSQLPORT` | MariaDB | 3306 | MariaDB port (private network). |
| `MYSQLUSER` | MariaDB | - | User for the Data panel and the MYSQL_* URLs (the app user, not root). |
| `MYSQL_URL` | MariaDB | - | Private connection URL, same name and format as Railway MySQL. Reference it as ${{MariaDB.MYSQL_URL}}. |
| `MARIADB_URL` | MariaDB | - | Private connection URL with the mariadb:// scheme (MariaDB Node.js/Python connectors). |
| `DB_COLLATION` | MariaDB | utf8mb4_unicode_ci | Server collation (charset is always utf8mb4). utf8mb4_unicode_ci works with every MySQL client; utf8mb4_uca1400_ai_ci is MariaDB's newer default. |
| `MARIADB_USER` | MariaDB | (secret) | App user created on first boot with all privileges on MARIADB_DATABASE only. |
| `DB_EXTRA_ARGS` | MariaDB | - | Extra mariadbd options appended to the command line, space-separated (e.g. --sql-mode=TRADITIONAL). They override the tuning file. |
| `MYSQLDATABASE` | MariaDB | - | Default database for the Data panel and the MYSQL_* URLs. |
| `MYSQLPASSWORD` | MariaDB | (secret) | Password of MYSQLUSER. |
| `MYSQL_DATABASE` | MariaDB | - | Same as MARIADB_DATABASE, under Railway MySQL's name. |
| `MARIADB_DATABASE` | MariaDB | railway | Database created on first boot (the app database). |
| `MARIADB_PASSWORD` | MariaDB | (secret) | App user password, generated at deploy. Changing it later needs ALTER USER as well. |
| `MYSQL_PUBLIC_URL` | MariaDB | - | Connection URL from outside Railway through the TCP proxy, same name as Railway MySQL (egress is billed). |
| `DB_BUFFER_POOL_MB` | MariaDB | auto | InnoDB buffer pool in MB. auto = half of DB_MEMORY_LIMIT_MB (memory is used only as data is read). |
| `DB_SLOW_QUERY_LOG` | MariaDB | off | on = log queries slower than DB_LONG_QUERY_TIME to the mysql.slow_log table. |
| `DB_LONG_QUERY_TIME` | MariaDB | 2 | Slow query threshold in seconds (decimals allowed), used when DB_SLOW_QUERY_LOG=on. |
| `DB_MAX_CONNECTIONS` | MariaDB | auto | max_connections. auto = DB_MEMORY_LIMIT_MB / 8, between 100 and 500. |
| `DB_MEMORY_LIMIT_MB` | MariaDB | auto | RAM the tuning plans for. auto = the container limit capped at 8192 MB; set a number after resizing the service. |
| `MARIADB_PUBLIC_URL` | MariaDB | - | Connection URL from outside Railway through the TCP proxy (egress is billed). |
| `MYSQL_ROOT_PASSWORD` | MariaDB | (secret) | Same as MARIADB_ROOT_PASSWORD, under Railway MySQL's name. |
| `MARIADB_AUTO_UPGRADE` | MariaDB | 1 | Run mariadb-upgrade (after a backup of the system tables) when the image version changes. Read by the image's entrypoint. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Root password, generated at deploy (letters and digits, URL-safe). Used by the backup job. Changing it later needs ALTER USER as well. |

## Configuration

- **Start command:** `/bin/bash -c 'set -e; n() { case "$1" in ""|*[!0-9]*) echo $2 ;; *) echo $1 ;; esac; }; E=/etc/apache2/mods-enabled; N=$(ls $E/mpm_*.load 2>/dev/null | wc -l | tr -d " "); if [ "$N" -ne 1 ] || [ ! -e $E/mpm_prefork.load ]; then echo "pma-start: $N Apache MPM modules enabled, keeping mpm_prefork only"; rm -f $E/mpm_*.load $E/mpm_*.conf; a2enmod -q mpm_prefork; fi; W=$(n "$PMA_APACHE_WORKERS" 10); if [ $W -lt 2 ]; then W=2; fi; if [ $W -gt 256 ]; then W=256; fi; A=/etc/apache2/conf-enabled/zz-railway.conf; echo "ServerTokens Prod" > $A; echo "ServerSignature Off" >> $A; echo "<IfModule mpm_prefork_module>" >> $A; echo "StartServers 2" >> $A; echo "MinSpareServers 1" >> $A; echo "MaxSpareServers 4" >> $A; echo "ServerLimit $W" >> $A; echo "MaxRequestWorkers $W" >> $A; echo "MaxConnectionsPerChild 500" >> $A; echo "</IfModule>" >> $A; I="${PHP_INI_DIR:-/usr/local/etc/php}/conf.d/zz-railway.ini"; echo "display_errors = Off" > $I; echo "log_errors = On" >> $I; echo "expose_php = Off" >> $I; echo "pma-start: Apache prefork MaxRequestWorkers $W, PMA_HOST ${PMA_HOST:-unset}:${PMA_PORT:-3306}, root login ${PMA_ALLOW_ROOT:-false}"; exec /docker-entrypoint.sh apache2-foreground' pma-start`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/bash -c 'set -e; F=/etc/mysql/conf.d/zz-railway.cnf; X=/tmp/zz-railway.cnf; k() { v=$1; if [ $v -lt $2 ]; then v=$2; fi; if [ $v -gt $3 ]; then v=$3; fi; echo $v; }; n() { case "$1" in ""|*[!0-9]*) echo $2 ;; *) echo $1 ;; esac; }; w() { echo "$1 = $2" >> $X; }; echo "# Railway template: rewritten at every boot from the DB_* variables; DB_EXTRA_ARGS overrides it" > $X; echo "[mariadbd]" >> $X; COL="${DB_COLLATION:-utf8mb4_unicode_ci}"; case "$COL" in utf8mb4_) COL=bad ;; utf8mb4_*[!a-z0-9_]*) COL=bad ;; utf8mb4_*) ;; *) COL=bad ;; esac; if [ "$COL" = bad ]; then echo "mariadb-tune: DB_COLLATION=${DB_COLLATION} is not a utf8mb4 collation name, using utf8mb4_unicode_ci"; COL=utf8mb4_unicode_ci; fi; w character_set_server utf8mb4; w collation_server $COL; if [ "$COL" != utf8mb4_uca1400_ai_ci ]; then w character_set_collations utf8mb4=$COL; fi; w max_allowed_packet 64M; w innodb_use_native_aio 0; w ignore_db_dirs lost+found; case "${DB_SLOW_QUERY_LOG:-off}" in on|ON|On|true|TRUE|True|yes|1) SLOW=on ;; *) SLOW=off ;; esac; if [ $SLOW = on ]; then LQT="${DB_LONG_QUERY_TIME:-2}"; case "$LQT" in ""|.|*[!0-9.]*|*.*.*) LQT=2 ;; esac; w log_output TABLE; w log_slow_query ON; w log_slow_query_time $LQT; fi; if [ "${DB_TUNING:-auto}" = off ]; then echo "mariadb-tune: DB_TUNING=off, MariaDB defaults apply to memory and connections"; else H=$(( $(n "$(grep -m 1 MemTotal /proc/meminfo | tr -s " " | cut -d " " -f 2)" 1048576) / 1024 )); L=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || cat /sys/fs/cgroup/memory/memory.limit_in_bytes 2>/dev/null || echo max); M=$(( $(n "$L" $((H * 1048576))) / 1048576 )); if [ $M -gt $H ]; then M=$H; fi; B=$(k $(n "$DB_MEMORY_LIMIT_MB" $(k $M 256 8192)) 256 4194304); P=$(k $(n "$DB_BUFFER_POOL_MB" $(k $((B / 2)) 128 2097152)) 32 4194304); C=$(k $(n "$DB_MAX_CONNECTIONS" $(k $((B / 8)) 100 500)) 10 100000); T=$(k $((B / 64)) 16 64); w innodb_buffer_pool_size ${P}M; w innodb_log_file_size $(k $((P / 4)) 96 512)M; w max_connections $C; w tmp_table_size ${T}M; w max_heap_table_size ${T}M; w innodb_io_capacity 1000; w innodb_io_capacity_max 2000; echo "mariadb-tune: budget ${B}MB (container ${M}MB, host ${H}MB)"; fi; mkdir -p /etc/mysql/conf.d; install -m 644 $X $F; echo "mariadb-tune: $(grep -v "^#" $X | paste -sd " " -)"; set -f; exec docker-entrypoint.sh "$@" ${DB_EXTRA_ARGS:-}' mariadb-start mariadbd`
- **TCP Proxies:** 3306
- **Volume:** `/var/lib/mysql`

**Category:** Storage · **Tags:** mariadb, mysql, database, sql, phpmyadmin · **Languages:** Shell, Python, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/mariadb-123-lts-with-phpmyadmin-and-back)
