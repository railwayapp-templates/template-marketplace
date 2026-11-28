# Deploy Open WebUI + Ollama on Railway

Self-host a private, login-gated chat UI — your data stays yours [Nov'26]

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openwebui-ollama-private-ai)

## About

This template pairs Open WebUI — the most popular self-hosted AI chat interface — with Ollama, behind authentication, as a private AI workspace you fully own. Every conversation stays on your infrastructure: no third-party logging, no per-user fees, and a login wall in front of the whole thing. Connect cloud models (OpenAI, Anthropic) for heavy work, run small local models or embeddings on Ollama, and point Ollama at an external GPU host when you need serious local inference — all through one polished, private ChatGPT-style UI.

---

This is a private, authenticated AI workspace, and understanding what runs well where — plus keeping it locked down — is the key. This template is set up honestly around Railway's compute.

**Authenticated and private — that's the point.** The reason to run this over a public chatbot is control: Open WebUI sits behind a login (set `WEBUI_SECRET_KEY` and create the first admin, then set `ENABLE_SIGNUP=false`), and every conversation, document, and model call stays on your Railway infrastructure rather than a vendor's servers. No per-seat fees, no training on your data, no third party in the loop. It's a genuine private ChatGPT alternative for you or your team.

**Open WebUI is the reliable win — the private frontend.** You get a full ChatGPT-style interface: multi-model chat, user accounts and roles, conversation history, built-in RAG over your documents, and a tool runner — all self-hosted. This works great on Railway regardless of where the models actually run, which is the durable value here.

**Ollama on Railway suits small models and embeddings — sized honestly.** Railway provides CPU compute, not GPUs, so Ollama here runs small models (1–3B) and embedding models at usable speeds — handy for lightweight chat, testing, and RAG embeddings. Larger models (7B and up) run slowly on CPU and can exceed memory. For fast local inference on big models, point Open WebUI at an external GPU-backed Ollama host via `OLLAMA_BASE_URL`, or use a cloud API for heavy generation. This template is honest about that so you configure it for good results rather than hitting a wall.

**Mix cloud and local in one private UI.** Set `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` and those frontier models appear alongside anything Ollama serves — run a small local model for quick private tasks, and switch to a cloud model for heavy work, all behind the same login.

**Persist both volumes.** Open WebUI's data (chats, users, documents, RAG vectors) lives on its volume, and Ollama's models on theirs — both survive redeploys, so you don't lose history or re-download multi-gigabyte models.

Typical cost: **~$5–15/month** on Railway for the two services and model storage, plus any cloud LLM usage. Both tools are free and open source.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenWebUI | `ghcr.io/open-webui/open-webui` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |
| Ollama | `ollama/ollama:0.32.5` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | OpenWebUI | 8080 | Port Open WebUI listens on inside the container; the Railway domain points here. Leave it at 8080. |
| `HF_HOME` | OpenWebUI | /app/backend/data/cache/embedding/models | Folder holding the Hugging Face models built into the image. |
| `DATA_DIR` | OpenWebUI | /data | Folder on the volume for uploads, chats and search indexes. |
| `REDIS_URL` | OpenWebUI | - | Redis address for app state, filled in from the Redis service. |
| `WEBUI_URL` | OpenWebUI | - | Public HTTPS address of Open WebUI, built from the Railway domain. Change it if you add a custom domain. |
| `USER_AGENT` | OpenWebUI | open-webui-railway/1.0 | Name Open WebUI sends when it fetches web pages. |
| `WEBUI_AUTH` | OpenWebUI | true | Requires a login to use the app. |
| `DATABASE_URL` | OpenWebUI | - | Postgres connection string from the Postgres service, filled in automatically over the private network. |
| `ENABLE_SIGNUP` | OpenWebUI | true | Sign-up stays open so you can create the first admin; new users then wait for approval. |
| `OLLAMA_BASE_URL` | OpenWebUI | - | Private address of the Ollama service that Open WebUI sends prompts to. |
| `OMP_NUM_THREADS` | OpenWebUI | 8 | Limits PyTorch threads to match the service's CPUs. |
| `UVICORN_WORKERS` | OpenWebUI | 1 | Runs one web worker so scheduled tasks don't run twice. |
| `WEBUI_SECRET_KEY` | OpenWebUI | (secret) | Generated key that signs login sessions. Keep it unchanged. |
| `CORS_ALLOW_ORIGIN` | OpenWebUI | - | Browser origin allowed to call Open WebUI: its own public address. |
| `DEFAULT_USER_ROLE` | OpenWebUI | pending | New sign-ups start as pending until an admin approves them. |
| `ENABLE_OLLAMA_API` | OpenWebUI | true | Uses the included Ollama service for models. |
| `ENABLE_OPENAI_API` | OpenWebUI | false | Off, so no prompts leave your Railway project. |
| `WEBSOCKET_MANAGER` | OpenWebUI | redis | Coordinates websockets through Redis. |
| `WHISPER_MODEL_DIR` | OpenWebUI | /app/backend/data/cache/whisper/models | Folder holding the speech-to-text model built into the image. |
| `DATABASE_POOL_SIZE` | OpenWebUI | 10 | Postgres connections kept open for the app. |
| `TIKTOKEN_CACHE_DIR` | OpenWebUI | (secret) | Folder holding the token-counting files built into the image. |
| `WEBSOCKET_REDIS_URL` | OpenWebUI | - | Redis address used to relay streaming replies. |
| `DATABASE_POOL_TIMEOUT` | OpenWebUI | 30 | Seconds the app waits for an open Postgres connection before giving up. |
| `AIOHTTP_CLIENT_TIMEOUT` | OpenWebUI | 300 | Seconds to wait for Ollama to answer; large models can be slow. |
| `ENABLE_WEBSOCKET_SUPPORT` | OpenWebUI | true | Streams replies and channel messages live. |
| `WHISPER_MODEL_AUTO_UPDATE` | OpenWebUI | false | Keeps the built-in speech model instead of downloading a new one. |
| `DATABASE_POOL_MAX_OVERFLOW` | OpenWebUI | 5 | Extra database connections allowed when busy. |
| `SENTENCE_TRANSFORMERS_HOME` | OpenWebUI | /app/backend/data/cache/embedding/models | Folder holding the document-search model built into the image. |
| `ENABLE_VERSION_UPDATE_CHECK` | OpenWebUI | false | Stops Open WebUI checking online for new versions. |
| `RAG_EMBEDDING_MODEL_AUTO_UPDATE` | OpenWebUI | false | Keeps the built-in embedding model instead of downloading updates. |
| `RAG_RERANKING_MODEL_AUTO_UPDATE` | OpenWebUI | false | Keeps the built-in reranking model instead of downloading updates. |
| `OAUTH_SESSION_TOKEN_ENCRYPTION_KEY` | OpenWebUI | (secret) | Generated key that encrypts stored sign-in tokens. Never change it once in use. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `PORT` | Ollama | 11434 | Port Ollama listens on inside the project. Leave it at 11434. |
| `OLLAMA_HOST` | Ollama | [::]:11434 | Address and port Ollama binds to; [::] is needed for Railway's private network. |
| `OLLAMA_MODELS` | Ollama | /root/.ollama/models | Folder on the volume where downloaded models are kept. |
| `OLLAMA_NO_CLOUD` | Ollama | 1 | Blocks Ollama's cloud models so everything runs on this service. |
| `OLLAMA_KEEP_ALIVE` | Ollama | 10m | How long a model stays in memory after its last request. |
| `OLLAMA_NUM_PARALLEL` | Ollama | 1 | Requests one model can handle at the same time. |
| `OLLAMA_CONTEXT_LENGTH` | Ollama | 4096 | Default context window in tokens. Larger values use more memory. |
| `OLLAMA_MAX_LOADED_MODELS` | Ollama | 1 | Most models kept in memory at once. |

## Configuration

- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.ollama`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/openwebui-ollama-private-ai)
