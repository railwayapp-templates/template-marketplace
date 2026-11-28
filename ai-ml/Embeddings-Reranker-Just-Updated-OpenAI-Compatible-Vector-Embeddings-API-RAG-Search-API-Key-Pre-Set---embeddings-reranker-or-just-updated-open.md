# Deploy Embeddings + Reranker | (Just Updated) OpenAI-Compatible Vector Embeddings API, RAG Search, API Key Pre-Set on Railway

Qwen3 text embeddings and bge reranker API, OpenAI-compatible, RAG, CPU

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/embeddings-reranker-or-just-updated-open)

## About

Qwen3-Embedding-0.6B turns text into 1024-dimension vectors for semantic search and RAG, and BGE-Reranker-v2-m3 re-orders the passages a search returns by how well they answer the question. This template runs both on plain CPU behind one authenticated URL: `/v1/embeddings` is OpenAI-compatible and `/rerank` takes a query plus candidate texts. The weights are inside the image, so the first request is answered from disk.

The image wraps Hugging Face Text Embeddings Inference 1.9.4 (Rust, candle backend, no GPU). Two engine processes run in one container: one serves Qwen3-Embedding-0.6B, one serves bge-reranker-v2-m3, and nginx on the Railway `PORT` routes `/v1/embeddings`, `/embed` and `/tokenize` to the first and `/rerank` to the second. Each engine checks the bearer `API_KEY` itself, and the container refuses to start without a key of at least 16 characters. The entrypoint starts the engines one after the other so loading two models does not stack their memory, and sizes the thread pool from the container's CPU quota instead of the host's core count.

**Measured on Railway, 8 vCPU, fp32:** a single short query embeds in **0.23 s** (median of 10). Batches of 16 to 32 passages embed at about **215 to 250 tokens per second** (64 passages of 100 words: 28.4 s; 32 passages of 400 words: 55.3 s). Reranking one query against 50 passages of 120 words took **19.0 s** and against 64 passages **23.9 s**, so rerank the top 10 to 20 results of a search rather than hundreds. The service was healthy **29 s** after the container started. Memory is **5.5 GB** in steady use and **8.5 GB** at its boot peak (Railway `MEMORY_USAGE_GB`, one-minute averages). Throughput is CPU-bound: it fits query-time embedding and reranking and small indexing jobs, not bulk indexing of millions of documents.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `embeddings` service)
- Private URL: `http://embeddings.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `embeddings` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health`; a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once both models are loaded (nginx starts only after both engines answer)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| embeddings | `ghcr.io/bon5co/embeddings-railway:1.0.0@sha256:5f19d12be63ae17a61714ff73800abd7742cdadd5683026e9df2c9c2a7743733` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/embeddings-reranker-or-just-updated-open)
