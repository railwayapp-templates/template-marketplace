# Deploy Vector Knowledge Base API on Railway

Index docs & run semantic search — FastAPI, Qdrant, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vector-knowledge-base-api)

## About

A production-ready API for semantic search and AI knowledge bases. Index documents, generate embeddings, and retrieve relevant context by meaning rather than keywords. Built with FastAPI, Qdrant and PostgreSQL, it embeds locally with fastembed so it needs no external API key, and switches to OpenAI by setting one variable.

This template provisions a complete semantic search stack: a FastAPI app, a Qdrant vector database, and PostgreSQL for document metadata. Railway handles provisioning, secret generation and private networking, so the API reaches Qdrant and Postgres over the project's internal network and nothing but the API is exposed.

The deploy asks for nothing. On first boot the API runs its migrations, creates the Qdrant collection, and is ready to index and search. Embeddings run in-process via fastembed, with the model baked into the image so the first query does not wait on a download. Setting `OPENAI_API_KEY` switches embedding to OpenAI instead. Volumes keep vectors and metadata across redeploys, and the API refuses to start if the configured embedding dimensions disagree with an existing collection, rather than writing vectors it cannot search.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres for vector index | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| vector index | [acewebs/fastapi-qdrant-starter](https://github.com/acewebs/fastapi-qdrant-starter) | Web service |
| qdrant for vector index | `qdrant/qdrant:v1.20.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | postgres for vector index | railway | Default database created when image is started. |
| `DATABASE_URL` | postgres for vector index | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | postgres for vector index | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | postgres for vector index | (secret) | Password to connect to DB |
| `PORT` | vector index | 8000 | Port the API listens on. Private-network callers use it, and clearing it makes Railway's proxy target 8080 while the app still listens on 8000. |
| `DEBUG` | vector index | false | Set to true to echo every SQL statement into the logs. |
| `API_KEY` | vector index | (secret) | Key required in the X-API-Key header on every /api/v1 request. Clearing it leaves the API open to anyone. |
| `APP_NAME` | vector index | Vector Knowledge Base API | Name shown on the OpenAPI docs at /docs. |
| `LOG_LEVEL` | vector index | info | Log verbosity: debug, info, warning or error. |
| `QDRANT_URL` | vector index | - | Qdrant endpoint on the project's private network. Traffic never leaves the project. |
| `CORS_ORIGINS` | vector index | http://localhost:3000 | Comma separated browser origins allowed to call the API. Irrelevant when the caller is a server. |
| `DATABASE_URL` | vector index | - | Postgres connection string for document metadata, taken from the bundled Postgres service. |
| `EMBED_ENGINE` | vector index | auto | Picks OpenAI when OPENAI_API_KEY is set and fastembed otherwise. Set fastembed or openai to force one. |
| `OPENAI_MODEL` | vector index | text-embedding-3-large | OpenAI embedding model, used when OPENAI_API_KEY is set. |
| `EMBEDDING_DIM` | vector index | 384 | Vector size of EMBEDDING_MODEL. If it disagrees with an existing collection the API refuses to start rather than writing vectors it cannot search. |
| `OPENAI_API_KEY` | vector index | (secret) | OpenAI API key. Setting it switches embedding to OpenAI; leave empty to embed locally with no external calls. |
| `QDRANT_API_KEY` | vector index | (secret) | API key for Qdrant, taken from the bundled Qdrant service. |
| `EMBEDDING_MODEL` | vector index | BAAI/bge-small-en-v1.5 | Local embedding model, used when the engine is fastembed. This one ships inside the image; any other downloads on first use. |
| `OPENAI_DIMENSIONS` | vector index | 1024 | Vector size requested from OpenAI. Same collection rule as EMBEDDING_DIM applies. |
| `QDRANT_COLLECTION` | vector index | documents | Qdrant collection holding the vectors. Point this at a new name to reindex from scratch. |
| `PORT` | qdrant for vector index | 6333 | Port Railway's proxy and healthchecks target. Qdrant serves HTTP on 6333 and ignores PORT itself, so leave this as is. |
| `QDRANT__LOG_LEVEL` | qdrant for vector index | INFO | Log verbosity: TRACE, DEBUG, INFO, WARN or ERROR. |
| `QDRANT__SERVICE__API_KEY` | qdrant for vector index | (secret) | API key required on every Qdrant request, generated once per deploy. The API service reads it over the private network. |
| `QDRANT__TELEMETRY_DISABLED` | qdrant for vector index | true | Stops Qdrant reporting anonymised usage telemetry to its vendor. |
| `QDRANT__STORAGE__SNAPSHOTS_PATH` | qdrant for vector index | /qdrant/storage/snapshots | Keeps collection snapshots on the mounted volume. Qdrant's default snapshots path sits outside it and is lost on redeploy. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/readyz`
- **Volume:** `/qdrant/storage`

**Category:** Starters · **Languages:** Python, Shell, Mako, Dockerfile

[View on Railway →](https://railway.com/deploy/vector-knowledge-base-api)
