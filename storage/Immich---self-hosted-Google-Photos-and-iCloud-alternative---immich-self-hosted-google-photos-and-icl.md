# Deploy Immich - self-hosted Google Photos and iCloud alternative on Railway

Phone photo backup with AI search and face groups

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/immich-self-hosted-google-photos-and-icl)

## About

Immich backs up the photos and videos from your phone to your own server. You get apps for iPhone and Android, a web gallery, shared albums, a map, groups of faces, and search in plain words, like "dog on a beach". It is an open-source, self-hosted alternative to Google Photos and iCloud Photos, so your library stays in your own project.

To host Immich yourself, you normally need a home server that is always on, plus a database with vector search, a job queue and a machine learning server. This template sets up all four parts of the official Immich setup and connects them. You always get the latest Immich release, and it updates by itself. Only the Immich service has a public address. The other three stay on the private network, and the database and the queue have generated passwords.

This is a community template. The Immich team did not make it and does not support it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Machine Learning | `ghcr.io/immich-app/immich-machine-learning:release` | Database |
| Valkey | `valkey/valkey:latest` | Database |
| Postgres | `ghcr.io/immich-app/postgres:19-vectorchord1.5.0` | Database |
| Immich | `ghcr.io/immich-app/immich-server:release` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Machine Learning | 3003 | Port for the health check. Same as IMMICH_PORT. |
| `IMMICH_PORT` | Machine Learning | 3003 | Port of the AI server. Do not change. |
| `MACHINE_LEARNING_WORKERS` | Machine Learning | 1 | Number of AI processes. Each one needs its own memory, so keep 1. |
| `MACHINE_LEARNING_MODEL_TTL` | Machine Learning | 300 | Seconds until an unused AI model leaves the memory. A low number costs less. 0 keeps the models loaded: search is always fast, but the memory cost is much higher. |
| `VALKEY_PASSWORD` | Valkey | (secret) | Password of the job queue. Generated for each deploy. |
| `POSTGRES_DB` | Postgres | immich | Database name. Do not change it after the first start. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. Immich needs this admin user for its nightly database backup. |
| `DB_STORAGE_TYPE` | Postgres | SSD | Sets Postgres for fast disks. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Generated for each deploy. Do not change it after the first start. |
| `POSTGRES_INITDB_ARGS` | Postgres | --data-checksums | Finds damaged data in the database. From the official Immich setup. |
| `TZ` | Immich | Etc/UTC | Your time zone, for example Europe/Berlin or America/New_York. Immich uses it for photos that have no time zone, and for the nightly jobs. |
| `PORT` | Immich | 2283 | Port for the public URL and the health check. Same as IMMICH_PORT. |
| `DB_PORT` | Immich | 5432 | Port of the database. Do not change. |
| `REDIS_PORT` | Immich | 6379 | Port of the job queue. Do not change. |
| `DB_HOSTNAME` | Immich | - | Address of the database on the private network. Set by the template. |
| `DB_PASSWORD` | Immich | (secret) | Database password. Set by the template. |
| `DB_USERNAME` | Immich | (secret) | Database user. Set by the template. |
| `IMMICH_PORT` | Immich | 2283 | Port of the app. Do not change. |
| `REDIS_HOSTNAME` | Immich | - | Address of the job queue on the private network. Set by the template. |
| `REDIS_PASSWORD` | Immich | (secret) | Password of the job queue. Set by the template. |
| `DB_DATABASE_NAME` | Immich | - | Database name. Set by the template. |
| `IMMICH_TRUSTED_PROXIES` | Immich | 100.64.0.0/10,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,fc00::/7 | Lets Immich see the real address of a visitor and the HTTPS connection behind the Railway proxy. Do not change. |
| `IMMICH_CONFIG_MACHINE_LEARNING_URLS` | Immich | - | Address of the Machine Learning service. Set by the template. Immich shows this setting as locked on its settings page. |

## Configuration

- **Start command:** `tini -- /bin/sh -c '(while sleep 60; do find /cache -type f -size +1M | while read -r f; do dd if="$f" iflag=nocache count=0 status=none 2>/dev/null; done; done) & exec python -m immich_ml'`
- **Healthcheck:** `/ping`
- **Volume:** `/cache`
- **Start command:** `/bin/sh -c 'exec valkey-server --requirepass "$VALKEY_PASSWORD" --save "" --appendonly no --maxmemory-policy noeviction'`
- **Start command:** `/usr/local/bin/immich-docker-entrypoint.sh postgres -c config_file=/etc/postgresql/postgresql.conf -c max_wal_size=1GB -c wal_level=minimal -c max_wal_senders=0`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `tini -- /bin/bash -c 'until pg_isready -q -h "$DB_HOSTNAME" -p "$DB_PORT" -t 5; do echo "Waiting for Postgres"; sleep 2; done; until timeout 5 bash -c "</dev/tcp/$REDIS_HOSTNAME/$REDIS_PORT" 2>/dev/null; do echo "Waiting for Valkey"; sleep 2; done; (while sleep 300; do c=$(grep "^file " /sys/fs/cgroup/memory.stat | cut -d" " -f2); if [ "${c:-0}" -gt 300000000 ]; then perl -e "sub w{my \$d=shift;opendir(my \$h,\$d)||return;for(readdir \$h){next if /^\.\.?\$/;my \$p=\$d.q(/).\$_;next if -l \$p;if(-d _){w(\$p)}elsif(open(my \$f,q(<),\$p)){syscall(221,fileno(\$f),0,0,4)}}}w(q(/data))" 2>/dev/null; fi; done) & exec start.sh'`
- **Healthcheck:** `/api/server/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/immich-self-hosted-google-photos-and-icl)
