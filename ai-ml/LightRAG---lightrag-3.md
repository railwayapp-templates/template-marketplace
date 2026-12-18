# Deploy LightRAG on Railway

Deploy and Host LightRAG graph-RAG server with web UI and auth on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lightrag-3)

## About

LightRAG is an open-source graph-based retrieval-augmented generation (RAG) server. It ingests documents, builds a knowledge graph of entities and relations plus vector indexes, and answers questions with naive, local, global and hybrid retrieval through a REST API, an Ollama-compatible API and a web UI. This is an unofficial template that deploys the official LightRAG image (v1.5.8); it is not affiliated with HKUDS.

This template runs LightRAG as one service with a persistent volume:

- **lightrag**: the API server and web UI on port 9621, public, with authentication switched ON. API clients send `X-API-Key: `; the web UI logs in with the `admin` account from `AUTH_ACCOUNTS` (the password is the generated part after `admin:`). Keys and the JWT secret are generated at deploy time; find them in the service variables. `/health` and the `/docs` pages stay open but expose no data.

Storage defaults to local JSON, NanoVectorDB and NetworkX files on the volume at `/app/data`, so there is no database to run. LLM calls and embeddings go to an OpenAI-compatible provider, so the container itself stays small (about 0.3 to 0.5 GB RAM at idle).

You must supply `LLM_BINDING_API_KEY` and `EMBEDDING_BINDING_API_KEY` (the same OpenAI key works for both). You pay your provider directly.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| lightrag | `ghcr.io/hkuds/lightrag:v1.5.8` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOST` | 0.0.0.0 | Network interface the server binds to |
| `PORT` | 9621 | Port the server listens on |
| `INPUT_DIR` | /app/data/inputs | Directory where uploaded documents are stored |
| `LLM_MODEL` | gpt-4o-mini | Chat model used for entity extraction and answers |
| `LLM_BINDING` | openai | LLM provider binding (openai for any OpenAI-compatible API) |
| `WORKING_DIR` | /app/data/rag_storage | Directory for the knowledge graph and vector storage (on the volume) |
| `TOKEN_SECRET` | (secret) | Secret used to sign login tokens (auto-generated) |
| `AUTH_ACCOUNTS` | - | Web UI login as user:password (admin password is auto-generated) |
| `EMBEDDING_DIM` | 1536 | Embedding vector size; do not change after first ingest |
| `EMBEDDING_MODEL` | text-embedding-3-small | Embedding model; do not change after first ingest |
| `LIGHTRAG_API_KEY` | (secret) | API key clients send as X-API-Key (auto-generated) |
| `LLM_BINDING_HOST` | https://api.openai.com/v1 | Base URL of the OpenAI-compatible LLM API |
| `EMBEDDING_BINDING` | openai | Embedding provider binding (openai for any OpenAI-compatible API) |
| `LLM_BINDING_API_KEY` | (secret) | Required: your OpenAI-compatible API key |
| `EMBEDDING_BINDING_HOST` | https://api.openai.com/v1 | Base URL of the OpenAI-compatible embeddings API |
| `EMBEDDING_BINDING_API_KEY` | (secret) | Required: your OpenAI-compatible API key |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/lightrag-3)
