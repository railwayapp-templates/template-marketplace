# Deploy Infinity Embeddings + Reranker API on Railway

Fast CPU embeddings and reranking API with model cache and API key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/infinity-embeddings-reranker-api)

## About

Infinity is a high throughput inference server for embedding, reranking and classification models. Version 3 is written in Rust and serves several Hugging Face models from one process, with an OpenAI compatible `/v1/embeddings` route, a `/rerank` route, token aware dynamic batching, Prometheus metrics and Swagger docs. This template gives you a private embeddings and reranking backend for RAG and search without paying per token.

Hosting Infinity is a single container with a single volume. This template pins the official CPU image `ghcr.io/michaelfeil/infinity_v3:cpu-3.0.1` (234 MB compressed), because the other tags need a GPU and Railway has none. It loads two small models side by side: `BAAI/bge-small-en-v1.5` for 384 dimension embeddings and `cross-encoder/ms-marco-MiniLM-L6-v2` for reranking. `PORT` is pinned to 7997 so Railway's healthcheck reaches `/health`, `INFINITY_HOSTNAME` is `::` so the public domain and other services in your project both reach the server, and the Hugging Face cache sits on a volume mounted at `/data`, so models download once instead of on every redeploy. A generated `INFINITY_API_KEY` protects every inference route by default, while `/health` and `/metrics` stay public for the platform.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Infinity | `ghcr.io/michaelfeil/infinity_v3:cpu-3.0.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 7997 | Listen port. Railway's healthcheck and edge proxy probe $PORT, so it must equal the public domain target port (7997). INFINITY_PORT copies it. |
| `INFINITY_PORT` | - | Port the server binds (--port). References PORT so the two never drift; the image itself defaults to 80 and the binary to 3000. |
| `INFINITY_API_KEY` | (secret) | Bearer token required on every inference route (/v1/embeddings, /embeddings, /rerank, /embed, /v1/models, /info, ...). Send 'Authorization: Bearer <INFINITY_API_KEY>'. /health, /, /ping, /metrics and /docs stay public so Railway's healthcheck works. Clear it only if you also remove the public domain. |
| `INFINITY_HOSTNAME` | :: | Bind address (--hostname). '::' is IPv6 dual stack, so the public domain and other Railway services (infinity.railway.internal:7997) both reach it. Must be an IP literal: anything else silently falls back to IPv4 only 0.0.0.0. Do not remove it: without it the server falls back to the HOSTNAME variable Docker sets to the container id. |
| `INFINITY_MODEL_ID` | BAAI/bge-small-en-v1.5;cross-encoder/ms-marco-MiniLM-L6-v2 | Semicolon separated Hugging Face model ids served side by side (--model-id). Default: BAAI/bge-small-en-v1.5 (embeddings, 384 dims, 133 MB) and cross-encoder/ms-marco-MiniLM-L6-v2 (reranker, 91 MB). With more than one model every request must name its model in the 'model' field. Use one id to serve a single model. This CPU image uses the Candle backend; BERT, XLM-RoBERTa, Nomic and similar encoder models work, very large models do not. |
| `RAYON_NUM_THREADS` | 8 | Optional. CPU threads used for inference. The image ships 8; match it to the vCPUs of your Railway plan to avoid oversubscription. |
| `INFINITY_AUTO_TRUNCATE` | true | Optional. Truncate inputs longer than the model's max sequence length (512 tokens for the defaults) instead of returning an error. |
| `INFINITY_MAX_BATCH_TOKENS` | (secret) | Optional. Total tokens packed into one inference batch, per model. Upstream recommends 8192 for small encoders; it is the main peak memory knob. Lower it to 4096 on a 1 GB plan if the container is OOM killed. |
| `INFINITY_HUGGINGFACE_HUB_CACHE` | /data | Hugging Face cache directory (--huggingface-hub-cache). Must equal the volume mount path (/data) so model weights survive redeploys instead of downloading again on every boot. |
| `INFINITY_MAX_CLIENT_BATCH_SIZE` | 32 | Optional. Maximum number of inputs one request may contain. Requests above this get 413. |
| `INFINITY_MAX_CONCURRENT_REQUESTS` | 512 | Optional. Queue depth per model. Requests beyond this are rejected with 429 instead of queueing forever. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/infinity-embeddings-reranker-api)
