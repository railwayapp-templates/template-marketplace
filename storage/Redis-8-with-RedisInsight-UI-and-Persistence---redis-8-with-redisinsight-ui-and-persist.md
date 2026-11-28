# Deploy Redis 8 with RedisInsight UI and Persistence on Railway

Password-protected Redis 8 with JSON, Search, persistence and a web UI.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/redis-8-with-redisinsight-ui-and-persist)

## About

Redis is an in-memory data store used as a cache, session store, queue backend and document and vector database. This community template runs Redis 8.10 from the official image with a generated password, AOF and RDB persistence on a volume, the RedisInsight web UI behind a login, and daily backups to a Railway Bucket.

Running Redis well takes more than starting the server. It needs a password on every connection, persistence that survives restarts and redeploys, a memory cap below the container limit so the kernel does not kill it, and copies of the data outside the volume. This template keeps Railway's Redis service name and variables, so `${{Redis.REDIS_URL}}` references keep working, and adds those pieces: append-only file plus snapshots, a memory cap sized from the service's limit, RedisInsight preconnected to your database behind a password gateway, and a cron job that writes verified RDB backups with retention and can restore them.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RedisInsight | `redis/redisinsight:3.8.0` | Database |
| Redis | `redis:8.10.3` | Database |
| RedisInsight Gateway | [baranberkay96/redis-railway](https://github.com/baranberkay96/redis-railway) (branch: main) (root: /services/redisinsight-gateway) | Web service |
| Redis Backup | [baranberkay96/redis-railway](https://github.com/baranberkay96/redis-railway) (branch: main) (root: /services/backup) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | RedisInsight | 5540 | Port Railway's healthcheck probes (/api/health); must match RI_APP_PORT. |
| `RI_APP_HOST` | RedisInsight | :: | Listen on all IPv4 and IPv6 addresses (Railway's private network can resolve to IPv6). |
| `RI_APP_PORT` | RedisInsight | 5540 | Port RedisInsight listens on. |
| `RI_REDIS_HOST` | RedisInsight | - | Preconfigured database: Redis private hostname. |
| `RI_REDIS_PORT` | RedisInsight | - | Preconfigured database: Redis port. |
| `RI_REDIS_ALIAS` | RedisInsight | Redis on Railway | Name of the preconfigured database in RedisInsight's list. |
| `RI_FILES_LOGGER` | RedisInsight | false | No log files on the volume (they would grow without bound). |
| `RI_STDOUT_LOGGER` | RedisInsight | true | Log to stdout so logs show in Railway. |
| `RI_ENCRYPTION_KEY` | RedisInsight | - | Encrypts the passwords RedisInsight stores in /data. Do not change it later (stored passwords become unreadable). |
| `RI_REDIS_PASSWORD` | RedisInsight | (secret) | Preconfigured database: Redis password (follows the Redis service by reference). |
| `RI_REDIS_USERNAME` | RedisInsight | (secret) | Preconfigured database: Redis user. |
| `RI_DATABASE_MANAGEMENT` | RedisInsight | true | true = databases can be added and edited in the UI. false = only the preconfigured Redis is shown. |
| `RI_ACCEPT_TERMS_AND_CONDITIONS` | RedisInsight | false | false = you accept RedisInsight's terms in the UI on first visit. true = accepted for you, analytics and notifications off. |
| `REDISHOST` | Redis | - | Private hostname of this service (redis.railway.internal), reachable only from services in the same environment. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on (IPv4 and IPv6). |
| `REDISUSER` | Redis | default | Redis user for clients (the built-in default user). |
| `REDIS_URL` | Redis | - | Connection string over the private network. Reference it from other services as ${{Redis.REDIS_URL}}. |
| `REDIS_SAVE` | Redis | 3600 1 300 100 60 10000 | RDB snapshot points as 'seconds changes' pairs (Redis defaults). off = no RDB snapshots. |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name. |
| `REDIS_PASSWORD` | Redis | (secret) | Password of the default user, generated at deploy (letters only, URL-safe). Required by every connection, private and public. |
| `REDIS_MAXMEMORY` | Redis | auto | Memory cap. auto = REDIS_MAXMEMORY_PERCENT of the container limit; or a size like 256mb / 2gb; 0 = no cap. |
| `REDIS_APPENDONLY` | Redis | yes | yes = append-only file (AOF) persistence on the volume. no = RDB snapshots only (or nothing if REDIS_SAVE=off). |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string through the public TCP proxy (no TLS, egress-billed). Empty if the proxy is removed. |
| `REDIS_APPENDFSYNC` | Redis | everysec | AOF fsync policy: everysec (at most ~1 s of writes lost on a crash), always (slow, safest) or no. |
| `REDIS_EXTRA_CONFIG` | Redis | - | Extra redis.conf lines appended last, one directive per line (raw editor), e.g. ACL users or io-threads 4. |
| `REDIS_MAXMEMORY_POLICY` | Redis | noeviction | What happens at the cap. noeviction = refuse writes (stores, queues). allkeys-lru / allkeys-lfu = evict (caches). |
| `REDIS_MAXMEMORY_PERCENT` | Redis | 75 | Share of the container memory limit used by auto (10-95). The rest is headroom for fork during RDB/AOF rewrites. |
| `PORT` | RedisInsight Gateway | 8080 | Port the gateway listens on; Railway's healthcheck probes /healthz here. |
| `REDISINSIGHT_URL` | RedisInsight Gateway | - | Public URL of RedisInsight (log in with BASIC_AUTH_USERNAME / BASIC_AUTH_PASSWORD). |
| `BASIC_AUTH_PASSWORD` | RedisInsight Gateway | (secret) | Login password for RedisInsight, generated at deploy (16+ characters). Hashed with bcrypt at start. |
| `BASIC_AUTH_USERNAME` | RedisInsight Gateway | (secret) | Login name for RedisInsight (A-Z a-z 0-9 . _ -). |
| `REDISINSIGHT_UPSTREAM` | RedisInsight Gateway | - | RedisInsight on the private network; the gateway is its only public entry point. |
| `REDIS_HOST` | Redis Backup | - | Redis private hostname. |
| `REDIS_PORT` | Redis Backup | - | Redis port. |
| `REDIS_USER` | Redis Backup | (secret) | Redis user (needs SYNC for redis-cli --rdb; the default user has it). |
| `BACKUP_PREFIX` | Redis Backup | redis | Folder in the bucket; each run writes {prefix}/{UTC timestamp}/. |
| `REDIS_PASSWORD` | Redis Backup | (secret) | Redis password (follows the Redis service by reference). |
| `BACKUP_KEEP_MIN` | Redis Backup | 3 | Always keep at least this many complete runs, whatever their age. |
| `BACKUP_WORK_DIR` | Redis Backup | /tmp | Scratch directory for the snapshot (needs free space of about the RDB size). |
| `BACKUP_S3_BUCKET` | Redis Backup | - | Railway Bucket that stores the backups. |
| `BACKUP_S3_REGION` | Redis Backup | - | Bucket region. |
| `BACKUP_COMPRESSION` | Redis Backup | gzip | gzip = dump.rdb.gz; none = plain dump.rdb. |
| `BACKUP_RESTORE_RUN` | Redis Backup | - | Set to a run folder (e.g. 20261031T032000Z) to REPLACE all Redis data with that backup on the next run. Clear afterwards. |
| `BACKUP_S3_ENDPOINT` | Redis Backup | - | Bucket S3 endpoint. |
| `BACKUP_RESTORE_PORT` | Redis Backup | 6390 | Port of the temporary restore server inside this job; Redis connects to it over the private network. |
| `BACKUP_WAIT_SECONDS` | Redis Backup | 300 | How long a run waits for Redis to answer PING before failing. |
| `BACKUP_RETENTION_DAYS` | Redis Backup | 14 | Delete complete runs older than this many days. |
| `BACKUP_RESTORE_TIMEOUT` | Redis Backup | 1800 | Seconds a restore may take before it is aborted (Redis is then promoted back unchanged or partially synced). |
| `BACKUP_S3_ACCESS_KEY_ID` | Redis Backup | - | Bucket access key. |
| `BACKUP_S3_FORCE_PATH_STYLE` | Redis Backup | false | Keep false: Railway Buckets use virtual-hosted-style URLs. true only for buckets whose Credentials tab says path-style. |
| `BACKUP_S3_SECRET_ACCESS_KEY` | Redis Backup | (secret) | Bucket secret key. |

## Configuration

- **Healthcheck:** `/api/health`
- **Volume:** `/data`
- **Start command:** `/bin/bash -c 'set -eu; D="${RAILWAY_VOLUME_MOUNT_PATH:-/data}"; D="${D%/}"; C=/etc/redis-railway; F="$C/redis.conf"; log() { echo "redis-railway: $*"; }; num() { case "$1" in ""|*[!0-9]*) echo "$2" ;; *) echo "$1" ;; esac; }; low() { echo "$1" | tr "[:upper:]" "[:lower:]"; }; w() { echo "$*" >> "$F"; }; P="${REDIS_PASSWORD:-}"; R="^[A-Za-z0-9._~-]{16,}$"; if [[ ! "$P" =~ $R ]]; then log "REDIS_PASSWORD needs 16+ characters of A-Z a-z 0-9 . _ ~ -"; exit 1; fi; H=$(( $(num "$(grep -m 1 MemTotal /proc/meminfo | tr -s " " | cut -d " " -f 2)" 1048576) * 1024 )); L=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || cat /sys/fs/cgroup/memory/memory.limit_in_bytes 2>/dev/null || echo max); L=$(num "$L" "$H"); if [ "$L" -gt "$H" ]; then L=$H; fi; MM=$(low "${REDIS_MAXMEMORY:-auto}"); PCT=$(num "${REDIS_MAXMEMORY_PERCENT:-75}" 75); if [ "$PCT" -lt 10 ] || [ "$PCT" -gt 95 ]; then PCT=75; fi; R="^[0-9]+([kmg]b?)?$"; if [ -z "$MM" ] || [ "$MM" = auto ]; then MM=$(( L / 100 * PCT )); MS="${PCT}% of ${L}"; elif [[ "$MM" =~ $R ]]; then MS=REDIS_MAXMEMORY; else log "REDIS_MAXMEMORY must be auto, 0 or a size like 512mb"; exit 1; fi; AOF=$(low "${REDIS_APPENDONLY:-yes}"); case "$AOF" in yes|true|on|1) AOF=yes ;; *) AOF=no ;; esac; SAVE=$(low "${REDIS_SAVE-3600 1 300 100 60 10000}"); case "$SAVE" in off|none|no|false) SAVE="" ;; esac; R="^[0-9 ]*$"; if [[ ! "$SAVE" =~ $R ]]; then log "REDIS_SAVE must be seconds/changes pairs or off"; exit 1; fi; mkdir -p "$D"; rm -rf "$D/lost+found"; cd "$D"; M="$D/.railway-appendonly"; PRE=""; if [ "$AOF" = yes ] && [ -s dump.rdb ] && { [ ! -d appendonlydir ] || [ "$(cat "$M" 2>/dev/null || true)" = no ]; }; then if [ -d appendonlydir ]; then rm -rf appendonlydir.stale-*; mv appendonlydir "appendonlydir.stale-$(date -u +%Y%m%dT%H%M%SZ)"; fi; PRE="preload-file rdb:$D/dump.rdb"; log "AOF was off: loading dump.rdb once to build the AOF"; fi; echo "$AOF" > "$M"; chown -R redis:redis "$D"; umask 077; mkdir -p "$C"; : > "$F"; w "bind * -::*"; w "protected-mode yes"; w "requirepass $P"; w "dir $D"; w "appendonly $AOF"; w "appendfsync $(low "${REDIS_APPENDFSYNC:-everysec}")"; if [ -n "$SAVE" ]; then w "save $SAVE"; fi; if [ -n "$PRE" ]; then w "$PRE"; fi; w "maxmemory $MM"; w "maxmemory-policy $(low "${REDIS_MAXMEMORY_POLICY:-noeviction}")"; w "enable-protected-configs no"; w "enable-debug-command no"; w "enable-module-command no"; if [ -n "${REDIS_EXTRA_CONFIG:-}" ]; then echo "$REDIS_EXTRA_CONFIG" >> "$F"; fi; chown -R redis:redis "$C"; export SKIP_FIX_PERMS=1; log "maxmemory $MM ($MS), appendonly $AOF, save ${SAVE:-off}, dir $D"; if [ -z "$SAVE" ]; then exec docker-entrypoint.sh redis-server "$F" --save ""; fi; exec docker-entrypoint.sh redis-server "$F"'`
- **TCP Proxies:** 6379
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Storage · **Tags:** redis, redisinsight, cache, key-value, redis-json · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/redis-8-with-redisinsight-ui-and-persist)
