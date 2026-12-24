# Deploy Mirabase - self-hosted Mem0 and Zep alternative on Railway

Shared memory and files for Claude Code, Codex, Cursor

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mirabase-self-hosted-mem0-and-zep-altern)

## About

Mirabase gives all your AI agents one shared memory. Claude Code, Codex, Cursor and your own apps save files and facts in one place, and find them again in the next session, with the source of each fact. It is an open-source, self-hosted alternative to Mem0 and Zep, so your agents' memory stays in your own database.

Mirabase is open source (Apache-2.0). To host it yourself, you normally connect an API, background workers, a database, an embedding model and an S3 file store, run the database migrations and make the first keys. This template does all of that. The API and the worker are separate services, so a large import does not slow down your agents. Only the API has a public address, and it refuses requests without a key. Postgres and the embedding model stay on the private network and have generated passwords. Your original files go to a private Railway bucket.

This is a community template. The Mirabase team did not make it and does not support it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Worker | `ghcr.io/mirabase/mirabase-engine:latest` | Worker |
| Mirabase | `ghcr.io/mirabase/mirabase-engine:latest` | Web service |
| Postgres | `postgres:17-alpine` | Database |
| Embeddings | `ghcr.io/ggml-org/llama.cpp:server@sha256:9547102e04ebb17443c8251ee0dd7fddfe4ecfe5a770d8a8dfba6ad12abc84b0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Worker | 4010 | Port for the Railway health check. |
| `LLM_MODEL` | Worker | - | Same as in the Mirabase service. Change it there. |
| `LLM_API_KEY` | Worker | (secret) | Same as in the Mirabase service. Change it there. |
| `LLM_BASE_URL` | Worker | - | Same as in the Mirabase service. Change it there. |
| `LLM_PROVIDER` | Worker | - | Same as in the Mirabase service. Change it there. |
| `API_READY_URL` | Worker | - | The Worker waits for this address before it starts, so the tables exist. |
| `MIRABASE_HOST` | Worker | :: | Listen address on the private network. |
| `MIRABASE_PORT` | Worker | 4010 | Port of the health check page. |
| `MIRABASE_ROLE` | Worker | worker | This service does the background jobs: reads files, makes the search index and the memories. Do not change. |
| `MIRABASE_API_KEY` | Worker | (secret) | Same as in the Mirabase service. Change it there. |
| `MIRABASE_WORKERS` | Worker | 2 | Files to process at the same time. |
| `MIRABASE_EMBEDDING` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_EMBED_URL` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_EXPERIENCE` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_EMBED_MODEL` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_DATABASE_URL` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_DB_POOL_SIZE` | Worker | 16 | Number of database connections. |
| `MIRABASE_DEVELOPER_API` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_EMBED_API_KEY` | Worker | (secret) | Same as in the Mirabase service. Change it there. |
| `MIRABASE_KNOWLEDGE_MAP` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_MEMORY_LINKING` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_MEMORY_PROFILE` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_MEMORY_DREAMING` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_MEMORY_EVIDENCE` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_PG_DENSE_SEARCH` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_PUBLIC_BASE_URL` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_API_KEY_SEAL_KEYS` | Worker | (secret) | Same as in the Mirabase service. Change it there. |
| `MIRABASE_EMBED_BATCH_LIMIT` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_EMBED_MAX_INFLIGHT` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_OBJECT_STORE_BUCKET` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_OBJECT_STORE_DRIVER` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_OBJECT_STORE_REGION` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_CAPTURE_ORIGIN_STORE` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_WORKER_DRAIN_SECONDS` | Worker | 25 | Time to finish running jobs before a restart, in seconds. |
| `MIRABASE_OBJECT_STORE_ENDPOINT` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_JOB_NOTIFY_DATABASE_URL` | Worker | - | Database connection for job signals. |
| `MIRABASE_OBJECT_STORE_KEY_SECRET` | Worker | (secret) | Same as in the Mirabase service. Change it there. |
| `MIRABASE_SEARCH_PROJECTION_STORE` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_ACCOUNT_MEMORY_KEY_SECRET` | Worker | (secret) | Same as in the Mirabase service. Change it there. |
| `MIRABASE_AUTO_DISTILL_DELAY_SECONDS` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_OBJECT_STORE_ACCESS_KEY_ID` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_AUTO_SUMMARIZE_DELAY_SECONDS` | Worker | - | Same as in the Mirabase service. Change it there. |
| `MIRABASE_IDEMPOTENCY_SWEEP_BATCH_SIZE` | Worker | 100 | Old request records to remove each time. |
| `MIRABASE_OBJECT_STORE_SECRET_ACCESS_KEY` | Worker | (secret) | Same as in the Mirabase service. Change it there. |
| `MIRABASE_ORPHAN_UPLOAD_CLEANUP_BATCH_SIZE` | Worker | 100 | Unfinished uploads to remove each time. |
| `MIRABASE_ORPHAN_UPLOAD_CLEANUP_INTERVAL_SECONDS` | Worker | 3600 | How often unfinished uploads are removed, in seconds. |
| `PORT` | Mirabase | 4010 | Port for the Railway health check. |
| `LLM_MODEL` | Mirabase | auto | The AI model. auto uses a good low-cost model of your provider. You can type any other model name of that provider. |
| `LLM_API_KEY` | Mirabase | (secret) | Optional, but recommended. Your AI key, for example from platform.openai.com/api-keys. Turns on automatic memories, summaries and answers with sources. Empty: files, search and memories that your agent saves itself still work. You can add it later. |
| `LLM_BASE_URL` | Mirabase | auto | Leave auto, unless LLM_PROVIDER is custom. Then type the address of your own AI server, for example https://my-server.com/v1. |
| `LLM_PROVIDER` | Mirabase | - | Optional. The company your AI key is from. Type one: openai, anthropic, gemini, openrouter, deepseek, groq or mistral. Empty means openai. For your own AI server, type custom and also change LLM_BASE_URL and LLM_MODEL below. |
| `NEW_ROOT_KEY` | Mirabase | no | Lost your root key? Set this to yes and deploy again. The Deploy Logs then show a new one. Set it back to no after that. |
| `MIRABASE_HOST` | Mirabase | :: | Listen address. Works for the public and the private network. |
| `MIRABASE_PORT` | Mirabase | 4010 | Port of the app. |
| `MIRABASE_ROLE` | Mirabase | ingest,retriever | This service answers requests. The Worker service does the background jobs. Do not change. |
| `MIRABASE_API_KEY` | Mirabase | (secret) | Password for the /metrics page only. This is not the key for your agents. Generated. |
| `MIRABASE_EMBEDDING` | Mirabase | local | Uses the Embeddings service in this project. No key and no fee per call. |
| `MIRABASE_EMBED_URL` | Mirabase | - | Address of the Embeddings service. |
| `MIRABASE_EXPERIENCE` | Mirabase | on | Keeps a record of the tasks your agents did. on or off. No AI cost. |
| `MIRABASE_EMBED_MODEL` | Mirabase | qwen3-embedding-0.6b | Name of the embedding model. |
| `MIRABASE_DATABASE_URL` | Mirabase | - | Database connection on the private network. |
| `MIRABASE_DB_POOL_SIZE` | Mirabase | 12 | Number of database connections. |
| `MIRABASE_DEVELOPER_API` | Mirabase | on | Turns on the REST API and the MCP server. Keep on. |
| `MIRABASE_EMBED_API_KEY` | Mirabase | (secret) | Password of the Embeddings service. |
| `MIRABASE_KNOWLEDGE_MAP` | Mirabase | on | Finds facts and tables in your files. on or off. No AI cost. |
| `MIRABASE_MEMORY_LINKING` | Mirabase | on | Connects related memories. on or off. No AI cost. |
| `MIRABASE_MEMORY_PROFILE` | Mirabase | on | Makes a short profile of each Space. on or off. No AI cost. |
| `MIRABASE_MEMORY_DREAMING` | Mirabase | on | Suggests how to merge and correct old memories. on or off. No AI cost. |
| `MIRABASE_MEMORY_EVIDENCE` | Mirabase | on | Shows the related memory next to a search result. on or off. |
| `MIRABASE_PG_DENSE_SEARCH` | Mirabase | on | Search by meaning, not only by words. |
| `MIRABASE_PUBLIC_BASE_URL` | Mirabase | - | The public address of your Mirabase. Change it if you add your own domain. |
| `MIRABASE_API_KEY_SEAL_KEYS` | Mirabase | (secret) | Lets the console show an agent key again. Generated. Do not change. |
| `MIRABASE_EMBED_BATCH_LIMIT` | Mirabase | 8 | Text parts in one embedding request. 8 is right for a CPU. |
| `MIRABASE_EMBED_MAX_INFLIGHT` | Mirabase | 2 | Embedding requests at the same time. 2 is right for a CPU. |
| `MIRABASE_OBJECT_STORE_BUCKET` | Mirabase | - | Name of the bucket. |
| `MIRABASE_OBJECT_STORE_DRIVER` | Mirabase | s3 | Your original files go to the Railway bucket. |
| `MIRABASE_OBJECT_STORE_REGION` | Mirabase | us-east-1 | Region name that signs the requests to the bucket. Keep this value. The app does not accept auto. |
| `MIRABASE_QUERY_EMBED_WAIT_MS` | Mirabase | 2500 | How long a search waits for the embedding model, in milliseconds. After that it uses words only. |
| `MIRABASE_CAPTURE_ORIGIN_STORE` | Mirabase | object | Keeps the original files in the bucket. |
| `MIRABASE_OBJECT_STORE_ENDPOINT` | Mirabase | - | Address of the bucket. |
| `MIRABASE_MIGRATION_DATABASE_URL` | Mirabase | - | Owner connection. Only the start step uses it, to make the tables and your first keys. |
| `MIRABASE_JOB_NOTIFY_DATABASE_URL` | Mirabase | - | Database connection for job signals. |
| `MIRABASE_OBJECT_STORE_KEY_SECRET` | Mirabase | (secret) | Makes the names of the stored files. Generated. Never change it, or the app cannot find your files. |
| `MIRABASE_SEARCH_PROJECTION_STORE` | Mirabase | pg | Keeps the search index in Postgres. |
| `MIRABASE_ACCOUNT_MEMORY_KEY_SECRET` | Mirabase | (secret) | Protects memories that you delete or correct. Generated. Never change it. |
| `MIRABASE_AUTO_DISTILL_DELAY_SECONDS` | Mirabase | 30 | Wait after a change before Mirabase makes memories from it, in seconds. |
| `MIRABASE_OBJECT_STORE_ACCESS_KEY_ID` | Mirabase | - | Key ID of the bucket. |
| `MIRABASE_AUTO_SUMMARIZE_DELAY_SECONDS` | Mirabase | 10 | Wait after a change before a file gets a new summary, in seconds. |
| `MIRABASE_OBJECT_STORE_SECRET_ACCESS_KEY` | Mirabase | (secret) | Secret key of the bucket. |
| `INIT_ROLES` | Postgres | #!/usr/bin/env bash
# Creates the owner and runtime roles of Mirabase. Runs once, on an empty data folder.
# From deploy/quickstart/initdb in the Mirabase repository. The passwords come from the environment.
set -euo pipefail
psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" \
  -v owner_password="$MIRABASE_OWNER_PASSWORD" -v runtime_password="$MIRABASE_RUNTIME_PASSWORD" <<'SQL'
CREATE ROLE mirabase_owner LOGIN PASSWORD :'owner_password' NOSUPERUSER NOBYPASSRLS NOCREATEDB NOCREATEROLE;
CREATE ROLE mirabase_runtime LOGIN PASSWORD :'runtime_password' NOSUPERUSER NOBYPASSRLS;
CREATE SCHEMA extensions;
CREATE EXTENSION pg_trgm SCHEMA extensions;
GRANT USAGE ON SCHEMA extensions TO mirabase_owner, mirabase_runtime;
ALTER ROLE mirabase_owner SET search_path = public, extensions;
ALTER ROLE mirabase_runtime SET search_path = public, extensions;
GRANT CONNECT ON DATABASE mirabase TO mirabase_owner, mirabase_runtime;
ALTER SCHEMA public OWNER TO mirabase_owner;
SQL
 | Makes the two database users on the first start. From the Mirabase repository. Do not change. |
| `POSTGRES_DB` | Postgres | mirabase | Name of the database. Do not change. |
| `POSTGRES_USER` | Postgres | (secret) | Admin user of the database. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Admin password. Generated. |
| `MIRABASE_OWNER_PASSWORD` | Postgres | (secret) | Password of the user that owns the tables. Generated. |
| `MIRABASE_RUNTIME_PASSWORD` | Postgres | (secret) | Password of the user that the app uses. Generated. |
| `PORT` | Embeddings | 8080 | Port of the embedding server. |
| `MODEL_URLS` | Embeddings | https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF/resolve/370f27d7550e0def9b39c1f16d3fbaa13aa67728/Qwen3-Embedding-0.6B-Q8_0.gguf https://modelscope.cn/models/Qwen/Qwen3-Embedding-0.6B-GGUF/resolve/a6804f0dece24ece939f52ffa3316fd650ca1839/Qwen3-Embedding-0.6B-Q8_0.gguf | Download addresses of the open Qwen3 embedding model. The second one is the backup. |
| `MODEL_SHA256` | Embeddings | 06507c7b42688469c4e7298b0a1e16deff06caf291cf0a5b278c308249c3e439 | Checksum. The download must match it. |
| `LLAMA_API_KEY` | Embeddings | (secret) | Password of the embedding server. Generated. |
| `LLAMA_ARG_THREADS` | Embeddings | 4 | CPU threads for the embedding model. More threads make large imports faster and cost more. |

## Configuration

- **Start command:** `/bin/sh -c 'W=0; until node -e "setTimeout(()=>process.exit(1),5e3);fetch(process.env.API_READY_URL).then(r=>process.exit(r.ok?0:1),()=>process.exit(1))"; do [ $W = 0 ] && echo "Waiting for the Mirabase API"; W=1; sleep 3; done; [ "$LLM_MODEL" = auto ] && unset LLM_MODEL; [ "$LLM_BASE_URL" = auto ] && unset LLM_BASE_URL; P=$(echo "$LLM_PROVIDER" | tr A-Z a-z); [ -n "$P" ] || case "$LLM_API_KEY" in sk-ant-*) P=anthropic ;; AIza*) P=gemini ;; sk-or-*) P=openrouter ;; gsk_*) P=groq ;; *) P=openai ;; esac; if [ -z "$LLM_API_KEY" ] && [ "$P" != custom ]; then unset LLM_API_KEY LLM_BASE_URL LLM_MODEL LLM_PROTOCOL; echo "LLM_API_KEY is empty. Files, search and memories from your agent work. Automatic memories and answers with sources are off."; else B= M= T=openai R=; case "$P" in openai) B=https://api.openai.com/v1 M=gpt-6-luna R=low ;; anthropic|claude) B=https://api.anthropic.com M=claude-haiku-4-5 T=anthropic ;; gemini|google) B=https://generativelanguage.googleapis.com M=gemini-3.5-flash-lite T=gemini ;; openrouter) B=https://openrouter.ai/api/v1 M=openai/gpt-6-luna; [ -n "$LLM_MODEL" ] || export LLM_EXTRA_BODY="{\"reasoning\":{\"effort\":\"low\"}}" ;; deepseek) B=https://api.deepseek.com/v1 M=deepseek-flash R=low ;; groq) B=https://api.groq.com/openai/v1 M=openai/gpt-oss-120b R=low ;; mistral) B=https://api.mistral.ai/v1 M=mistral-small-latest ;; custom) T=${LLM_PROTOCOL:-openai}; if [ -z "$LLM_BASE_URL" ] || [ -z "$LLM_MODEL" ]; then echo "For LLM_PROVIDER=custom, set LLM_BASE_URL and LLM_MODEL too."; exit 1; fi ;; *) echo "LLM_PROVIDER=$P is not known. Use openai, anthropic, gemini, openrouter, deepseek, groq, mistral or custom."; exit 1 ;; esac; if [ -z "$LLM_MODEL" ] && [ -n "$R" ]; then export LLM_REASONING_EFFORT="${LLM_REASONING_EFFORT:-$R}" LLM_JSON_RESPONSE_FORMAT="${LLM_JSON_RESPONSE_FORMAT:-json_object}"; fi; export LLM_BASE_URL="${LLM_BASE_URL:-$B}" LLM_MODEL="${LLM_MODEL:-$M}" LLM_PROTOCOL="$T"; echo "AI provider: $P, model: $LLM_MODEL"; fi; unset LLM_PROVIDER; exec node dist/developer-server.js'`
- **Healthcheck:** `/health`
- **Start command:** `/bin/sh -c 'W=0; until node -e "setTimeout(()=>process.exit(1),5e3);const u=new URL(process.env.MIRABASE_DATABASE_URL);require(\"net\").connect(u.port||5432,u.hostname,()=>process.exit(0)).on(\"error\",()=>process.exit(1))"; do [ $W = 0 ] && echo "Waiting for Postgres"; W=1; sleep 2; done; [ "$LLM_MODEL" = auto ] && unset LLM_MODEL; [ "$LLM_BASE_URL" = auto ] && unset LLM_BASE_URL; P=$(echo "$LLM_PROVIDER" | tr A-Z a-z); [ -n "$P" ] || case "$LLM_API_KEY" in sk-ant-*) P=anthropic ;; AIza*) P=gemini ;; sk-or-*) P=openrouter ;; gsk_*) P=groq ;; *) P=openai ;; esac; if [ -z "$LLM_API_KEY" ] && [ "$P" != custom ]; then unset LLM_API_KEY LLM_BASE_URL LLM_MODEL LLM_PROTOCOL; echo "LLM_API_KEY is empty. Files, search and memories from your agent work. Automatic memories and answers with sources are off."; else B= M= T=openai R=; case "$P" in openai) B=https://api.openai.com/v1 M=gpt-6-luna R=low ;; anthropic|claude) B=https://api.anthropic.com M=claude-haiku-4-5 T=anthropic ;; gemini|google) B=https://generativelanguage.googleapis.com M=gemini-3.5-flash-lite T=gemini ;; openrouter) B=https://openrouter.ai/api/v1 M=openai/gpt-6-luna; [ -n "$LLM_MODEL" ] || export LLM_EXTRA_BODY="{\"reasoning\":{\"effort\":\"low\"}}" ;; deepseek) B=https://api.deepseek.com/v1 M=deepseek-flash R=low ;; groq) B=https://api.groq.com/openai/v1 M=openai/gpt-oss-120b R=low ;; mistral) B=https://api.mistral.ai/v1 M=mistral-small-latest ;; custom) T=${LLM_PROTOCOL:-openai}; if [ -z "$LLM_BASE_URL" ] || [ -z "$LLM_MODEL" ]; then echo "For LLM_PROVIDER=custom, set LLM_BASE_URL and LLM_MODEL too."; exit 1; fi ;; *) echo "LLM_PROVIDER=$P is not known. Use openai, anthropic, gemini, openrouter, deepseek, groq, mistral or custom."; exit 1 ;; esac; if [ -z "$LLM_MODEL" ] && [ -n "$R" ]; then export LLM_REASONING_EFFORT="${LLM_REASONING_EFFORT:-$R}" LLM_JSON_RESPONSE_FORMAT="${LLM_JSON_RESPONSE_FORMAT:-json_object}"; fi; export LLM_BASE_URL="${LLM_BASE_URL:-$B}" LLM_MODEL="${LLM_MODEL:-$M}" LLM_PROTOCOL="$T"; echo "AI provider: $P, model: $LLM_MODEL"; fi; unset LLM_PROVIDER; node dist/migrate.js || exit 1; export MIRABASE_DEVELOPER_BOOTSTRAP_DATABASE_URL="$MIRABASE_MIGRATION_DATABASE_URL"; K="node dist/ops/developer-bootstrap-cli.js --tenant main --key-name root"; N=; if O=$($K 2>&1); then N=1; elif ! echo "$O" | grep -q "already has principals"; then echo "$O"; exit 1; elif [ "$NEW_ROOT_KEY" = yes ]; then O=$($K --recover 2>&1) || { echo "$O"; exit 1; }; else O=; fi; if [ -n "$O" ]; then T=$(node -p "JSON.parse(process.argv[1].split(/\n/).find(l=>l[0]===String.fromCharCode(123))).key.token" "$O") || exit 1; echo "=================================================="; echo "YOUR ROOT KEY: $T"; echo "This is your admin key. Copy it now, it shows one time. Do not give it to an agent."; echo "=================================================="; [ -n "$N" ] && { RK="$T" node -e "const e=process.env,b=\"http://127.0.0.1:\"+e.MIRABASE_PORT,u=e.MIRABASE_PUBLIC_BASE_URL,h={authorization:\"Bearer \"+e.RK,\"content-type\":\"application/json\"},q=(m,p,d)=>fetch(b+p,{method:m,headers:h,body:d&&JSON.stringify(d)}).then(async r=>r.ok?r.json():Promise.reject(p+\" \"+r.status)),c=[\"knowledge:read\",\"knowledge:write\",\"knowledge:answer\",\"memory:candidate\",\"memory:confirm\"],w=()=>fetch(b+\"/ready\").then(r=>r.ok||Promise.reject()).catch(()=>new Promise(r=>setTimeout(r,2000)).then(w));w().then(async()=>{const s=await q(\"GET\",\"/v2/spaces/default\"),p=await q(\"POST\",\"/v2/principals\",{kind:\"agent\",grant_capabilities:c}),k=await q(\"POST\",\"/v2/api-keys\",{actor_id:p.id,name:\"first-agent\",grant_capabilities:c,allowed_space_ids:[s.id]});await q(\"PUT\",\"/v2/spaces/\"+s.id+\"/members/\"+p.id,{role:\"editor\",write_mode:\"direct\"});const l=\"=\".repeat(50);console.log([l,\"YOUR AGENT KEY: \"+k.token,\"MCP URL: \"+u+\"/mcp\",\"To connect Claude Code, run this on your computer:\",\"claude mcp add --transport http --scope user mirabase \"+u+\"/mcp --header \\\"Authorization: Bearer \"+k.token+\"\\\"\",l].join(\"\\n\"))}).catch(x=>console.log(\"The agent key was not made (\"+x+\"). Make one in the console: mirabase web --open\"))" & }; else echo "Root key: already made. To get a new one, set NEW_ROOT_KEY to yes and deploy again."; fi; unset O T K N NEW_ROOT_KEY MIRABASE_MIGRATION_DATABASE_URL MIRABASE_DEVELOPER_BOOTSTRAP_DATABASE_URL; case "$MIRABASE_EMBED_URL" in *railway.internal*) W=0; until node -e "setTimeout(()=>process.exit(1),5e3);fetch(new URL(\"/health\",process.env.MIRABASE_EMBED_URL)).then(r=>process.exit(r.ok?0:1),()=>process.exit(1))" || [ $W -ge 200 ]; do [ $W = 0 ] && echo "Waiting for the Embeddings service. The first start downloads a 610 MB model."; W=$((W+1)); sleep 3; done ;; esac; exec node dist/developer-server.js'`
- **Healthcheck:** `/ready`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'printf "%s\n" "$INIT_ROLES" > /docker-entrypoint-initdb.d/01-roles.sh && chmod 755 /docker-entrypoint-initdb.d/01-roles.sh && exec docker-entrypoint.sh postgres'`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'F=/models/Qwen3-Embedding-0.6B-Q8_0.gguf; ok() { echo "$MODEL_SHA256  $1" | sha256sum -c - >/dev/null 2>&1; }; if ! ok $F; then for U in $MODEL_URLS; do echo "Downloading the embedding model (610 MB, first start only) from ${U%%/Qwen*}"; if curl -fsSL --connect-timeout 20 --retry 3 --retry-delay 5 -o $F.part "$U" && ok $F.part; then mv $F.part $F; break; fi; echo "That download failed."; rm -f $F.part; done; ok $F || { echo "No download worked. Set MODEL_URLS to another address of the same file."; exit 1; }; fi; echo "Embedding model ready"; export LLAMA_ARG_HOST=:: LLAMA_ARG_PORT=8080 LLAMA_ARG_LOAD_MODE=none; { until curl -fsS -o /dev/null http://127.0.0.1:8080/health 2>/dev/null; do sleep 2; done; sync; dd if=$F iflag=nocache count=0 2>/dev/null; } & exec /app/llama-server --model $F --alias qwen3-embedding-0.6b --embeddings --pooling last --ctx-size 2048 --batch-size 2048 --ubatch-size 2048 --parallel 1'`
- **Volume:** `/models`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/mirabase-self-hosted-mem0-and-zep-altern)
