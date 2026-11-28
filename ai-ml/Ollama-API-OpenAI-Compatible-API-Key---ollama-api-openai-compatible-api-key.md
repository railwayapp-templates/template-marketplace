# Deploy Ollama API (OpenAI-Compatible, API Key) on Railway

Private Ollama LLM server with an OpenAI-compatible API behind an API key.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ollama-api-openai-compatible-api-key)

## About

Your own LLM API on Railway: Ollama runs open models on CPU on the private network, and a small gateway in front of it exposes an OpenAI-compatible API on a public HTTPS domain that only answers requests with your API key. A 1.5B chat model and an embedding model are pulled on the first start.

Ollama serves open-weight models (Qwen, Llama, Gemma, Mistral and many more) through its native API and an OpenAI-compatible `/v1` API, but it has no authentication of its own, so it must never be exposed directly. This community template keeps Ollama private and puts a Caddy gateway in front that checks `Authorization: Bearer {key}` (or `x-api-key`) on every request and streams tokens as they are generated. Ollama is built CPU-only (the GPU libraries are dropped, so the image is small), its thread pool is sized to the service's CPU quota so generation does not stall on Railway's shared hosts, models live on a volume, and missing models from `OLLAMA_PULL_MODELS` are pulled at start.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ollama | [baranberkay96/ollama-api-railway](https://github.com/baranberkay96/ollama-api-railway) (branch: main) (root: /services/ollama) | Database |
| API Gateway | [baranberkay96/ollama-api-railway](https://github.com/baranberkay96/ollama-api-railway) (branch: main) (root: /services/gateway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Ollama | 11434 | Ollama port for Railway's healthcheck (private). |
| `OLLAMA_HOST` | Ollama | [::]:11434 | Bind address (IPv4 + IPv6), private network only. |
| `OLLAMA_ORIGINS` | Ollama | * | Browser origins Ollama answers (CORS). The gateway still requires the API key. |
| `OLLAMA_KEEP_ALIVE` | Ollama | 15m | Unload a model after this idle time to free RAM (e.g. 5m, 1h, -1 = never). |
| `OLLAMA_NUM_THREAD` | Ollama | - | Optional CPU threads for inference. Empty: this service's CPU quota, at most 8. |
| `OLLAMA_PULL_MODELS` | Ollama | qwen2.5:1.5b,nomic-embed-text:v1.5 | Models pulled at start when missing (comma-separated): a 1 GB chat model and an embedding model. |
| `OLLAMA_NUM_PARALLEL` | Ollama | 1 | Requests one model handles at once; more needs more RAM and CPU. |
| `OLLAMA_KV_CACHE_TYPE` | Ollama | q8_0 | 8-bit KV cache: about half the context memory, little quality loss. |
| `OLLAMA_CONTEXT_LENGTH` | Ollama | 8192 | Default context window (tokens) for requests that do not set one. |
| `OLLAMA_FLASH_ATTENTION` | Ollama | 1 | Flash attention, needed for the quantized KV cache. |
| `OLLAMA_MAX_LOADED_MODELS` | Ollama | 2 | Models kept in RAM at once (chat + embeddings). |
| `PORT` | API Gateway | 8080 | Gateway port; the public domain points here. |
| `API_BASE_URL` | API Gateway | - | OpenAI-compatible base URL to paste into clients (informational). |
| `OLLAMA_API_KEY` | API Gateway | (secret) | API key clients send as 'Authorization: Bearer {key}' (or x-api-key). 24-256 chars. |
| `OLLAMA_UPSTREAM` | API Gateway | - | Ollama on the private network. |

## Configuration

- **Healthcheck:** `/`
- **Volume:** `/root/.ollama`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Tags:** ollama, llm, openai-compatible, api, self-hosted · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/ollama-api-openai-compatible-api-key)
