# Deploy Immich on Railway

Immich photos with CPU ML, admin set at deploy, VectorChord Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/immich-3)

## About

Immich is a self-hosted photo and video library, an open-source alternative to Google Photos. The mobile apps back up your phone automatically, and the web app lets you browse a timeline, albums and a map. It also finds people by face and finds photos by describing them ("dog on the beach").

Immich runs as a server (web app, API and background jobs) plus a machine learning service for smart search, faces and text in photos. It needs PostgreSQL with the VectorChord vector extension, Redis-compatible job queues, and a volume large enough for your library, thumbnails and converted videos. On a fresh install, whoever opens the URL first becomes the admin, and Immich migrates the database on start, so versions should be pinned.

This template creates your admin account at deploy and runs Immich with CPU machine learning, Immich's Postgres image and Valkey on Railway's private network.

**Pro plan recommended:** your library lives on a volume, which is capped at 5 GB on Hobby. On Pro it starts at 50 GB and you can live-resize it up to 1 TB. Hobby works for a small trial library.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| immich-machine-learning | `ghcr.io/immich-app/immich-machine-learning:v3.3.6` | Database |
| Valkey | `valkey/valkey:9.2.1` | Database |
| immich-server | `ghcr.io/immich-app/immich-server:v3.3.6` | Web service |
| Postgres | `ghcr.io/immich-app/postgres:17-vectorchord0.4.3-pgvector0.8.1` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | immich-machine-learning | - | Same as IMMICH_PORT, used by the healthcheck |
| `IMMICH_HOST` | immich-machine-learning | :: | Listen on IPv4 and IPv6 so the server reaches it over the private network |
| `IMMICH_PORT` | immich-machine-learning | 3003 | Port the machine learning API listens on (private only) |
| `MACHINE_LEARNING_WORKERS` | immich-machine-learning | 1 | Worker processes. Each one loads its own copy of the models |
| `MACHINE_LEARNING_MODEL_TTL` | immich-machine-learning | 300 | Seconds a model stays in memory after its last use. Lower saves RAM, higher avoids reloads |
| `MACHINE_LEARNING_MODEL_ARENA` | immich-machine-learning | false | false returns memory to the system after models unload, keeping idle RAM low |
| `MACHINE_LEARNING_CACHE_FOLDER` | immich-machine-learning | /cache | Where models are downloaded, on the volume |
| `MACHINE_LEARNING_REQUEST_THREADS` | immich-machine-learning | 2 | Parallel requests. Raise it if you give this service more CPU |
| `VALKEY_PASSWORD` | Valkey | (secret) | Valkey password (generated) |
| `TZ` | immich-server | Etc/UTC | Timezone used for dates in photos without timezone information, e.g. Europe/Berlin |
| `PORT` | immich-server | 2283 | Port Railway routes the public domain to |
| `DB_URL` | immich-server | - | Postgres over the private network (auto-configured) |
| `ADMIN_NAME` | immich-server | Admin | Display name of the admin account |
| `REDIS_PORT` | immich-server | 6379 | Valkey port |
| `ADMIN_EMAIL` | immich-server | - | Email of the admin account, created on first start. You log in with it |
| `IMMICH_PORT` | immich-server | - | Port Immich listens on. Same as PORT |
| `ADMIN_PASSWORD` | immich-server | (secret) | Admin password (generated). Read it here after deploy. Applied only when the admin is created on first start |
| `REDIS_HOSTNAME` | immich-server | - | Valkey host on the private network (auto-configured) |
| `REDIS_PASSWORD` | immich-server | (secret) | Valkey password (auto-configured) |
| `IMMICH_SETUP_JS` | immich-server | const base='http://127.0.0.1:'+(process.env.IMMICH_PORT||2283); const sleep=ms=>new Promise(r=>setTimeout(r,ms)); (async()=>{ const e=process.env.ADMIN_EMAIL,p=process.env.ADMIN_PASSWORD; if(!e||!p){console.log('admin-setup: skipped: ADMIN_EMAIL or ADMIN_PASSWORD is empty');return} for(;;){try{const r=await fetch(base+'/api/server/ping');if(r.ok)break}catch(x){}await sleep(1000)} for(let i=0;i<20;i++){ let r; try{r=await fetch(base+'/api/auth/admin-sign-up',{method:'POST',headers:{'content-type':'application/json'},body:JSON.stringify({email:e,password:p,name:process.env.ADMIN_NAME||'Admin'})})}catch(x){await sleep(3000);continue} if(r.ok){console.log('admin-setup: admin '+e+' created');return} let m=await r.text();try{m=JSON.parse(m).message}catch(x){} if(r.status<500){console.log('admin-setup: skipped: '+m);return} await sleep(3000); } console.log('admin-setup: failed after retries'); })().catch(x=>console.log('admin-setup: error: '+x.message)); | Creates the admin account on first start so nobody else can claim the instance. Do not change |
| `IMMICH_MACHINE_LEARNING_URL` | immich-server | - | Machine learning service on the private network (auto-configured) |
| `POSTGRES_DB` | Postgres | immich | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated, letters and digits only as Immich requires) |
| `POSTGRES_INITDB_ARGS` | Postgres | --data-checksums | Turn on data checksums when the database is created, as Immich recommends |
| `POSTGRES_SHARED_BUFFERS` | Postgres | 128MB | Postgres memory cache. 128MB keeps idle RAM low. Raise it to Immich's default of 512MB for large libraries |

## Configuration

- **Healthcheck:** `/ping`
- **Volume:** `/cache`
- **Start command:** `/bin/sh -c "exec valkey-server --requirepass $VALKEY_PASSWORD --maxmemory-policy noeviction --save '' --appendonly no"`
- **Start command:** `/bin/bash -c "printenv IMMICH_SETUP_JS > /tmp/admin-setup.js; node /tmp/admin-setup.js & exec start.sh"`
- **Healthcheck:** `/api/server/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "exec /usr/local/bin/immich-docker-entrypoint.sh postgres -c config_file=/etc/postgresql/postgresql.conf -c shared_buffers=$POSTGRES_SHARED_BUFFERS"`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/immich-3)
