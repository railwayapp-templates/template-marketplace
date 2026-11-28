# Deploy LibreChat Private AI Chat (MongoDB + Meilisearch) on Railway

Self-hosted AI chat for OpenAI, Claude, Gemini, OpenRouter, agents and RAG.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/librechat-private-ai-chat-mongodb-meilis)

## About

LibreChat is an open-source AI chat platform with one interface for OpenAI, Anthropic, Google, OpenRouter and many other model providers, plus agents, file chat (RAG), conversation search and multi-user accounts. This community template runs LibreChat v0.8.8 with MongoDB, Meilisearch and a RAG API on Postgres with pgvector.

LibreChat is a Node.js application. It keeps users, conversations, agents and settings in MongoDB, indexes messages in Meilisearch for full-text search, and sends uploaded documents to its RAG API, which stores embeddings in Postgres with pgvector. This template pins every image to a version and digest, generates all secrets, and creates the administrator account on first start, so the instance is never open for a stranger to claim. Uploads and avatars live on a Railway volume. No model keys are needed to deploy: by default every user adds their own API key in the chat interface, and you can switch to shared keys at any time.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MongoDB | `mongo:8.0.38-noble@sha256:76a93cc399d05709baeea4e55385749657aa0085ad5b497c851380778eccea2c` | Database |
| LibreChat | [baranberkay96/librechat-railway](https://github.com/baranberkay96/librechat-railway) (branch: main) (root: /services/librechat) | Web service |
| rag-api | `ghcr.io/danny-avila/librechat-rag-api-dev-lite:v0.9.0@sha256:18a8dffa9316276b924bf3fd23bfb4544b0f68f8f6b14c048affb35c01721a35` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Meilisearch | `getmeili/meilisearch:v1.56.2@sha256:9600db22be3fcbf3d506176d3a73dd70a65c5719d9aa1d2837355b75afb8f4fb` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MONGOHOST` | MongoDB | - | Railway private domain name. |
| `MONGOPORT` | MongoDB | 27017 | MongoDB port. |
| `MONGOUSER` | MongoDB | - | MongoDB user. |
| `MONGO_URL` | MongoDB | - | Private URL to connect to MongoDB. |
| `MONGOPASSWORD` | MongoDB | (secret) | Root password. |
| `GLIBC_TUNABLES` | MongoDB | glibc.pthread.rseq=1 | Turns off TCMalloc per-CPU caches so mongod 8.0 starts on every host kernel (SERVER-121912). |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | Root password, set during initialization. |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | User created during initialization, given the root role. |
| `PORT` | LibreChat | 3080 | Port LibreChat listens on (domain and healthcheck). |
| `SEARCH` | LibreChat | true | Conversation search through Meilisearch. |
| `CREDS_IV` | LibreChat | - | Encryption IV for stored user API keys (32 hex chars). Never change. |
| `NO_INDEX` | LibreChat | true | Ask search engines not to index this instance. |
| `APP_TITLE` | LibreChat | LibreChat | Title shown in the browser and login page. |
| `CREDS_KEY` | LibreChat | - | Encrypts stored user API keys (64 hex chars). Never change after first start. |
| `MONGO_URI` | LibreChat | - | Optional full MongoDB URI (e.g. Atlas). Overrides MONGO_HOST/USER/PASSWORD when set. |
| `GOOGLE_KEY` | LibreChat | user_provided | user_provided = every user enters their own Google AI key. Put a key here to share one. |
| `JWT_SECRET` | LibreChat | (secret) | Signs login sessions; also used by the RAG API. |
| `MEILI_HOST` | LibreChat | - | Meilisearch URL on the private network. |
| `MONGO_HOST` | LibreChat | - | MongoDB host on the private network. |
| `MONGO_USER` | LibreChat | (secret) | MongoDB user. |
| `RAG_API_URL` | LibreChat | - | RAG API for chatting with uploaded files. |
| `TRUST_PROXY` | LibreChat | 1 | Railway's edge is one proxy hop (correct client IPs for rate limits). |
| `DEBUG_LOGGING` | LibreChat | false | Verbose debug log files. |
| `DOMAIN_CLIENT` | LibreChat | - | Public URL of the app. Change it when you add a custom domain. |
| `DOMAIN_SERVER` | LibreChat | - | Public URL of the API (same as DOMAIN_CLIENT). |
| `MONGO_DATABASE` | LibreChat | LibreChat | MongoDB database name. |
| `MONGO_PASSWORD` | LibreChat | (secret) | MongoDB password. |
| `OPENAI_API_KEY` | LibreChat | (secret) | user_provided = every user enters their own OpenAI key in the UI. Put a key here to share one. |
| `OPENROUTER_KEY` | LibreChat | user_provided | OpenRouter endpoint key; user_provided = every user enters their own. |
| `MEILI_MASTER_KEY` | LibreChat | - | Same key as on the Meilisearch service. |
| `ALLOW_EMAIL_LOGIN` | LibreChat | (secret) | Email and password login. |
| `ANTHROPIC_API_KEY` | LibreChat | (secret) | user_provided = every user enters their own Anthropic key. Put a key here to share one. |
| `ALLOW_REGISTRATION` | LibreChat | false | Let visitors create accounts on the login page. Off by default; turn on to onboard your team. |
| `ALLOW_SHARED_LINKS` | LibreChat | true | Users can share conversations by link (login required to view). |
| `ALLOW_SOCIAL_LOGIN` | LibreChat | (secret) | Social/OAuth login (configure providers first). |
| `JWT_REFRESH_SECRET` | LibreChat | (secret) | Signs refresh tokens. |
| `MEILI_NO_ANALYTICS` | LibreChat | true | Disable Meilisearch client analytics. |
| `ALLOW_PASSWORD_RESET` | LibreChat | (secret) | Password reset by email (needs an email service). |
| `LIBRECHAT_ADMIN_EMAIL` | LibreChat | admin@example.com | Login email of the administrator created on first start (your own address works best). |
| `LIBRECHAT_ADMIN_PASSWORD` | LibreChat | (secret) | Administrator password (8-128 chars). Changing it and redeploying resets the admin password. |
| `SCHEDULES_SINGLE_PROCESS` | LibreChat | true | Scheduled chats (beta): confirms this is the only LibreChat replica. |
| `ALLOW_SHARED_LINKS_PUBLIC` | LibreChat | false | Shared links readable without login. |
| `ALLOW_UNVERIFIED_EMAIL_LOGIN` | LibreChat | (secret) | Allow login without email verification (no email service is configured). |
| `PORT` | rag-api | 8000 | RAG API port (healthcheck). |
| `DB_HOST` | rag-api | - | pgvector Postgres host. |
| `DB_PORT` | rag-api | 5432 | Postgres port. |
| `RAG_HOST` | rag-api | 0.0.0.0 | Bind address (uvicorn). |
| `RAG_PORT` | rag-api | 8000 | RAG API port. |
| `JWT_SECRET` | rag-api | (secret) | Same value as on LibreChat (verifies requests). |
| `POSTGRES_DB` | rag-api | - | Postgres database. |
| `DEBUG_RAG_API` | rag-api | false | Debug logging. |
| `POSTGRES_USER` | rag-api | (secret) | Postgres user. |
| `OPENAI_API_KEY` | rag-api | (secret) | LibreChat's OpenAI key (used for embeddings only when it is a real key). |
| `EMBEDDINGS_MODEL` | rag-api | text-embedding-3-small | Embeddings model. |
| `POSTGRES_PASSWORD` | rag-api | (secret) | Postgres password. |
| `RAG_OPENAI_API_KEY` | rag-api | (secret) | OpenAI key for embeddings (needed for file search). Empty = falls back to LibreChat's OPENAI_API_KEY if that is a real key. |
| `EMBEDDINGS_PROVIDER` | rag-api | openai | Embeddings provider (openai, azure, ollama, huggingfacetei, bedrock, ...). |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres (vectors for the RAG API). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Meilisearch | 7700 | Meilisearch port (healthcheck). |
| `MEILI_ENV` | Meilisearch | production | Production mode: master key required, no public dashboard. |
| `MEILI_DB_PATH` | Meilisearch | /meili_data/data.ms | Index data on the volume. |
| `MEILI_HTTP_ADDR` | Meilisearch | [::]:7700 | Listen on IPv4 and IPv6 (private network). |
| `MEILI_MASTER_KEY` | Meilisearch | - | Master key (at least 16 characters); LibreChat uses the same value. |
| `MEILI_NO_ANALYTICS` | Meilisearch | true | Disable Meilisearch telemetry. |

## Configuration

- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip ::,0.0.0.0 --setParameter diagnosticDataCollectionEnabled=false`
- **Volume:** `/data/db`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'if [ -z "${RAG_OPENAI_API_KEY:-}" ]; then case "${OPENAI_API_KEY:-}" in ""|user_provided) echo "[railway] RAG API: no embeddings key (RAG_OPENAI_API_KEY) yet; file search answers with an error until you add one."; export RAG_OPENAI_API_KEY=not-configured ;; *) export RAG_OPENAI_API_KEY="$OPENAI_API_KEY" ;; esac; fi; exec python main.py'`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'k="${MEILI_MASTER_KEY:-}"; if [ -z "$k" ]; then echo "[railway] WARNING: MEILI_MASTER_KEY is empty; using a random key, LibreChat search stays off until you set one."; k=$(head -c 32 /dev/urandom | sha256sum | cut -c1-64); elif [ ${#k} -lt 16 ]; then echo "[railway] WARNING: MEILI_MASTER_KEY is shorter than 16 characters; using its SHA-256 instead."; k=$(printf %s "$k" | sha256sum | cut -c1-64); fi; export MEILI_MASTER_KEY="$k"; exec /bin/meilisearch'`
- **Volume:** `/meili_data`

**Category:** AI/ML · **Tags:** librechat, ai-chat, chatgpt-alternative, llm, rag · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/librechat-private-ai-chat-mongodb-meilis)
