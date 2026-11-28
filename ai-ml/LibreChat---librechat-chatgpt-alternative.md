# Deploy LibreChat on Railway

Private AI chat for every model, with agents, search and file RAG.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/librechat-chatgpt-alternative)

## About

![LibreChat logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/librechat.svg)

LibreChat is an open source, **ChatGPT-style chat app for every major AI model**, built for teams that want one private place to work with AI. It puts OpenAI, Anthropic, Google, AWS Bedrock, Azure, Mistral, Groq, DeepSeek, OpenRouter and local models behind a single interface, with agents, MCP tools, a code interpreter, artifacts, conversation search and file uploads with retrieval. LibreChat is MIT-licensed and has about 47,000 GitHub stars. This template deploys the complete stack on Railway: the LibreChat app, MongoDB for users and chats, Meilisearch for full-text search, and the RAG API with PostgreSQL and pgvector for document question answering. Embeddings run locally inside the RAG service, so uploaded files don't need an extra embeddings API key. You bring your own model keys and pay providers directly, so there are no per-seat fees. Railway hosting runs roughly $15–35/month for the five services.

---

Teams adopting AI quickly end up with a mix of ChatGPT, Claude and Gemini subscriptions, each with its own history, sharing rules and bill. LibreChat replaces that with one app on your own domain. Everyone signs in once, picks the model that fits the task, and their history stays in a database you control.

**First account is the admin.** There are no default credentials. The app opens on the sign-up page, and the first account you create becomes the administrator. Create it right away, then set `ALLOW_REGISTRATION=false` so no one else can sign up without an invite.

**Bring your own keys.** No model key ships with the template. Add provider keys as variables on the LibreChat service, or let each user enter their own key in the app. Either way, providers bill you directly at their normal API rates.

**Agents and tools.** LibreChat agents combine a model, instructions, files and tools such as web search, the code interpreter, OpenAPI actions and MCP servers. Share agents with your team so everyone uses the same well-tuned assistant.

**Documents with citations.** Upload PDFs, Word files or text, and the RAG API embeds them into pgvector. Ask questions about them in any conversation and get answers grounded in the file.

**Search everything.** Meilisearch indexes your messages, so finding an old answer is a keyword search instead of endless scrolling.

Typical cost: **~$15–35/month** on Railway for the five services at small-team scale, plus model usage. Per-seat AI chat plans charge for every user, whether they use it heavily or not.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| rag-api | `ghcr.io/danny-avila/librechat-rag-api-dev:v0.8.0` | Database |
| meilisearch | `getmeili/meilisearch:v1.35.1` | Database |
| LibreChat | `ghcr.io/danny-avila/librechat:v0.8.7` | Web service |
| MongoDB | `mongo:8.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created on first boot |
| `DATABASE_URL` | Postgres | - | Private connection string, use this from other services |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated superuser password |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public connection string over the TCP proxy, for external tools |
| `PORT` | rag-api | 8000 | Port Railway health-checks |
| `DB_HOST` | rag-api | - | Private Postgres hostname |
| `DB_PORT` | rag-api | 5432 | Postgres port |
| `HF_HOME` | rag-api | /app/hf-cache | Model cache path on volume |
| `RAG_HOST` | rag-api | 0.0.0.0 | Bind address inside the container |
| `RAG_PORT` | rag-api | 8000 | FastAPI listening port |
| `JWT_SECRET` | rag-api | (secret) | Must match LibreChat token secret |
| `POSTGRES_DB` | rag-api | - | Vector store database name |
| `POSTGRES_USER` | rag-api | (secret) | Postgres user |
| `VECTOR_DB_TYPE` | rag-api | pgvector | Use Postgres pgvector backend |
| `COLLECTION_NAME` | rag-api | librechat | Vector collection name |
| `EMBEDDINGS_MODEL` | rag-api | sentence-transformers/all-MiniLM-L6-v2 | Local sentence transformer model |
| `POSTGRES_PASSWORD` | rag-api | (secret) | Postgres password |
| `EMBEDDINGS_PROVIDER` | rag-api | huggingface | Local embeddings, no API key |
| `PORT` | meilisearch | 7700 | Port the health check probes |
| `MEILI_ENV` | meilisearch | production | Disable the bundled dev dashboard |
| `MEILI_MASTER_KEY` | meilisearch | - | Master key for search API access |
| `MEILI_NO_ANALYTICS` | meilisearch | true | Disable Meilisearch telemetry |
| `MEILI_MAX_INDEXING_THREADS` | meilisearch | 2 | Caps thread pool, required on Railway |
| `HOST` | LibreChat | 0.0.0.0 | Bind address inside the container |
| `PORT` | LibreChat | 3080 | HTTP port, matches public target port |
| `SEARCH` | LibreChat | true | Enable conversation and message search |
| `CREDS_IV` | LibreChat | - | Init vector for credential encryption |
| `NODE_ENV` | LibreChat | production | Production runtime mode |
| `NO_INDEX` | LibreChat | true | Block search engine indexing |
| `RAG_PORT` | LibreChat | 8000 | RAG service port for internal calls |
| `CREDS_KEY` | LibreChat | - | Encrypts stored provider credentials |
| `MONGO_URI` | LibreChat | - | Primary datastore, admin auth source |
| `JWT_SECRET` | LibreChat | (secret) | Signs access tokens, keep stable |
| `MEILI_HOST` | LibreChat | - | Private Meilisearch endpoint |
| `RAG_API_URL` | LibreChat | - | Private document embedding endpoint |
| `TRUST_PROXY` | LibreChat | 1 | Trust one reverse proxy hop |
| `DOMAIN_CLIENT` | LibreChat | - | Public front-end URL |
| `DOMAIN_SERVER` | LibreChat | - | Public API URL |
| `MEILI_MASTER_KEY` | LibreChat | - | Shared Meilisearch authentication key |
| `ALLOW_EMAIL_LOGIN` | LibreChat | (secret) | Permit email and password sign-in |
| `ALLOW_REGISTRATION` | LibreChat | true | Open until the first admin exists |
| `ALLOW_SOCIAL_LOGIN` | LibreChat | (secret) | No OAuth providers configured |
| `JWT_REFRESH_SECRET` | LibreChat | (secret) | Signs refresh tokens, keep stable |
| `MEILI_NO_ANALYTICS` | LibreChat | true | Disable Meilisearch telemetry |
| `MIN_PASSWORD_LENGTH` | LibreChat | (secret) | Minimum account password length |
| `ALLOW_PASSWORD_RESET` | LibreChat | (secret) | No mail transport configured |
| `MONGOHOST` | MongoDB | - | Private hostname, reachable only inside the project |
| `MONGOPORT` | MongoDB | 27017 | Standard MongoDB port |
| `MONGOUSER` | MongoDB | - | Convenience alias of the root username |
| `MONGO_URL` | MongoDB | - | Private connection string, no database path — append /<db>?authSource=admin |
| `MONGOPASSWORD` | MongoDB | (secret) | Convenience alias of the root password |
| `MONGO_PUBLIC_URL` | MongoDB | - | Public connection string over the TCP proxy, for external tools |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | Generated root password |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | Root user created on first boot, lives in the admin database |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Volume:** `/app/hf-cache`
- **Volume:** `/meili_data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/client/public/images`
- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip ::,0.0.0.0 --setParameter diagnosticDataCollectionEnabled=false`
- **Volume:** `/data/db`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/librechat-chatgpt-alternative)
