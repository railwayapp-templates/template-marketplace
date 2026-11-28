# Deploy LightRAG Server on Railway

Graph RAG server with web UI, login on, and all storage in PostgreSQL

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lightrag-server)

## About

[LightRAG](https://github.com/HKUDS/LightRAG) is an open-source retrieval-augmented generation server from the HKU Data Intelligence Lab. It turns your documents into a knowledge graph of entities and relationships plus a vector index, and answers questions from both. It ships a web UI for uploading documents, exploring the graph and querying, a REST API, and an Ollama-compatible chat API.

This template runs LightRAG 1.5.7 with every storage backend in one private PostgreSQL 18 database with pgvector: documents, chunks, the LLM cache, vectors, document status, and the knowledge graph in plain tables (no Apache AGE extension needed). LightRAG is the only public service. PostgreSQL has a 5 GB volume, and LightRAG keeps uploaded files on its own 5 GB volume.

Login is on from the first boot. The template generates an admin password, a token-signing secret and an API key, and closes the Ollama-compatible routes that upstream leaves open by default. A start check refuses to run LightRAG with weak or missing credentials. Enter your LLM provider key when you deploy; OpenAI works with the defaults, and any OpenAI-compatible API, Azure OpenAI, Gemini, Bedrock or Ollama can be configured.

After deployment, open the LightRAG domain and sign in as `admin` with the `LIGHTRAG_ADMIN_PASSWORD` variable. API clients send the `LIGHTRAG_API_KEY` variable as the `X-API-Key` header.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:0.8.7-pg18@sha256:38681dc6eaf55308e2a4c6de392d131652dcfac70e1263e35cd9b5ea3fe39782` | Database |
| LightRAG | `ghcr.io/hkuds/lightrag:v1.5.7@sha256:5bdbd524931b011df246fe20888d110cef691e6804c12cde636a2b746d7de27e` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | lightrag | Database created on first boot. |
| `POSTGRES_USER` | Postgres | (secret) | PostgreSQL superuser name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated PostgreSQL password (letters and digits). |
| `HOST` | LightRAG | 0.0.0.0 | Listen address. |
| `PORT` | LightRAG | 9621 | LightRAG API and web UI port. |
| `INPUT_DIR` | LightRAG | /data/inputs | Uploaded files, kept on the LightRAG volume after parsing. |
| `LLM_MODEL` | LightRAG | gpt-5.4-mini | Chat model for entity extraction and answers. |
| `LLM_BINDING` | LightRAG | openai | LLM provider type: openai (any OpenAI-compatible API), azure_openai, ollama, gemini, bedrock and others. |
| `WORKING_DIR` | LightRAG | /data/rag_storage | Working directory on the LightRAG volume. |
| `TOKEN_SECRET` | LightRAG | (secret) | Generated key that signs login tokens. Changing it signs everyone out. |
| `AUTH_ACCOUNTS` | LightRAG | - | Web UI accounts as user:password pairs, comma-separated. Each password needs 16+ characters or a {bcrypt} hash. |
| `EMBEDDING_DIM` | LightRAG | 1536 | Embedding vector size; must match EMBEDDING_MODEL. |
| `POSTGRES_HOST` | LightRAG | - | Private PostgreSQL host. |
| `POSTGRES_PORT` | LightRAG | 5432 | PostgreSQL port. |
| `POSTGRES_USER` | LightRAG | (secret) | PostgreSQL user. |
| `EMBEDDING_MODEL` | LightRAG | text-embedding-3-small | Embedding model. Choose it before inserting documents; changing it later needs a re-index. |
| `WHITELIST_PATHS` | LightRAG | /health | Routes open without login. The start guard requires /health, which keeps the Ollama-compatible /api routes protected. |
| `LIGHTRAG_API_KEY` | LightRAG | (secret) | Generated API key. API clients send it as the X-API-Key header. |
| `LLM_BINDING_HOST` | LightRAG | https://api.openai.com/v1 | LLM API base URL. |
| `EMBEDDING_BINDING` | LightRAG | openai | Embedding provider type. |
| `POSTGRES_DATABASE` | LightRAG | - | PostgreSQL database. |
| `POSTGRES_PASSWORD` | LightRAG | (secret) | PostgreSQL password. |
| `LIGHTRAG_KV_STORAGE` | LightRAG | PGKVStorage | Key-value storage (documents, chunks, LLM cache). The start guard requires PGKVStorage. |
| `LLM_BINDING_API_KEY` | LightRAG | (secret) | Your LLM provider API key (required). |
| `EMBEDDING_BINDING_HOST` | LightRAG | https://api.openai.com/v1 | Embedding API base URL. |
| `LIGHTRAG_GRAPH_STORAGE` | LightRAG | PGTableGraphStorage | Knowledge graph storage. The start guard requires PGTableGraphStorage (plain PostgreSQL tables). |
| `LIGHTRAG_ADMIN_PASSWORD` | LightRAG | (secret) | Generated password for the admin web UI login (user admin). |
| `LIGHTRAG_VECTOR_STORAGE` | LightRAG | PGVectorStorage | Vector storage. The start guard requires PGVectorStorage (pgvector). |
| `POSTGRES_MAX_CONNECTIONS` | LightRAG | 12 | LightRAG's PostgreSQL connection pool size. |
| `EMBEDDING_BINDING_API_KEY` | LightRAG | (secret) | Embedding API key. Defaults to the LLM key. |
| `LIGHTRAG_DOC_STATUS_STORAGE` | LightRAG | PGDocStatusStorage | Document processing status storage. The start guard requires PGDocStatusStorage. |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -ec 'printf %s "IiIiRmFpbC1jbG9zZWQgc3RhcnQgZ3VhcmQgZm9yIHRoZSBMaWdodFJBRyBzZXJ2aWNlLgoKVGhlIFJhaWx3YXkgc3RhcnQgY29tbWFuZCBlbWJlZHMgdGhpcyBmaWxlIGFzIGJhc2U2NCwgZGVjb2RlcyBpdCBhbmQgcnVucyBpdCB3aXRoIHRoZSBpbWFnZSdzIFB5dGhvbgpiZWZvcmUgaGFuZGluZyBvdmVyIHRvIHRoZSB1cHN0cmVhbSBlbnRyeXBvaW50LiBJdCBleGl0cyA2NCwgd2l0aG91dCBwcmludGluZyBhbnkgdmFsdWUsIHVubGVzczoKCi0gQVVUSF9BQ0NPVU5UUyBob2xkcyBvbmUgb3IgbW9yZSB3ZWxsLWZvcm1lZCB1c2VyOnBhc3N3b3JkIHBhaXJzLCBlYWNoIHBhc3N3b3JkIDE2IG9yIG1vcmUKICBjaGFyYWN0ZXJzIG9yIGEge2JjcnlwdH0gaGFzaCAodXBzdHJlYW0gbG9ncyBtYWxmb3JtZWQgZW50cmllcywgcGFzc3dvcmRzIGluY2x1ZGVkLCBzbyB0aGV5IGFyZQogIHJlZnVzZWQgaGVyZSBmaXJzdCk7Ci0gVE9LRU5fU0VDUkVUIGlzIDMyIG9yIG1vcmUgY2hhcmFjdGVycyBhbmQgbm90IHVwc3RyZWFtJ3MgcHVibGljIGRlZmF1bHQ7Ci0gTElHSFRSQUdfQVBJX0tFWSBpcyAzMiBvciBtb3JlIGNoYXJhY3RlcnM7Ci0gV0hJVEVMSVNUX1BBVEhTIGlzIGV4YWN0bHkgL2hlYWx0aCAodXBzdHJlYW0ncyBkZWZhdWx0IGFsc28gbGVhdmVzIHRoZSBPbGxhbWEtY29tcGF0aWJsZSAvYXBpLyoKICByb3V0ZXMsIHdoaWNoIGNhbGwgdGhlIExMTSBhbmQgcmVhZCB0aGUga25vd2xlZGdlIGJhc2UsIG9wZW4gdG8gYW55b25lKTsKLSB0aGUgZm91ciBzdG9yYWdlIGJhY2tlbmRzIGFyZSB0aGUgUG9zdGdyZVNRTCBpbXBsZW1lbnRhdGlvbnMgdGhpcyB0ZW1wbGF0ZSBwcm92aXNpb25zLgoiIiIKaW1wb3J0IG9zCmltcG9ydCBzeXMKCkRFRkFVTFRfVE9LRU5fU0VDUkVUID0gImxpZ2h0cmFnLWp3dC1kZWZhdWx0LXNlY3JldC1rZXkhIgpTVE9SQUdFID0gewogICAgIkxJR0hUUkFHX0tWX1NUT1JBR0UiOiAiUEdLVlN0b3JhZ2UiLAogICAgIkxJR0hUUkFHX1ZFQ1RPUl9TVE9SQUdFIjogIlBHVmVjdG9yU3RvcmFnZSIsCiAgICAiTElHSFRSQUdfR1JBUEhfU1RPUkFHRSI6ICJQR1RhYmxlR3JhcGhTdG9yYWdlIiwKICAgICJMSUdIVFJBR19ET0NfU1RBVFVTX1NUT1JBR0UiOiAiUEdEb2NTdGF0dXNTdG9yYWdlIiwKfQoKCmRlZiBwcm9ibGVtcyhlbnYpOgogICAgZm91bmQgPSBbXQogICAgYWNjb3VudHMgPSAoZW52LmdldCgiQVVUSF9BQ0NPVU5UUyIpIG9yICIiKS5zdHJpcCgpCiAgICBpZiBub3QgYWNjb3VudHM6CiAgICAgICAgZm91bmQuYXBwZW5kKCJBVVRIX0FDQ09VTlRTIG11c3QgbmFtZSBhdCBsZWFzdCBvbmUgdXNlcjpwYXNzd29yZCBhY2NvdW50IikKICAgIGVsc2U6CiAgICAgICAgZm9yIGluZGV4LCBhY2NvdW50IGluIGVudW1lcmF0ZShhY2NvdW50cy5zcGxpdCgiLCIpLCBzdGFydD0xKToKICAgICAgICAgICAgdXNlcm5hbWUsIHNlcCwgcGFzc3dvcmQgPSBhY2NvdW50LnBhcnRpdGlvbigiOiIpCiAgICAgICAgICAgIGlmIG5vdCBzZXAgb3Igbm90IHVzZXJuYW1lLnN0cmlwKCkgb3Igbm90IHBhc3N3b3JkOgogICAgICAgICAgICAgICAgZm91bmQuYXBwZW5kKGYiQVVUSF9BQ0NPVU5UUyBlbnRyeSB7aW5kZXh9IGlzIG5vdCB1c2VyOnBhc3N3b3JkIikKICAgICAgICAgICAgZWxpZiBub3QgcGFzc3dvcmQuc3RhcnRzd2l0aCgie2JjcnlwdH0iKSBhbmQgbGVuKHBhc3N3b3JkKSA8IDE2OgogICAgICAgICAgICAgICAgZm91bmQuYXBwZW5kKGYiQVVUSF9BQ0NPVU5UUyBlbnRyeSB7aW5kZXh9IG5lZWRzIGEgcGFzc3dvcmQgb2YgMTYgb3IgbW9yZSBjaGFyYWN0ZXJzIG9yIGEge3tiY3J5cHR9fSBoYXNoIikKICAgIHNlY3JldCA9IChlbnYuZ2V0KCJUT0tFTl9TRUNSRVQiKSBvciAiIikuc3RyaXAoKQogICAgaWYgbGVuKHNlY3JldCkgPCAzMiBvciBzZWNyZXQgPT0gREVGQVVMVF9UT0tFTl9TRUNSRVQ6CiAgICAgICAgZm91bmQuYXBwZW5kKCJUT0tFTl9TRUNSRVQgbXVzdCBiZSAzMiBvciBtb3JlIGNoYXJhY3RlcnMgYW5kIG5vdCB0aGUgdXBzdHJlYW0gZGVmYXVsdCIpCiAgICBpZiBsZW4oKGVudi5nZXQoIkxJR0hUUkFHX0FQSV9LRVkiKSBvciAiIikuc3RyaXAoKSkgPCAzMjoKICAgICAgICBmb3VuZC5hcHBlbmQoIkxJR0hUUkFHX0FQSV9LRVkgbXVzdCBiZSAzMiBvciBtb3JlIGNoYXJhY3RlcnMiKQogICAgaWYgZW52LmdldCgiV0hJVEVMSVNUX1BBVEhTIikgIT0gIi9oZWFsdGgiOgogICAgICAgIGZvdW5kLmFwcGVuZCgiV0hJVEVMSVNUX1BBVEhTIG11c3QgYmUgZXhhY3RseSAvaGVhbHRoIikKICAgIGZvciBrZXksIGV4cGVjdGVkIGluIFNUT1JBR0UuaXRlbXMoKToKICAgICAgICBpZiBlbnYuZ2V0KGtleSkgIT0gZXhwZWN0ZWQ6CiAgICAgICAgICAgIGZvdW5kLmFwcGVuZChmIntrZXl9IG11c3QgYmUge2V4cGVjdGVkfSIpCiAgICByZXR1cm4gZm91bmQKCgppZiBfX25hbWVfXyA9PSAiX19tYWluX18iOgogICAgcmVhc29ucyA9IHByb2JsZW1zKG9zLmVudmlyb24pCiAgICBmb3IgcmVhc29uIGluIHJlYXNvbnM6CiAgICAgICAgcHJpbnQoZiJMaWdodFJBRyByZWZ1c2VkIHRvIHN0YXJ0OiB7cmVhc29ufSIsIGZpbGU9c3lzLnN0ZGVycikKICAgIHN5cy5leGl0KDY0IGlmIHJlYXNvbnMgZWxzZSAwKQo=" | base64 -d >/tmp/lightrag-start-guard.py; python /tmp/lightrag-start-guard.py; exec docker-entrypoint.sh python -m lightrag.api.lightrag_server'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/lightrag-server)
