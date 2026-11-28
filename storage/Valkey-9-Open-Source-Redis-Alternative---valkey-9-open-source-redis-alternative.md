# Deploy Valkey 9 Open-Source Redis Alternative on Railway

BSD-licensed, Redis-compatible store with JSON, Bloom and Search modules.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/valkey-9-open-source-redis-alternative)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/valkey-9-open-source-redis-alternative?referralCode=20H68q)

Valkey is an open-source (BSD-3-Clause) key-value store that continues the Redis 7.2 code base under the Linux Foundation. This community template runs Valkey 9.1 with the JSON, Bloom and Search modules, AOF + RDB persistence on a volume, daily backups to a Railway Bucket, and the same variables as Railway's Redis.

Valkey speaks the Redis protocol, so existing Redis clients and apps connect without code changes. Running it well on a platform still takes some care: the password must be on from the first boot, memory must be capped below the service limit so the server refuses writes instead of being killed, data must survive redeploys, and you need copies off the volume. This template handles that. It generates the password, sizes `maxmemory` from the container's memory limit at every start, writes an append-only file every second plus RDB snapshots, listens on IPv4 and IPv6 for Railway's private network, and runs a nightly cron job that streams a verified snapshot to a Bucket. It has no web UI, which keeps it lean.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Valkey | [baranberkay96/valkey-railway](https://github.com/baranberkay96/valkey-railway) (branch: main) (root: /services/valkey) | Database |
| Valkey Backup | [baranberkay96/valkey-railway](https://github.com/baranberkay96/valkey-railway) (branch: main) (root: /services/valkey) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Valkey | - | Private hostname of Valkey (valkey.railway.internal), reachable from services in this environment. |
| `REDISPORT` | Valkey | 6379 | Port Valkey listens on (IPv4 and IPv6). Fixed; the TCP proxy targets it. |
| `REDISUSER` | Valkey | default | User name for AUTH (Valkey's default user). |
| `REDIS_URL` | Valkey | - | Connection string over the private network. Apps reference it as Valkey.REDIS_URL (same as Railway's Redis). |
| `VALKEY_URL` | Valkey | - | Same as REDIS_URL, for apps configured with Valkey naming. |
| `VALKEY_SAVE` | Valkey | 3600 1 300 100 60 10000 | RDB snapshot schedule as {seconds} {changes} pairs, next to the AOF. off = AOF only (less disk). |
| `BACKUP_PREFIX` | Valkey | valkey | Bucket folder of the backups (read by Valkey Backup and by restores). |
| `REDISPASSWORD` | Valkey | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name (same as Railway's Redis). |
| `REDIS_PASSWORD` | Valkey | (secret) | Password of the default user, generated at deploy (letters only, URL-safe). Applied at every start; min. 16 chars. |
| `VALKEY_MODULES` | Valkey | json,bloom,search | Modules to load: json, bloom, search, ldap or none. Keep every module whose data you have stored. |
| `BACKUP_S3_BUCKET` | Valkey | - | Railway Bucket with the backups (read only during a restore). |
| `BACKUP_S3_REGION` | Valkey | - | Bucket region. |
| `REDIS_PUBLIC_URL` | Valkey | - | Connection string from outside Railway via the TCP proxy (no TLS, billed as egress). For redis-cli/RedisInsight. |
| `VALKEY_MAXMEMORY` | Valkey | auto | auto = 75% of the service memory limit; a % of it (e.g. 60%); a size (512mb, 2gb); 0 = no cap. |
| `VALKEY_IO_THREADS` | Valkey | 1 | Valkey I/O threads. 1 suits most apps; try 2-8 for very high throughput on 4+ vCPU. |
| `VALKEY_PUBLIC_URL` | Valkey | - | Same as REDIS_PUBLIC_URL, for apps configured with Valkey naming. |
| `BACKUP_S3_ENDPOINT` | Valkey | - | Bucket S3 endpoint. |
| `VALKEY_APPENDFSYNC` | Valkey | everysec | AOF fsync: everysec (lose at most ~1 s on a crash), always (slowest, safest) or no. |
| `VALKEY_EXTRA_FLAGS` | Valkey | - | Extra valkey-server options, e.g. --notify-keyspace-events Ex --loglevel warning. |
| `VALKEY_RESTORE_FROM` | Valkey | - | Backup run to restore at the next start, e.g. 20261031T033000Z. Current data is kept in /data/pre-restore-*. |
| `VALKEY_SERVICE_ROLE` | Valkey | server | server = run valkey-server. The Valkey Backup service uses the same image with backup. |
| `VALKEY_SEARCH_THREADS` | Valkey | auto | Reader and writer threads of the Search module. auto = the service's CPU quota, at most 8. |
| `BACKUP_S3_ACCESS_KEY_ID` | Valkey | - | Bucket access key. |
| `VALKEY_MAXMEMORY_POLICY` | Valkey | noeviction | noeviction = writes fail at maxmemory (safe for queues/sessions). Pure cache: allkeys-lru or allkeys-lfu. |
| `BACKUP_S3_FORCE_PATH_STYLE` | Valkey | false | Keep false: Railway Buckets use virtual-hosted URLs. true only if the Credentials tab says path-style. |
| `BACKUP_S3_SECRET_ACCESS_KEY` | Valkey | (secret) | Bucket secret key (removed from the server's environment before Valkey starts). |
| `VALKEY_HOST` | Valkey Backup | - | Valkey private hostname. |
| `VALKEY_PORT` | Valkey Backup | - | Valkey port. |
| `BACKUP_PREFIX` | Valkey Backup | - | Bucket folder; each run writes {prefix}/{UTC time}/dump.rdb and MANIFEST.txt. Set it on Valkey. |
| `BACKUP_TMP_DIR` | Valkey Backup | /tmp | Where the snapshot is staged before upload; needs free space for one snapshot. |
| `BACKUP_KEEP_MIN` | Valkey Backup | 3 | Always keep at least this many complete runs, whatever their age. |
| `VALKEY_PASSWORD` | Valkey Backup | (secret) | Valkey password (kept in sync by reference). |
| `BACKUP_S3_BUCKET` | Valkey Backup | - | Railway Bucket that stores the backups. |
| `BACKUP_S3_REGION` | Valkey Backup | - | Bucket region. |
| `BACKUP_S3_ENDPOINT` | Valkey Backup | - | Bucket S3 endpoint. |
| `BACKUP_WAIT_SECONDS` | Valkey Backup | 300 | How long a run waits for Valkey to answer (and finish loading) before failing. |
| `VALKEY_SERVICE_ROLE` | Valkey Backup | backup | backup = take one snapshot, upload it, prune old runs, exit (Railway cron job). |
| `BACKUP_RETENTION_DAYS` | Valkey Backup | 14 | Delete complete runs older than this many days. |
| `BACKUP_TIMEOUT_SECONDS` | Valkey Backup | 3600 | Maximum time for the snapshot transfer. |
| `BACKUP_S3_ACCESS_KEY_ID` | Valkey Backup | - | Bucket access key. |
| `BACKUP_S3_FORCE_PATH_STYLE` | Valkey Backup | false | Keep false: Railway Buckets use virtual-hosted URLs. true only if the Credentials tab says path-style. |
| `BACKUP_S3_SECRET_ACCESS_KEY` | Valkey Backup | (secret) | Bucket secret key. |

## Configuration

- **TCP Proxies:** 6379
- **Volume:** `/data`

**Category:** Storage · **Tags:** valkey, redis, redis-alternative, cache, key-value · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/valkey-9-open-source-redis-alternative)
