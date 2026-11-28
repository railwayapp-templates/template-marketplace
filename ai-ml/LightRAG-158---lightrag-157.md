# Deploy LightRAG 1.5.8 on Railway

GraphRAG server: LightRAG knowledge graph and vector RAG on pgvector, login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lightrag-157)

## About

LightRAG is an open-source GraphRAG server from HKU. It reads your documents, uses an LLM to build a knowledge graph of entities and relationships, and answers questions by combining graph retrieval with vector search. It has a web UI for uploads, a knowledge graph explorer and a query panel, a REST API, and an Ollama-compatible chat API.

This template runs the official `ghcr.io/hkuds/lightrag` image, pinned to v1.5.8, with PostgreSQL 18 and pgvector 0.8.7. All of LightRAG's data lives in Postgres: documents, chunks and the LLM cache (`PGKVStorage`), vectors with an HNSW index (`PGVectorStorage`), document status, and the knowledge graph itself in plain Postgres tables (`PGTableGraphStorage`, no Apache AGE needed). Nothing is lost on redeploy. The web UI asks for a login with a generated admin password, the API and the Ollama-compatible routes need a generated API key, and Postgres has no public endpoint. You only enter your OpenAI (or OpenAI-compatible) API key at deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:0.8.7-pg18` | Database |
| LightRAG | `ghcr.io/hkuds/lightrag:v1.5.8` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | lightrag | Name of the database created on first start (LightRAG's tables live here) |
| `DATABASE_URL` | Postgres | - | Private connection string for other services in the project (no TLS; Railway's private network is already encrypted) |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser created on first start |
| `PGVECTOR_INIT_SQL` | Postgres | CREATE EXTENSION IF NOT EXISTS vector;
\c template1
CREATE EXTENSION IF NOT EXISTS vector;
 | SQL run once when the data directory is first created: enables the vector extension in the database and in template1 (so new databases get it too) |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password of the database superuser (generated) |
| `HOST` | LightRAG | 0.0.0.0 | Listen address |
| `PORT` | LightRAG | 9621 | Port of the WebUI and API; Railway routes the public domain here |
| `INPUT_DIR` | LightRAG | /data/inputs | Uploaded files on the volume |
| `LLM_MODEL` | LightRAG | gpt-5.4-mini | Chat model used for entity extraction and answers |
| `PROMPT_DIR` | LightRAG | /data/prompts | Custom prompt files on the volume |
| `LLM_BINDING` | LightRAG | openai | LLM provider type. openai works with any OpenAI-compatible API (OpenAI, OpenRouter, Groq, vLLM, LiteLLM...). Other values: azure_openai, gemini, bedrock, ollama |
| `WEBUI_TITLE` | LightRAG | LightRAG | Name shown in the WebUI header, login page and browser tab |
| `WORKING_DIR` | LightRAG | /data/rag_storage | Working directory on the volume |
| `TOKEN_SECRET` | LightRAG | (secret) | Secret that signs WebUI login tokens (JWT). Generated; LightRAG refuses to start with the default one |
| `AUTH_ACCOUNTS` | LightRAG | - | WebUI accounts as user:password pairs, comma-separated. Built from ADMIN_USERNAME and ADMIN_PASSWORD; add more pairs for more users |
| `EMBEDDING_DIM` | LightRAG | 1536 | Vector size of the embedding model (1536 for text-embedding-3-small, 3072 for text-embedding-3-large). Fixed after the first upload |
| `POSTGRES_HOST` | LightRAG | - | Postgres host on the private network |
| `POSTGRES_PORT` | LightRAG | 5432 | Postgres port |
| `POSTGRES_USER` | LightRAG | (secret) | Postgres user |
| `ADMIN_PASSWORD` | LightRAG | (secret) | WebUI login password (generated, letters and digits). Read it here after deploy |
| `ADMIN_USERNAME` | LightRAG | (secret) | WebUI login user name |
| `EMBEDDING_MODEL` | LightRAG | text-embedding-3-small | Embedding model. Choose it before the first upload: changing it later means re-indexing everything |
| `WHITELIST_PATHS` | LightRAG | /health | Paths open without login. Only /health, so the Ollama-compatible /api/* routes need the API key too (upstream default leaves them open) |
| `LIGHTRAG_API_KEY` | LightRAG | (secret) | API key for the REST API and the Ollama-compatible API. Send it as the X-API-Key header (generated) |
| `LLM_BINDING_HOST` | LightRAG | https://api.openai.com/v1 | Base URL of the LLM API. For OpenRouter use https://openrouter.ai/api/v1 |
| `SUMMARY_LANGUAGE` | LightRAG | English | Language of extracted entities, summaries and answers |
| `EMBEDDING_BINDING` | LightRAG | openai | Embedding provider type (openai = any OpenAI-compatible API) |
| `POSTGRES_DATABASE` | LightRAG | - | Postgres database |
| `POSTGRES_PASSWORD` | LightRAG | (secret) | Postgres password |
| `RERANK_BY_DEFAULT` | LightRAG | false | No reranker is configured, so queries skip reranking (set RERANK_BINDING and its variables to add one, then remove this) |
| `LIGHTRAG_KV_STORAGE` | LightRAG | PGKVStorage | Key-value store (documents, chunks, LLM cache) |
| `LLM_BINDING_API_KEY` | LightRAG | (secret) | API key of your LLM provider (required). Also used for embeddings unless you change EMBEDDING_BINDING_API_KEY |
| `EMBEDDING_BINDING_HOST` | LightRAG | https://api.openai.com/v1 | Base URL of the embedding API |
| `LIGHTRAG_GRAPH_STORAGE` | LightRAG | PGTableGraphStorage | Knowledge graph store: plain Postgres tables, no Apache AGE needed |
| `LIGHTRAG_VECTOR_STORAGE` | LightRAG | PGVectorStorage | Vector store (pgvector in Postgres) |
| `EMBEDDING_BINDING_API_KEY` | LightRAG | (secret) | API key for embeddings. Defaults to the LLM key |
| `ENTITY_EXTRACTION_USE_JSON` | LightRAG | true | Ask the LLM for JSON during entity extraction (more reliable, upstream recommendation) |
| `POSTGRES_VECTOR_INDEX_TYPE` | LightRAG | HNSW_HALFVEC | pgvector index. HNSW_HALFVEC stores half-precision vectors and supports up to 4000 dimensions (plain HNSW stops at 2000) |
| `LIGHTRAG_DOC_STATUS_STORAGE` | LightRAG | PGDocStatusStorage | Document processing status store |

## Configuration

- **Start command:** `/bin/sh -c "printenv PGVECTOR_INIT_SQL > /docker-entrypoint-initdb.d/10-vector.sql && exec docker-entrypoint.sh postgres"`
- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/lightrag-157)
