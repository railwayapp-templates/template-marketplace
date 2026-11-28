# Deploy Dify on Railway

Dify 1.19: LLM app platform with visual workflows, agents and RAG

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dify-119)

## About

Dify is an open-source platform for building LLM applications: visual workflows, agents, RAG pipelines over your own documents, and a prompt IDE, with every app publishable as a chat interface or an API endpoint. This template runs Dify 1.19.0 as a full ten-service stack, configured for the things that break when you move Dify's `docker-compose.yaml` onto Railway unchanged.

Dify is not a single container. It is a web console, an API, Celery workers, a code sandbox, a plugin runtime, a database, a cache, and a gateway that routes between them. Running it properly means running all of that, and three of Dify's compose assumptions do not survive the move to Railway.

**Shared file storage.** Dify's compose mounts one storage directory into both the API and the worker. A Railway volume attaches to exactly one service, so a volume-based setup leaves the worker unable to read the files the API saved — document indexing hangs with no obvious error. Worse, with the default key provider Dify writes each workspace's RSA **private key** into that same storage and uses it to encrypt your saved model-provider credentials. On an ephemeral filesystem, a redeploy throws that key away and your stored API keys become permanently undecryptable. This template puts application storage in a **Railway bucket**, so the API, worker and scheduler share one object store and the keys outlive a redeploy.

**IPv6.** Railway's private network is IPv6-only. Gunicorn and Next.js both bind `0.0.0.0` by default, so the services come up green and are unreachable from the gateway. The API binds `[::]` and the web service sets `HOSTNAME=::`.

**Gateway DNS.** A service gets a new private address on every redeploy, and nginx resolves `proxy_pass` hostnames once at startup. The gateway here resolves through Railway's internal DNS on a one-second TTL with the upstream in a variable, so it keeps working after the API restarts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nginx | [Amritasha/dify-railway](https://github.com/Amritasha/dify-railway) (root: /nginx) | Web service |
| worker-beat | [Amritasha/dify-railway](https://github.com/Amritasha/dify-railway) (root: /worker-beat) | Worker |
| sandbox | [Amritasha/dify-railway](https://github.com/Amritasha/dify-railway) (root: /sandbox) | Worker |
| web | [Amritasha/dify-railway](https://github.com/Amritasha/dify-railway) (root: /web) | Worker |
| worker | [Amritasha/dify-railway](https://github.com/Amritasha/dify-railway) (root: /worker) | Worker |
| redis | `redis:7-alpine` | Database |
| plugin-daemon | [Amritasha/dify-railway](https://github.com/Amritasha/dify-railway) (root: /plugin-daemon) | Database |
| postgres-pgvector | [Amritasha/dify-railway](https://github.com/Amritasha/dify-railway) (root: /postgres) | Database |
| api | [Amritasha/dify-railway](https://github.com/Amritasha/dify-railway) (root: /api) | Worker |
| ssrf-proxy | [Amritasha/dify-railway](https://github.com/Amritasha/dify-railway) (root: /ssrf-proxy) | Worker |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PROXY_READ_TIMEOUT` | nginx | 3600 |
| `CLIENT_MAX_BODY_SIZE` | nginx | 100M |
| `MODE` | worker-beat | beat |
| `DB_PORT` | worker-beat | 5432 |
| `REDIS_DB` | worker-beat | 0 |
| `LOG_LEVEL` | worker-beat | INFO |
| `REDIS_PORT` | worker-beat | 6379 |
| `SECRET_KEY` | worker-beat | (secret) |
| `DB_DATABASE` | worker-beat | dify |
| `DB_PASSWORD` | worker-beat | (secret) |
| `DB_USERNAME` | worker-beat | (secret) |
| `STORAGE_TYPE` | worker-beat | s3 |
| `VECTOR_STORE` | worker-beat | pgvector |
| `PGVECTOR_PORT` | worker-beat | 5432 |
| `PGVECTOR_USER` | worker-beat | (secret) |
| `S3_SECRET_KEY` | worker-beat | (secret) |
| `REDIS_PASSWORD` | worker-beat | (secret) |
| `S3_ADDRESS_STYLE` | worker-beat | virtual |
| `DIFY_BIND_ADDRESS` | worker-beat | [::] |
| `MIGRATION_ENABLED` | worker-beat | false |
| `PGVECTOR_DATABASE` | worker-beat | dify |
| `PGVECTOR_PASSWORD` | worker-beat | (secret) |
| `CODE_EXECUTION_API_KEY` | worker-beat | (secret) |
| `INNER_API_KEY_FOR_PLUGIN` | worker-beat | (secret) |
| `API_KEY` | sandbox | (secret) |
| `GIN_MODE` | sandbox | release |
| `SANDBOX_PORT` | sandbox | 8194 |
| `ENABLE_NETWORK` | sandbox | true |
| `WORKER_TIMEOUT` | sandbox | 15 |
| `PORT` | web | 3000 |
| `HOSTNAME` | web | :: |
| `MARKETPLACE_URL` | web | https://marketplace.dify.ai |
| `MARKETPLACE_API_URL` | web | https://marketplace.dify.ai |
| `NEXT_TELEMETRY_DISABLED` | web | 1 |
| `MODE` | worker | worker |
| `DB_PORT` | worker | 5432 |
| `REDIS_DB` | worker | 0 |
| `LOG_LEVEL` | worker | INFO |
| `REDIS_PORT` | worker | 6379 |
| `SECRET_KEY` | worker | (secret) |
| `DB_DATABASE` | worker | dify |
| `DB_PASSWORD` | worker | (secret) |
| `DB_USERNAME` | worker | (secret) |
| `STORAGE_TYPE` | worker | s3 |
| `VECTOR_STORE` | worker | pgvector |
| `PGVECTOR_PORT` | worker | 5432 |
| `PGVECTOR_USER` | worker | (secret) |
| `S3_SECRET_KEY` | worker | (secret) |
| `REDIS_PASSWORD` | worker | (secret) |
| `S3_ADDRESS_STYLE` | worker | virtual |
| `DIFY_BIND_ADDRESS` | worker | [::] |
| `MIGRATION_ENABLED` | worker | false |
| `PGVECTOR_DATABASE` | worker | dify |
| `PGVECTOR_PASSWORD` | worker | (secret) |
| `CODE_EXECUTION_API_KEY` | worker | (secret) |
| `INNER_API_KEY_FOR_PLUGIN` | worker | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `DB_PORT` | plugin-daemon | 5432 |
| `GIN_MODE` | plugin-daemon | release |
| `REDIS_PORT` | plugin-daemon | 6379 |
| `DB_DATABASE` | plugin-daemon | dify_plugin |
| `DB_PASSWORD` | plugin-daemon | (secret) |
| `DB_SSL_MODE` | plugin-daemon | disable |
| `DB_USERNAME` | plugin-daemon | (secret) |
| `SERVER_PORT` | plugin-daemon | 5002 |
| `REDIS_PASSWORD` | plugin-daemon | (secret) |
| `DIFY_INNER_API_KEY` | plugin-daemon | (secret) |
| `MARKETPLACE_API_URL` | plugin-daemon | https://marketplace.dify.ai |
| `MARKETPLACE_ENABLED` | plugin-daemon | true |
| `PLUGIN_STORAGE_TYPE` | plugin-daemon | local |
| `PLUGIN_WORKING_PATH` | plugin-daemon | /app/storage/cwd |
| `PLUGIN_INSTALLED_PATH` | plugin-daemon | plugin |
| `PLUGIN_MEDIA_CACHE_PATH` | plugin-daemon | assets |
| `PYTHON_ENV_INIT_TIMEOUT` | plugin-daemon | 120 |
| `FORCE_VERIFYING_SIGNATURE` | plugin-daemon | true |
| `PLUGIN_PACKAGE_CACHE_PATH` | plugin-daemon | plugin_packages |
| `PLUGIN_STORAGE_LOCAL_ROOT` | plugin-daemon | /app/storage |
| `PLUGIN_MAX_EXECUTION_TIMEOUT` | plugin-daemon | 600 |
| `PLUGIN_REMOTE_INSTALLING_HOST` | plugin-daemon | 0.0.0.0 |
| `PLUGIN_REMOTE_INSTALLING_PORT` | plugin-daemon | 5003 |
| `POSTGRES_DB` | postgres-pgvector | dify |
| `POSTGRES_USER` | postgres-pgvector | (secret) |
| `PLUGIN_DB_NAME` | postgres-pgvector | dify_plugin |
| `POSTGRES_PASSWORD` | postgres-pgvector | (secret) |
| `MODE` | api | api |
| `DB_HOST` | api | postgres-pgvector.railway.internal |
| `DB_PORT` | api | 5432 |
| `REDIS_DB` | api | 0 |
| `FILES_URL` | api | https://nginx-production-cc8f.up.railway.app |
| `LOG_LEVEL` | api | INFO |
| `REDIS_HOST` | api | redis.railway.internal |
| `REDIS_PORT` | api | 6379 |
| `SECRET_KEY` | api | (secret) |
| `APP_API_URL` | api | https://nginx-production-cc8f.up.railway.app |
| `APP_WEB_URL` | api | https://nginx-production-cc8f.up.railway.app |
| `DB_DATABASE` | api | dify |
| `DB_PASSWORD` | api | (secret) |
| `DB_USERNAME` | api | (secret) |
| `STORAGE_TYPE` | api | s3 |
| `VECTOR_STORE` | api | pgvector |
| `PGVECTOR_HOST` | api | postgres-pgvector.railway.internal |
| `PGVECTOR_PORT` | api | 5432 |
| `PGVECTOR_USER` | api | (secret) |
| `S3_SECRET_KEY` | api | (secret) |
| `REDIS_PASSWORD` | api | (secret) |
| `CONSOLE_API_URL` | api | https://nginx-production-cc8f.up.railway.app |
| `CONSOLE_WEB_URL` | api | https://nginx-production-cc8f.up.railway.app |
| `SERVICE_API_URL` | api | https://nginx-production-cc8f.up.railway.app |
| `S3_ADDRESS_STYLE` | api | virtual |
| `DIFY_BIND_ADDRESS` | api | [::] |
| `MIGRATION_ENABLED` | api | true |
| `PGVECTOR_DATABASE` | api | dify |
| `PGVECTOR_PASSWORD` | api | (secret) |
| `PLUGIN_DAEMON_URL` | api | http://plugin-daemon.railway.internal:5002 |
| `SSRF_PROXY_HTTP_URL` | api | http://ssrf-proxy.railway.internal:3128 |
| `SSRF_PROXY_HTTPS_URL` | api | http://ssrf-proxy.railway.internal:3128 |
| `CODE_EXECUTION_API_KEY` | api | (secret) |
| `CODE_EXECUTION_ENDPOINT` | api | http://sandbox.railway.internal:8194 |
| `INNER_API_KEY_FOR_PLUGIN` | api | (secret) |
| `PORT` | ssrf-proxy | 3128 |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'exec redis-server --requirepass "$REDIS_PASSWORD" --bind :: 0.0.0.0 --appendonly yes'`
- **Volume:** `/data`
- **Volume:** `/app/storage`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/dify-119)
