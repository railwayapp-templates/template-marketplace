# Deploy Nvidia Auto Ontology v1 Semantic Layer for AI Agents on Railway

Semantic layer and NL-to-SQL for AI agents: MCP server, API and web UI.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/auto-ontology-v1-semantic-layer-for-ai-a)

## About

Auto Ontology is NVIDIA's open-source (Apache-2.0) semantic layer for AI agents: it builds an ontology over your relational databases and answers natural-language questions as SQL. This community template runs release 1.1.0 from NVIDIA's published images with the web UI, the authenticated API, the MCP server and a sample database, so the first question works after deploy.

Upstream ships a Docker Compose file and a Helm chart; running it yourself means a pgvector Postgres, a FastAPI backend that must never be public, an ingestion worker, two migration jobs, a Next.js front end with Better Auth, and an MCP server whose OAuth settings must match the web app's public URL. This template wires all of that on Railway's private network. Migrations run before each deploy, the admin account is created from generated variables, sign-up stays closed, and only the web app and the MCP server get public domains. You provide one value: an NVIDIA API key. A read-only Chinook database is registered as a sample connection, ingested and compiled on first boot.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Backend | [baranberkay96/auto-ontology-railway](https://github.com/baranberkay96/auto-ontology-railway) (branch: main) (root: /services/backend) | Worker |
| Ingestion | [baranberkay96/auto-ontology-railway](https://github.com/baranberkay96/auto-ontology-railway) (branch: main) (root: /services/ingestion) | Worker |
| Sample Data | [baranberkay96/auto-ontology-railway](https://github.com/baranberkay96/auto-ontology-railway) (branch: main) (root: /services/sample-data) | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| MCP Server | [baranberkay96/auto-ontology-railway](https://github.com/baranberkay96/auto-ontology-railway) (branch: main) (root: /services/mcp) | Web service |
| Frontend | [baranberkay96/auto-ontology-railway](https://github.com/baranberkay96/auto-ontology-railway) (branch: main) (root: /services/frontend) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Backend | 3001 | Port Railway health-checks (the API server always listens on 0.0.0.0:3001). Never add a public domain: this service trusts the x-auto-ontology-user-id header from the Frontend. |
| `APP_VERSION` | Backend | 1.1.0 | Version shown in logs (matches the pinned image). |
| `EMBED_MODEL` | Backend | nvidia/nemotron-3-embed-1b | Embedding model (upstream default; the vector table is created for 2048 dimensions). |
| `RERANK_MODEL` | Backend | nvidia/llama-nemotron-rerank-vl-1b-v2 | Reranking model (upstream default). |
| `POSTGRES_HOST` | Backend | - | Postgres private host (pgvector database for the catalog, auth tables and embeddings). |
| `POSTGRES_PORT` | Backend | - | Postgres port. |
| `POSTGRES_USER` | Backend | (secret) | Postgres user. |
| `EMBED_ENDPOINT` | Backend | https://integrate.api.nvidia.com/v1 | Embedding endpoint (NVIDIA NIM API). Ingest and query must use the same model; changing it needs a re-ingest. |
| `OMP_NUM_THREADS` | Backend | 4 | Caps native thread pools (numpy, onnxruntime) to the service's CPU share instead of the host's core count. |
| `REASONING_MODEL` | Backend | nvidia/nemotron-3-ultra-550b-a55b | Main chat / NL-to-SQL model (upstream default). |
| `RERANK_ENDPOINT` | Backend | https://ai.api.nvidia.com/v1/retrieval/nvidia/llama-nemotron-rerank-vl-1b-v2/reranking | Reranking endpoint (NVIDIA NIM reranking API). |
| `LLM_MAX_INFLIGHT` | Backend | 6 | Max concurrent model requests per process (0 = unbounded). 6 stays under the hosted endpoint's per-key concurrency; lower it if you see HTTP 429/503. |
| `POSTGRES_DATABASE` | Backend | - | Database holding the public (Alembic), frontend (Prisma) and vdb (pgvector) schemas. |
| `POSTGRES_PASSWORD` | Backend | (secret) | Postgres password. |
| `CONNECTION_STRINGS` | Backend | - | Optional. Comma-separated source database URLs (postgresql://user:pass@host:5432/db, snowflake://..., ...). When set, connections come only from here and the Connections settings page is hidden. Leave empty to manage connections in the UI. |
| `REASONING_ENDPOINT` | Backend | https://integrate.api.nvidia.com/v1 | Main chat / NL-to-SQL model endpoint. Any OpenAI-compatible chat endpoint works; set REASONING_API_KEY for another provider. |
| `AUTO_ONTOLOGY_IMAGE` | Backend | nvcr.io/nvidia/auto-ontology:1.1.0@sha256:d6d50ee5fb3617dce218ea9706e737c181e3eb6afcaf15cd954364a341aef57b | NVIDIA's the backend + ingestion image this service's Docker build starts FROM (Railway passes it as a build argument). Upgrade all Auto Ontology services together. |
| `NON_REASONING_MODEL` | Backend | nvidia/nemotron-3-ultra-550b-a55b | Lighter model (upstream default). |
| `DEFAULT_MODELS_MODEL` | Backend | nvidia/nemotron-3-ultra-550b-a55b | Shared default model for any model field left unset (upstream default). |
| `LLM_INVOKE_TIMEOUT_S` | Backend | 120 | Timeout per model call, in seconds. |
| `INGESTION_SERVICE_URL` | Backend | - | Ingestion service on the private network (ingest and semantic compilation triggers). |
| `DEFAULT_MODELS_API_KEY` | Backend | (secret) | Required. NVIDIA API key (nvapi-...), free from build.nvidia.com; used by every model below unless REASONING_API_KEY, NON_REASONING_API_KEY, EMBED_API_KEY or RERANK_API_KEY is set. Hosted endpoints are governed by NVIDIA's API trial terms. |
| `NON_REASONING_ENDPOINT` | Backend | https://integrate.api.nvidia.com/v1 | Lighter model endpoint (entity extraction). OpenAI-compatible; set NON_REASONING_API_KEY for another provider. |
| `DEFAULT_MODELS_ENDPOINT` | Backend | https://integrate.api.nvidia.com/v1 | Shared default endpoint (OpenAI-compatible) for any model field left unset. |
| `PORT` | Ingestion | 3002 | Port Railway health-checks. |
| `APP_VERSION` | Ingestion | 1.1.0 | Version shown in logs (matches the pinned image). |
| `EMBED_MODEL` | Ingestion | - | Same as EMBED_MODEL on Backend (change it there). |
| `RERANK_MODEL` | Ingestion | - | Same as RERANK_MODEL on Backend (change it there). |
| `POSTGRES_HOST` | Ingestion | - | Postgres private host (pgvector database for the catalog, auth tables and embeddings). |
| `POSTGRES_PORT` | Ingestion | - | Postgres port. |
| `POSTGRES_USER` | Ingestion | (secret) | Postgres user. |
| `EMBED_ENDPOINT` | Ingestion | - | Same as EMBED_ENDPOINT on Backend (change it there). |
| `INGESTION_PORT` | Ingestion | 3002 | Port the ingestion service listens on (0.0.0.0, private network only). |
| `OMP_NUM_THREADS` | Ingestion | 4 | Caps native thread pools (numpy, onnxruntime) to the service's CPU share instead of the host's core count. |
| `REASONING_MODEL` | Ingestion | - | Same as REASONING_MODEL on Backend (change it there). |
| `RERANK_ENDPOINT` | Ingestion | - | Same as RERANK_ENDPOINT on Backend (change it there). |
| `LLM_MAX_INFLIGHT` | Ingestion | - | Same as LLM_MAX_INFLIGHT on Backend. |
| `POSTGRES_DATABASE` | Ingestion | - | Database holding the public (Alembic), frontend (Prisma) and vdb (pgvector) schemas. |
| `POSTGRES_PASSWORD` | Ingestion | (secret) | Postgres password. |
| `CONNECTION_STRINGS` | Ingestion | - | Same as CONNECTION_STRINGS on Backend (change it there). |
| `REASONING_ENDPOINT` | Ingestion | - | Same as REASONING_ENDPOINT on Backend (change it there). |
| `AUTO_ONTOLOGY_IMAGE` | Ingestion | - | Base image for this service's Docker build (Railway passes it as a build argument). Must match the Backend service's image. |
| `NON_REASONING_MODEL` | Ingestion | - | Same as NON_REASONING_MODEL on Backend (change it there). |
| `PII_LLM_MAX_WORKERS` | Ingestion | 6 | Concurrent model calls for PII classification, when enabled in Settings (upstream default 6). |
| `DEFAULT_MODELS_MODEL` | Ingestion | - | Same as DEFAULT_MODELS_MODEL on Backend (change it there). |
| `LLM_INVOKE_TIMEOUT_S` | Ingestion | - | Same as LLM_INVOKE_TIMEOUT_S on Backend. |
| `DEFAULT_MODELS_API_KEY` | Ingestion | (secret) | Same as DEFAULT_MODELS_API_KEY on Backend (change it there). |
| `NON_REASONING_ENDPOINT` | Ingestion | - | Same as NON_REASONING_ENDPOINT on Backend (change it there). |
| `DEFAULT_MODELS_ENDPOINT` | Ingestion | - | Same as DEFAULT_MODELS_ENDPOINT on Backend (change it there). |
| `TEMPLATE_SAMPLE_DB_HOST` | Ingestion | - | Sample Data private host. |
| `TEMPLATE_SAMPLE_DB_NAME` | Ingestion | - | Sample database name (chinook). |
| `TEMPLATE_SAMPLE_DB_PORT` | Ingestion | - | Sample Data port. |
| `TEMPLATE_SAMPLE_DB_USER` | Ingestion | (secret) | Read-only login for the sample database. |
| `SEMANTIC_LLM_MAX_INFLIGHT` | Ingestion | 6 | Concurrent model calls during semantic compilation (upstream default 6). Lower it on rate-limited keys. |
| `TEMPLATE_SAMPLE_CONNECTION` | Ingestion | true | On the first boot of a fresh catalog, register the Chinook database on Sample Data as a normal connection (removable in Settings -> Connections). Runs once; false skips it. |
| `TEMPLATE_SAMPLE_DB_PASSWORD` | Ingestion | (secret) | Password of that login. |
| `TEMPLATE_SAMPLE_WAIT_SECONDS` | Ingestion | 300 | Max seconds the first boot waits for Sample Data to accept connections. |
| `TEMPLATE_STARTUP_WAIT_SECONDS` | Ingestion | 900 | Max seconds the start wrapper waits for the Backend migration (and the first-boot steps) before giving up; keep it below the healthcheck timeout. |
| `TEMPLATE_ENABLE_SEMANTIC_COMPILATION` | Ingestion | true | On the first boot, switch Settings -> Semantic Compilation on (only if never set), so questions work without manual steps. It re-runs every 24 h over every connected database and uses model calls; turn it off in the UI anytime. |
| `POSTGRES_DB` | Sample Data | chinook | Database created on first boot and filled with the Chinook sample (do not change after the first deploy). |
| `DATABASE_URL` | Sample Data | - | Superuser connection string (private network). |
| `POSTGRES_USER` | Sample Data | (secret) | Superuser created on first boot. |
| `POSTGRES_PASSWORD` | Sample Data | (secret) | Superuser password, generated at deploy. |
| `SAMPLE_DATABASE_URL` | Sample Data | - | Read-only connection string for the sample (private network). |
| `SAMPLE_DB_READER_USER` | Sample Data | (secret) | Read-only login created on first boot for Auto Ontology (SELECT on Chinook only). |
| `SAMPLE_DB_READER_PASSWORD` | Sample Data | (secret) | Password of that login, generated at deploy; applied on first boot only. |
| `SAMPLE_DB_READER_STATEMENT_TIMEOUT` | Sample Data | 120s | statement_timeout of the read-only login (protects the demo from runaway SQL). |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot; the vector and pg_stat_statements extensions are created in it. |
| `DATABASE_URL` | Postgres | - | Private connection string (Railway convention). |
| `PG_CPU_LIMIT` | Postgres | auto | CPUs the tuning plans for. auto = the container CPU quota capped at 8. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot. |
| `PGVECTOR_TUNING` | Postgres | auto | auto = size memory and parallelism from the container limits at every boot; off = Postgres defaults. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated at deploy (letters only: the app builds URLs from it without escaping). Changing it later needs ALTER USER too. |
| `PG_MEMORY_LIMIT_MB` | Postgres | auto | RAM the tuning plans for. auto = the container limit capped at 8192 MB. |
| `PORT` | MCP Server | 3003 | Port Railway health-checks (MCP endpoint is /mcp). |
| `AUTO_ONTOLOGY_API_URL` | MCP Server | - | Public Auto Ontology web app: the OAuth authorization server MCP clients sign in with, and the API every tool call goes through as the signed-in user. |
| `AUTO_ONTOLOGY_MCP_HOST` | MCP Server | 0.0.0.0 | Bind address of the MCP server. |
| `AUTO_ONTOLOGY_MCP_PORT` | MCP Server | 3003 | Port of the MCP server (public domain target). |
| `AUTO_ONTOLOGY_MCP_IMAGE` | MCP Server | nvcr.io/nvidia/auto-ontology-mcp:1.1.0@sha256:3b8f9e5703c99d6521a572f1c777c0723e0f377dfcd7d08df6ff03475cfcaa26 | NVIDIA's the MCP server image this service's Docker build starts FROM (Railway passes it as a build argument). Upgrade all Auto Ontology services together. |
| `AUTO_ONTOLOGY_MCP_TIMEOUT_S` | MCP Server | 30 | Timeout for catalog and glossary API calls, in seconds. |
| `AUTO_ONTOLOGY_MCP_PUBLIC_URL` | MCP Server | - | This server's public origin (set on Frontend, so both always agree). |
| `AUTO_ONTOLOGY_MCP_CHAT_TIMEOUT_S` | MCP Server | 900 | Timeout for one ask_question run (many model calls), in seconds. |
| `PORT` | Frontend | 3000 | Port the Next.js server listens on (public domain target, healthcheck). |
| `APP_URL` | Frontend | - | Public origin of the web app, required by Better Auth (sessions, CSRF, OAuth issuer, SSO callback). Change it when you add a custom domain. |
| `HOSTNAME` | Frontend | 0.0.0.0 | Bind address of the Next.js server. |
| `APP_VERSION` | Frontend | 1.1.0 | Version shown in the UI footer and logs. |
| `AUTH_SECRET` | Frontend | (secret) | Better Auth signing secret, generated at deploy. Changing it signs everyone out. |
| `POSTGRES_HOST` | Frontend | - | Postgres private host (pgvector database for the catalog, auth tables and embeddings). |
| `POSTGRES_PORT` | Frontend | - | Postgres port. |
| `POSTGRES_USER` | Frontend | (secret) | Postgres user. |
| `PYTHON_API_URL` | Frontend | - | Backend API on the private network (read at runtime by the route handlers). |
| `POSTGRES_DATABASE` | Frontend | - | Database holding the public (Alembic), frontend (Prisma) and vdb (pgvector) schemas. |
| `POSTGRES_PASSWORD` | Frontend | (secret) | Postgres password. |
| `NEXT_TELEMETRY_DISABLED` | Frontend | 1 | No Next.js telemetry. |
| `AUTO_ONTOLOGY_ADMIN_EMAIL` | Frontend | admin@example.com | Login email of the bootstrap admin, created (or reset) on every start. Change it to yours. |
| `AUTO_ONTOLOGY_ADMIN_PASSWORD` | Frontend | (secret) | Password of the bootstrap admin, generated at deploy and re-applied on every start (change it here and redeploy to rotate). |
| `AUTO_ONTOLOGY_FRONTEND_IMAGE` | Frontend | nvcr.io/nvidia/auto-ontology-frontend:1.1.0@sha256:c45cbd9a15169d159a5752ab054595773324393af9aac23acef9221fbe716b97 | NVIDIA's the web app image this service's Docker build starts FROM (Railway passes it as a build argument). Upgrade all Auto Ontology services together. |
| `AUTO_ONTOLOGY_MCP_PUBLIC_URL` | Frontend | - | Public origin of the MCP server (without /mcp); OAuth tokens for MCP clients are bound to it. The MCP Server service references this value. |

## Configuration

- **Healthcheck:** `/api/health`
- **Healthcheck:** `/health`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/usr/bin/tini -g -- /bin/bash -c 'set -e; D="${PGDATA%/}"; F="$D/pgvector-tuning.conf"; C="$D/postgresql.conf"; I=/docker-entrypoint-initdb.d; X=/tmp/pgvector-tuning.conf; echo "CREATE EXTENSION IF NOT EXISTS vector; CREATE EXTENSION IF NOT EXISTS pg_stat_statements;" > $I/zz-pgvector-extensions.sql; k() { v=$1; if [ $v -lt $2 ]; then v=$2; fi; if [ $v -gt $3 ]; then v=$3; fi; echo $v; }; n() { case "$1" in ""|*[!0-9]*) echo $2 ;; *) echo $1 ;; esac; }; w() { echo "$1 = $2" >> $X; }; if [ "${PGVECTOR_TUNING:-auto}" = off ]; then rm -f $F $I/zz-pgvector-conf.sh; echo "pgvector-tune: PGVECTOR_TUNING=off, Postgres defaults apply"; else H=$(( $(n "$(grep -m 1 MemTotal /proc/meminfo | tr -s " " | cut -d " " -f 2)" 1048576) / 1024 )); M=$(( $(n "$(cat /sys/fs/cgroup/memory.max 2>/dev/null)" $((H * 1048576))) / 1048576 )); if [ $M -gt $H ]; then M=$H; fi; B=$(k $(n "$PG_MEMORY_LIMIT_MB" $(k $M 256 8192)) 256 4194304); N=$(nproc); read -r Q P 2>/dev/null < /sys/fs/cgroup/cpu.max || Q=max; case "$Q" in ""|*[!0-9]*) ;; *) N=$(k $(( (Q + P - 1) / P )) 1 $N) ;; esac; N=$(k $(n "$PG_CPU_LIMIT" $(k $N 1 8)) 1 256); S=$(( $(n "$(df -Pk /dev/shm 2>/dev/null | tail -n 1 | tr -s " " | cut -d " " -f 2)" 65536) / 1024 )); SB=$(k $((B / 4)) 128 1048576); MW=$(k $((B / 4)) 64 2048); PM=$(k $((N - 1)) 0 4); PW=$(k $N 2 256); PG=$(k $((N / 2)) 0 2); FIT=$((S * 3 / 4)); if [ $FIT -lt 128 ]; then PM=0; fi; if [ $PM -gt 0 ]; then MW=$(k $MW 64 $FIT); fi; if [ $S -lt 256 ]; then PG=0; fi; echo "# pgvector template: rewritten at every boot from budget ${B}MB (container ${M}MB), ${N} cpus, /dev/shm ${S}MB; ALTER SYSTEM overrides it" > $X; w shared_buffers ${SB}MB; w effective_cache_size $((B * 3 / 4))MB; w maintenance_work_mem ${MW}MB; w autovacuum_work_mem $(k $((B / 16)) 64 $MW)MB; w work_mem $(k $((B / 512)) 4 64)MB; w max_worker_processes $(k $((PW + 4)) 8 512); w max_parallel_workers $PW; w max_parallel_workers_per_gather $PG; w max_parallel_maintenance_workers $PM; w random_page_cost 1.1; w effective_io_concurrency 200; w track_io_timing on; chmod 644 $X; if [ -f $D/PG_VERSION ] && [ -f $C ]; then install -o postgres -g postgres -m 600 $X $F; grep -qsF "include_if_exists = pgvector-tuning.conf" $C || echo "include_if_exists = pgvector-tuning.conf" >> $C; sync $F $C 2>/dev/null || true; else echo "cp $X $F && chmod 600 $F && { grep -qsF pgvector-tuning.conf $C || echo include_if_exists = pgvector-tuning.conf >> $C; }" > $I/zz-pgvector-conf.sh; fi; echo "pgvector-tune: $(paste -sd " " $X)"; fi; exec /usr/local/bin/wrapper.sh "$@"' pgvector-start postgres -p 5432 -c listen_addresses=*`
- **Healthcheck:** `/.well-known/oauth-protected-resource/mcp`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Tags:** auto-ontology, semantic-layer, text-to-sql, nl-to-sql, mcp · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/auto-ontology-v1-semantic-layer-for-ai-a)
