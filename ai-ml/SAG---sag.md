# Deploy SAG on Railway

Open-source RAG knowledge base with SAG retrieval and a chat web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sag)

## About

[SAG](https://github.com/Zleap-AI/SAG) by Zleap AI is an open-source knowledge base built around its own retrieval architecture (SAG). Upload documents, let it extract chunks, entities and events, and chat with your knowledge through a web UI or the API, for humans and agents alike.

This template runs the official SAG stack built from the GitHub repository:

- **api**: FastAPI backend (port 8000) with SQLite metadata and an embedded LanceDB vector store
- **web**: Next.js web UI (port 3000) that talks to the api over its public domain
- **Volume** on the api at /data holding the database, vectors and uploaded files
- **Generated secrets**: the JWT signing key and the Fernet key that encrypts API keys saved in the UI
- **Auth**: password mode with registration closed; only the first account can be created and it becomes the admin

**After deploy:**

1. Open the web service URL right away and create your account. The first account becomes the admin and registration closes after it, so do this before sharing the URL.
2. Add your LLM and embedding API keys, either in the app's Settings page or as SAG_LLM_API_KEY and SAG_EMBEDDING_API_KEY on the api service. Defaults point to OpenAI (gpt-4.1-mini and text-embedding-3-small); any OpenAI-compatible endpoint works by changing the base URLs and model names.
3. Create a knowledge base, upload documents, and start chatting.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| web | [Zleap-AI/SAG](https://github.com/Zleap-AI/SAG) (branch: main) (root: /apps/web) | Web service |
| api | [Zleap-AI/SAG](https://github.com/Zleap-AI/SAG) (branch: main) (root: /apps/api) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | web | 3000 | Port the web server listens on. |
| `HOSTNAME` | web | 0.0.0.0 | Bind address for Next.js. |
| `NEXT_PUBLIC_API_BASE` | web | - | Public API URL, inlined into the web bundle at build time. |
| `NEXT_PUBLIC_ENABLE_WINDOW_SCALING` | web | true | In-page window scaling. |
| `PORT` | api | 8000 | Port the API listens on. |
| `SAG_DEBUG` | api | false | Disable debug logging. |
| `SAG_DATA_DIR` | api | /data/engine | LanceDB vector and engine data on the volume. |
| `SAG_TIMEZONE` | api | UTC | Display timezone. |
| `SAG_AUTH_MODE` | api | password | Email and password login. Do not use "local" (no password). |
| `SAG_LLM_MODEL` | api | gpt-4.1-mini | Chat and extraction model name. |
| `SAG_SECRET_KEY` | api | (secret) | JWT signing secret, generated per deploy. |
| `SAG_UPLOAD_DIR` | api | /data/uploads | Uploaded files on the volume. |
| `SAG_ENVIRONMENT` | api | prod | Production mode; refuses to boot with the known default secret key. |
| `SAG_LLM_API_KEY` | api | (secret) | Optional LLM API key; can also be set later in the Settings page. |
| `SAG_CORS_ORIGINS` | api | - | Browser origin allowed to call the API (the web service). |
| `SAG_DATABASE_URL` | api | sqlite+aiosqlite:////data/sag.db | Metadata database (SQLite on the volume). |
| `SAG_LLM_BASE_URL` | api | https://api.openai.com/v1 | OpenAI-compatible LLM base URL. Can be changed later in Settings. |
| `SAG_LLM_PROVIDER` | api | openai | LLM protocol (OpenAI-compatible). |
| `SAG_SAG_LANGUAGE` | api | en | Engine prompt language (en or zh). |
| `SAG_CLIENT_WEB_URL` | api | - | Public URL of the web UI. |
| `SAG_DSH_PUBLIC_URL` | api | - | Public API URL advertised to integrations. |
| `SAG_DOCUMENT_PARSER` | api | markitdown | Local document parsing (no external MinerU service needed). |
| `SAG_EMBEDDING_MODEL` | api | text-embedding-3-small | Embedding model name. |
| `SAG_CLIENT_PUBLIC_URL` | api | - | Public URL of this API. |
| `SAG_EMBEDDING_API_KEY` | api | (secret) | Optional embedding API key; can also be set later in Settings. |
| `SAG_ALLOW_REGISTRATION` | api | false | Only the first visitor can register (becomes admin); later sign-ups are refused. |
| `SAG_EMBEDDING_BASE_URL` | api | https://api.openai.com/v1 | OpenAI-compatible embedding base URL. |
| `SAG_SAG_VECTOR_PROVIDER` | api | lancedb | Embedded vector store. |
| `SAG_EMBEDDING_SCHEMA_DIMENSIONS` | api | 1536 | Vector size; must match the embedding model. Do not change after indexing. |
| `SAG_CHATBOT_CONFIG_ENCRYPTION_KEY` | api | - | Fernet key encrypting API keys saved in the UI (generated; note the trailing = sign is part of the value). |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/v1/system/health`
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python, TypeScript, JavaScript, CSS, HTML, Dockerfile, Makefile

[View on Railway →](https://railway.com/deploy/sag)
