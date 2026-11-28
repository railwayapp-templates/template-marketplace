# Deploy Chroma 1.5 Vector Database on Railway

Chroma vector database for RAG and embeddings, behind token auth.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chroma-15-vector-database)

## About

Chroma is an open-source vector database for AI applications: it stores embeddings with documents and metadata and answers similarity searches for retrieval-augmented generation (RAG), semantic search and agent memory. This community template runs Chroma 1.5 on a persistent volume behind a small gateway that requires an API token, so the database is never open to the internet.

Chroma's 1.x server is fast and simple, but it has no built-in authentication: a Chroma service with a public domain lets anyone read, change or delete your collections. This template keeps Chroma on Railway's private network and puts a Caddy gateway in front of it with a public HTTPS domain. The gateway accepts requests only with the generated token, sent exactly the way Chroma's own Python and JavaScript clients send it, and passes everything else through unchanged. Apps inside the same Railway project can talk to Chroma directly over the private network. Data lives on a volume and survives redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Chroma Gateway | [baranberkay96/chromadb-railway](https://github.com/baranberkay96/chromadb-railway) (branch: main) (root: /services/gateway) | Web service |
| Chroma | `chromadb/chroma:1.5.9` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Chroma Gateway | 8080 | Port the gateway listens on (public HTTPS domain). |
| `CHROMA_URL` | Chroma Gateway | - | Public Chroma URL for clients outside Railway (with the token). |
| `CHROMA_UPSTREAM` | Chroma Gateway | - | Chroma on the private network (host:port). |
| `CHROMA_AUTH_TOKEN` | Chroma Gateway | (secret) | API token, generated at deploy. Clients send it as 'Authorization: Bearer {token}' or 'X-Chroma-Token: {token}'. Under 16 characters locks the gateway. |
| `CHROMA_PRIVATE_URL` | Chroma Gateway | - | Direct private URL for apps in this project (no token needed on the private network). |
| `PORT` | Chroma | 8000 | Port Chroma listens on (private network only; the healthcheck uses it). |
| `CHROMA_PORT` | Chroma | - | Chroma's own port setting (config key port). |
| `CHROMA_PERSIST_PATH` | Chroma | /data | Where Chroma keeps its SQLite catalog and HNSW index files (the volume). |
| `CHROMA_LISTEN_ADDRESS` | Chroma | :: | Listen on IPv4 and IPv6 (Railway's private DNS returns both). |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/v2/heartbeat`
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** chroma, chromadb, vector-database, embeddings, rag · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/chroma-15-vector-database)
