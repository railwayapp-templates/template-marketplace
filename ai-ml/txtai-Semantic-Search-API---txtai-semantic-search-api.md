# Deploy txtai Semantic Search API on Railway

Semantic search and embeddings API with token auth and a persistent index

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/txtai-semantic-search-api)

## About

txtai is an open source embeddings database by NeuML. Send it documents over a REST API and it builds a vector index with full text content storage, so your apps can run semantic search, similarity and SQL style queries without a separate vector database.

This template runs the official `neuml/txtai-cpu:9.15.0` image as a single service with uvicorn on port 8000. On every boot it writes a txtai config that enables a writable embeddings index with content storage, using `sentence-transformers/all-MiniLM-L6-v2` by default. The index and the Hugging Face model cache both live on one Railway volume at `/data`, so documents survive redeploys and the model downloads only once. Token auth is on from the first deploy: every API call needs `Authorization: Bearer `.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| txtai | `neuml/txtai-cpu:9.15.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Port uvicorn listens on and Railway healthchecks probe. Keep at 8000 (the public domain targets 8000). |
| `HF_HOME` | /data/huggingface | Hugging Face cache directory on the volume, so the model is downloaded once and survives redeploys. |
| `TXTAI_API_TOKEN` | (secret) | API token. Call every endpoint with the header Authorization: Bearer <this value>. The start command passes its SHA-256 hash to txtai as TOKEN, which is what txtai compares against. Rotate by changing it and redeploying. |
| `EMBEDDINGS_MODEL` | sentence-transformers/all-MiniLM-L6-v2 | Hugging Face embeddings model written into the generated txtai config on boot. Only used when the index is first created; an existing index on the volume keeps the model it was built with. |
| `TOKENIZERS_PARALLELISM` | (secret) | Optional. Silences Hugging Face tokenizers fork warnings under uvicorn. |

## Configuration

- **Start command:** `sh -c 'set -e; mkdir -p /data/index /data/huggingface; printf "writable: true\npath: /data/index\nembeddings:\n  path: %s\n  content: true\n" "$EMBEDDINGS_MODEL" > /app/config.yml; export CONFIG=/app/config.yml; TOKEN="$(printf %s "$TXTAI_API_TOKEN" | sha256sum | cut -d " " -f 1)"; export TOKEN; exec uvicorn --host 0.0.0.0 --port "$PORT" txtai.api:app'`
- **Healthcheck:** `/openapi.json`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/txtai-semantic-search-api)
