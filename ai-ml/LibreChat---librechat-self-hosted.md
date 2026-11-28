# Deploy LibreChat on Railway

Self-hosted LibreChat: GPT, Claude, Gemini in one app. ChatGPT alternative.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/librechat-self-hosted)

## About

![LibreChat chat interface with model picker and conversation history](https://raw.githubusercontent.com/LibreChat-AI/librechat.ai/main/components/home/img/demo_dark.png)

LibreChat is the open-source AI chat platform with **46,000+ GitHub stars**: one ChatGPT-style interface for OpenAI, Anthropic, Google, OpenRouter and many more models, with agents, file search and conversation history. ChatGPT Business and Claude Team cost $20–25 per seat per month — self-host LibreChat on Railway for ~$12–20/month plus the API usage you actually pay for, and keep every conversation in your own database.

---

A complete LibreChat install needs the app, MongoDB, Meilisearch for search, a RAG API and a vector database for file chat, plus secrets in exact formats: `CREDS_KEY` must be 64 hex characters and `CREDS_IV` 32. Getting all of that right by hand takes Docker Compose, a reverse proxy and careful key generation.

On Railway, all five services start together, LibreChat gets an HTTPS domain, `DOMAIN_CLIENT` and `DOMAIN_SERVER` point at it automatically, and every secret is generated in the correct format. Registration is closed by default, and an admin account is created from `ADMIN_EMAIL` on first start.

**File search needs an OpenRouter key.** The RAG API creates embeddings through OpenRouter using `OPENROUTER_KEY` from the LibreChat service. Leave it empty and chat still works with per-user keys, but uploading files for search won't.

Typical cost: **~$12–20/month** on Railway for the stack, plus the AI API usage you choose. ChatGPT Business is $20 per seat per month (annual; $25 monthly) and Claude Team $20–25 per standard seat — a 10-person team pays $200–250/month before anyone sends a message.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| VectorDB | `pgvector/pgvector:pg17` | Database |
| Meilisearch | `getmeili/meilisearch:v1.35.1` | Worker |
| MongoDB | `mongo:8.0` | Database |
| rag-api | `ghcr.io/danny-avila/librechat-rag-api-dev-lite:latest` | Worker |
| LibreChat | [sahilrupani/railway-template-images](https://github.com/sahilrupani/railway-template-images) (root: /librechat) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | VectorDB | rag | Database for file embeddings |
| `POSTGRES_USER` | VectorDB | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | VectorDB | (secret) | Database password (generated) |
| `MEILI_ENV` | Meilisearch | production | Require the key |
| `MEILI_HTTP_ADDR` | Meilisearch | [::]:7700 | Listen on IPv6 for Railway's private network |
| `MEILI_MASTER_KEY` | Meilisearch | - | Meilisearch key (generated) |
| `MEILI_NO_ANALYTICS` | Meilisearch | true | No telemetry |
| `MONGO_URL` | MongoDB | - | Private connection string used by LibreChat |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | MongoDB root password (generated) |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | MongoDB root user |
| `DB_HOST` | rag-api | - | Private address of the VectorDB service (pgvector Postgres), filled in automatically. |
| `DB_PORT` | rag-api | 5432 | Port of the pgvector database. Leave it at 5432. |
| `RAG_HOST` | rag-api | :: | Network address the file-search API binds to; :: listens on Railway's private IPv6 network. |
| `RAG_PORT` | rag-api | 8000 | Port the file-search API listens on; reachable only inside the project. |
| `JWT_SECRET` | rag-api | (secret) | Same signing key as the LibreChat service, so the file-search API trusts its requests. |
| `POSTGRES_DB` | rag-api | - | pgvector Postgres database name from the VectorDB service, filled in automatically. |
| `POSTGRES_USER` | rag-api | (secret) | pgvector Postgres user from the VectorDB service, filled in automatically. |
| `EMBEDDINGS_MODEL` | rag-api | openai/text-embedding-3-small | Model that turns uploaded files into embeddings for search. |
| `POSTGRES_PASSWORD` | rag-api | (secret) | pgvector Postgres password from the VectorDB service, filled in automatically. |
| `RAG_OPENAI_API_KEY` | rag-api | (secret) | Uses the OpenRouter key set on the LibreChat service for creating embeddings. |
| `RAG_OPENAI_BASEURL` | rag-api | https://openrouter.ai/api/v1 | OpenAI-compatible endpoint used for embeddings; set to OpenRouter. |
| `EMBEDDINGS_PROVIDER` | rag-api | openai | Embeddings come from an OpenAI-compatible API. |
| `HOST` | LibreChat | 0.0.0.0 | Network address LibreChat binds to; 0.0.0.0 accepts traffic from Railway's proxy and private network. |
| `PORT` | LibreChat | 3080 | Port LibreChat listens on inside the container; the Railway domain points here. Leave it at 3080. |
| `SEARCH` | LibreChat | true | Lets users search their past conversations. |
| `CREDS_IV` | LibreChat | - | Generated value used with CREDS_KEY to encrypt saved API keys. Never change it once keys are stored. |
| `NO_INDEX` | LibreChat | true | Asks search engines to keep the instance out of results. |
| `CREDS_KEY` | LibreChat | - | Generated key that encrypts the API keys users save. Never change it once keys are stored. |
| `MONGO_URI` | LibreChat | - | MongoDB connection string from the MongoDB service, filled in automatically over the private network. |
| `GOOGLE_KEY` | LibreChat | user_provided | user_provided means each person adds their own Google key in the app. Put a key here to share one. |
| `JWT_SECRET` | LibreChat | (secret) | Generated key that signs login sessions. Keep it unchanged. |
| `MEILI_HOST` | LibreChat | - | Private address of the Meilisearch service, filled in automatically. |
| `ADMIN_EMAIL` | LibreChat | - | Email for the admin account created on first start. Sign in with it and ADMIN_PASSWORD. |
| `RAG_API_URL` | LibreChat | - | Private address of the rag-api service that handles file search. |
| `TRUST_PROXY` | LibreChat | 1 | Trusts Railway's proxy so LibreChat sees real client addresses. |
| `DOMAIN_CLIENT` | LibreChat | - | Public address the browser app is served from, built from the Railway domain. |
| `DOMAIN_SERVER` | LibreChat | - | Public address of the LibreChat API, used in links and sign-in redirects. |
| `LIBRECHAT_URL` | LibreChat | - | Open this address and sign in with ADMIN_EMAIL and ADMIN_PASSWORD. |
| `ADMIN_PASSWORD` | LibreChat | (secret) | Generated password for the admin account; copy it from here to sign in. |
| `OPENAI_API_KEY` | LibreChat | (secret) | user_provided means each person adds their own OpenAI key in the app. Put a key here to share one. |
| `OPENROUTER_KEY` | LibreChat | - | Optional: an OpenRouter key shared by everyone for chat and file search. |
| `MEILI_MASTER_KEY` | LibreChat | - | Shared with the Meilisearch service so both use the same value; filled in automatically. |
| `ALLOW_EMAIL_LOGIN` | LibreChat | (secret) | Allows signing in with email and password. |
| `ANTHROPIC_API_KEY` | LibreChat | (secret) | user_provided means each person adds their own Anthropic key in the app. Put a key here to share one. |
| `ALLOW_REGISTRATION` | LibreChat | false | Public sign-up. Off, so only the admin can add people; turn on later if you want. |
| `ALLOW_SOCIAL_LOGIN` | LibreChat | (secret) | Sign-in with Google, GitHub and others. Off until you configure a provider. |
| `JWT_REFRESH_SECRET` | LibreChat | (secret) | Generated key that signs session refresh tokens. Keep it unchanged. |
| `LIBRECHAT_DATA_DIR` | LibreChat | /data | Folder on the volume for uploads, generated images and logs. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip_all`
- **Volume:** `/data/db`
- **Start command:** `/bin/sh -c 'export RAG_OPENAI_API_KEY="${RAG_OPENAI_API_KEY:-not-set}"; exec python main.py'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** librechat, ai-chat, chatgpt, rag, openrouter, mongodb · **Languages:** Shell, Dockerfile, JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/librechat-self-hosted)
