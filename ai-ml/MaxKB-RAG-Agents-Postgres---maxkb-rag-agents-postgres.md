# Deploy MaxKB RAG Agents + Postgres on Railway

MaxKB RAG and agent platform with pgvector Postgres and Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/maxkb-rag-agents-postgres)

## About

MaxKB is an open source platform for building enterprise knowledge base assistants and AI agents. Upload documents or crawl websites into a knowledge base, and MaxKB splits, embeds and indexes them for retrieval augmented generation (RAG). Build chat assistants and multi step agent workflows with a visual editor, call tools and MCP servers, and connect any major LLM: OpenAI, Anthropic, DeepSeek, Qwen, Gemini, Ollama and more.

The upstream image bundles PostgreSQL and Redis inside one container. This template runs them as separate Railway services instead, which the image supports natively: when `MAXKB_DB_HOST` and `MAXKB_REDIS_HOST` point elsewhere, the bundled servers stay off. You get three services: MaxKB (`1panel/maxkb:v2.10.8-lts`) on a public domain, PostgreSQL 17 with pgvector (vectors, data and uploaded files), and Redis (cache, login sessions, task queue). Each has its own volume.

The admin account is protected from the first boot. Upstream ships a public default password (`MaxKB@123..`); this template generates a random initial password in `MAXKB_DEFAULT_PASSWORD` instead, so a fresh deploy cannot be claimed by someone who finds the URL first. The start command waits for Postgres, enables the `vector` extension, and starts MaxKB without the upstream 180 second boot deadline that kills slow first boots.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:7.4.6-alpine` | Database |
| Postgres | `pgvector/pgvector:0.8.1-pg17` | Database |
| MaxKB | `1panel/maxkb:v2.10.8-lts` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_URL` | Redis | - | Private-network connection string (for other services; MaxKB uses the MAXKB_REDIS_* variables). |
| `REDIS_PASSWORD` | Redis | (secret) | Generated password, passed to redis-server --requirepass by the start command. |
| `POSTGRES_DB` | Postgres | maxkb | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser (MaxKB creates the vector extension on boot). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients and pg_dump backups, which must include large objects: MaxKB stores uploaded files there). |
| `DATABASE_PRIVATE_URL` | Postgres | - | Same as DATABASE_URL. |
| `PORT` | MaxKB | 8080 | MaxKB listen port. Gunicorn binds 0.0.0.0:8080 (MAXKB_HTTP_LISTEN_PORT default). Railway's healthcheck probes $PORT, so keep it 8080. |
| `MAXKB_DB_HOST` | MaxKB | - | Postgres host on the private network. Any value other than 127.0.0.1 turns off the PostgreSQL server bundled in the image. |
| `MAXKB_DB_NAME` | MaxKB | - | Database name. The start command creates the pgvector extension in it before migrations run. |
| `MAXKB_DB_PORT` | MaxKB | 5432 | Postgres port. |
| `MAXKB_DB_USER` | MaxKB | (secret) | Database user (superuser, needed for CREATE EXTENSION vector). |
| `MAXKB_REDIS_DB` | MaxKB | 0 | Redis database index. |
| `MAXKB_TIME_ZONE` | MaxKB | UTC | Django time zone (upstream default Asia/Shanghai). |
| `MAXKB_REDIS_HOST` | MaxKB | - | Redis host on the private network. Any value other than 127.0.0.1 turns off the Redis server bundled in the image. |
| `MAXKB_REDIS_PORT` | MaxKB | 6379 | Redis port. |
| `MAXKB_SECRET_KEY` | MaxKB | (secret) | Django SECRET_KEY used to sign login tokens and file links. Keep it stable so sessions survive restarts (unset, MaxKB generates a new one on every boot). |
| `MAXKB_CORE_WORKER` | MaxKB | 1 | Gunicorn web workers (200 threads each). Upstream picks 3 on hosts with more than 6 CPUs, which Railway reports; 1 keeps memory down. Raise to 2 or 3 on Pro. |
| `MAXKB_DB_PASSWORD` | MaxKB | (secret) | Database password. |
| `MAXKB_REDIS_PASSWORD` | MaxKB | (secret) | Redis password (cache, login tokens, Celery broker). |
| `MAXKB_DB_MAX_OVERFLOW` | MaxKB | 40 | Extra pooled connections per MaxKB process on top of the pool of 20. Keep (20 + this) x processes below the Postgres max_connections of 400. |
| `MAXKB_DEFAULT_PASSWORD` | MaxKB | (secret) | Initial password of the built-in admin account (username: admin). Read once by the first database migration, so it replaces the public upstream default MaxKB@123.. Changing this variable later does NOT change the stored password: change it in the UI instead. |
| `MAXKB_SANDBOX_PYTHON_BANNED_HOSTS` | MaxKB | 127.0.0.0/8,localhost,host.docker.internal,172.17.0.0/16,maxkb,pgsql,redis,postgres,172.31.250.192/26,0.0.0.0/32,::/0,10.0.0.0/8,100.64.0.0/10,172.16.0.0/12,192.168.0.0/16,169.254.0.0/16,.*[.]railway[.]internal | Addresses the tool code sandbox may not reach. Upstream default plus Railway private networking (*.railway.internal, CGNAT and RFC1918 ranges) so user tool code cannot talk to Postgres or Redis directly. Entries are CIDRs or host regexes. |

## Configuration

- **Start command:** `sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data --bind :: 0.0.0.0'`
- **Volume:** `/data`
- **Start command:** `docker-entrypoint.sh postgres -c "listen_addresses=*" -c max_connections=400 -c jit=off`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `bash -c 'i=0; until PGPASSWORD="$MAXKB_DB_PASSWORD" psql -h "$MAXKB_DB_HOST" -p "$MAXKB_DB_PORT" -U "$MAXKB_DB_USER" -d "$MAXKB_DB_NAME" -v ON_ERROR_STOP=1 -qc "CREATE EXTENSION IF NOT EXISTS vector"; do i=$((i+1)); if [ "$i" -ge 60 ]; then echo "maxkb: Postgres not reachable after 5 minutes"; exit 1; fi; echo "maxkb: waiting for Postgres ($i/60)"; sleep 5; done; echo "maxkb: pgvector ready, starting MaxKB"; exec /usr/bin/start-maxkb.sh'`
- **Healthcheck:** `/admin/api/profile`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/maxkb`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/maxkb-rag-agents-postgres)
