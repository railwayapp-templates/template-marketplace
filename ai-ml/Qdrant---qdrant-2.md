# Deploy Qdrant on Railway

Vector database and similarity search engine with an API key and storage

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/qdrant-2)

## About

[Qdrant](https://github.com/qdrant/qdrant) is an open-source vector database and similarity search engine with a REST and gRPC API, used for semantic search, recommendations and RAG.

This template runs the official `qdrant/qdrant` image with a persistent volume at `/qdrant/storage`, so collections and snapshots survive redeploys. The REST API and web dashboard are served on port 6333. The API is protected: a random API key is generated at deploy time and stored in the service variable `QDRANT__SERVICE__API_KEY`. Open the service Variables tab to read it, then send it in the `api-key` header of every request, or enter it in the dashboard at `/dashboard`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Qdrant | `qdrant/qdrant:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `QDRANT__SERVICE__API_KEY` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/qdrant/storage`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/qdrant-2)
