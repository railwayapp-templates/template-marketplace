# Deploy PrivateGPT Docs Q&A + Auth Gateway on Railway

Private docs Q&A API with RAG and citations, behind a login gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/privategpt-docs-qanda-auth-gateway)

## About

PrivateGPT 1.0 is an open source API layer for private AI apps. It handles ingestion, retrieval with citations, agentic RAG, tools and MCP connectors, and exposes a Claude style Messages API. It also ships a workbench UI for chatting with your documents. PrivateGPT does not run models itself. It connects to any OpenAI compatible inference server: OpenAI by default, or your own Ollama, vLLM, llama.cpp or LiteLLM service.

This template runs PrivateGPT as a private service with its built in API auth switched on, behind a Caddy gateway that is the only public service. The gateway puts a basic auth login in front of the workbench and the API and blocks cross site write requests. The vector store (embedded Qdrant), the document store and the skills database all sit on one volume, so documents survive redeploys.

First steps after deploy:

1. Open the gateway URL. Sign in as `admin` with the `UI_PASSWORD` generated on the **privategpt-gateway** service (Variables tab). You land on the workbench at `/ui/`.
2. Upload a document, then ask questions about it. Answers include citations.
3. To use the API, send the same credentials as HTTP Basic auth to the gateway URL, for example `curl -u admin:$UI_PASSWORD https:///v1/models`. Browse the API reference at `/docs`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PrivateGPT | `zylonai/private-gpt:1.0.1` | Database |
| privategpt-gateway | `caddy:2.11-alpine` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | PrivateGPT | 8080 | API, workbench UI and /health listen port. settings.yaml reads PORT and Railway probes $PORT for the healthcheck, so keep it 8080 (the gateway UPSTREAM points here). |
| `PGPT_HOME` | PrivateGPT | /home/worker/app | Data root. The vector store (local_data/qdrant), document store and skills database (local_data/private_gpt) resolve under PGPT_HOME/local_data, which is the volume mount. Do not change. |
| `OPENAI_API_KEY` | PrivateGPT | (secret) | Required. API key for the OpenAI-compatible server in OPENAI_API_BASE. PrivateGPT does not run models itself: at boot it lists that server's /v1/models and fails to start if the default model below is not there. For a keyless server (Ollama, vLLM without auth) enter any placeholder such as none. |
| `PGPT_EMBED_DIM` | PrivateGPT | - | Fallback vector store dimension, follows PGPT_MODELS_EMBEDDING_EMBED_DIM. |
| `OPENAI_API_BASE` | PrivateGPT | https://api.openai.com/v1 | OpenAI-compatible inference server (must implement /v1/chat/completions and /v1/models). Keep the default for OpenAI, or point it at Ollama, vLLM, llama.cpp, LM Studio, OpenRouter or a LiteLLM gateway, including a private Railway URL with its port, for example http://ollama.railway.internal:11434/v1. |
| `PGPT_LLM_DEFAULT` | PrivateGPT | gpt-5.4-mini | Default chat model. It must be in the /v1/models list of OPENAI_API_BASE or the service exits at boot. Change it together with OPENAI_API_BASE if you use a non OpenAI server. |
| `PGPT_CORS_ENABLED` | PrivateGPT | false | Upstream ships CORS with allow_origins * (CVE-2025-4515 class issue). The workbench is served from the same origin, so CORS stays off. Enable only if a browser app on another origin must call the API. |
| `PGPT_PROJECT_ROOT` | PrivateGPT | /home/worker/app | Where settings.yaml and the workbench UI live inside the image. The start command writes settings.override.yaml (turns API auth on) and patches the UI base URL here. Do not change. |
| `PGPT_AUTH_PASSWORD` | PrivateGPT | (secret) | Password for the built in API auth. References the gateway login; change it on the privategpt-gateway service, not here. |
| `PGPT_AUTH_USERNAME` | PrivateGPT | (secret) | Username for the built in API auth. References the gateway login so one credential pair passes both layers; change it on the privategpt-gateway service, not here. |
| `PGPT_WEBFETCH_ENABLED` | PrivateGPT | false | Built in web_fetch tool. Off by default: when on, the model can fetch any URL, including private *.railway.internal services. |
| `PGPT_EMBEDDING_DEFAULT` | PrivateGPT | - | Default embedding model, follows PGPT_MODELS_EMBEDDING_NAME. |
| `OPENAI_EMBEDDING_API_KEY` | PrivateGPT | (secret) | Optional. API key for OPENAI_EMBEDDING_API_BASE. Leave blank to use OPENAI_API_KEY. |
| `OPENAI_EMBEDDING_API_BASE` | PrivateGPT | - | Optional. Separate OpenAI-compatible server for embeddings. Leave blank to use OPENAI_API_BASE. |
| `PGPT_MODELS_EMBEDDING_MODE` | PrivateGPT | openai | Embedding client. openai talks to api.openai.com directly and to any other OPENAI_API_BASE through the OpenAI-compatible client. Do not change. |
| `PGPT_MODELS_EMBEDDING_NAME` | PrivateGPT | text-embedding-3-small | Embedding model used for ingestion and retrieval, as named by the embedding server. Changing it (or its dimension) after documents are ingested requires wiping the vector store on the volume and re-ingesting. |
| `PGPT_MODELS_EMBEDDING_TYPE` | PrivateGPT | embedding | Marks the PGPT_MODELS_EMBEDDING_* group as an embedding model. Do not change. |
| `PGPT_LLM_AUTO_DISCOVER_MODELS` | PrivateGPT | true | Registers every chat model the server lists so the workbench and the API can switch models per request. |
| `PGPT_MODELS_EMBEDDING_EMBED_DIM` | PrivateGPT | 1536 | Vector size of PGPT_MODELS_EMBEDDING_NAME (1536 for text-embedding-3-small, 3072 for text-embedding-3-large, 1024 for mxbai-embed-large). Must be correct before the first ingestion. |
| `PGPT_EMBEDDING_AUTO_DISCOVER_MODELS` | PrivateGPT | false | Kept false on purpose: the vector store takes its dimension from the first registered embedding model, so auto discovery (which registers every embedding model the server lists) can create a collection with the wrong size. The single embedding model is defined by the PGPT_MODELS_EMBEDDING_* variables instead. |
| `PGPT_MODELS_EMBEDDING_CONTEXT_WINDOW` | PrivateGPT | 8191 | Maximum input tokens per chunk for the embedding model (8191 for OpenAI text-embedding-3-*). |
| `PORT` | privategpt-gateway | 8080 | Port the gateway listens on. Railway probes $PORT for /gateway-health and the public domain targets it. |
| `UPSTREAM` | privategpt-gateway | - | Private address of the PrivateGPT service, including its port. |
| `UI_PASSWORD` | privategpt-gateway | (secret) | Generated login password. The PrivateGPT service references it for its own API auth, so changing it here updates both (redeploy both services). |
| `UI_USERNAME` | privategpt-gateway | (secret) | Login for the PrivateGPT workbench and API. Browsers get a basic auth prompt; API clients send Authorization: Basic base64(user:password). |

## Configuration

- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UEdQVF9QUk9KRUNUX1JPT1Q6P1BHUFRfUFJPSkVDVF9ST09UIGlzIHJlcXVpcmVkfSIKOiAiJHtQR1BUX0FVVEhfVVNFUk5BTUU6P1BHUFRfQVVUSF9VU0VSTkFNRSBpcyByZXF1aXJlZH0iCjogIiR7UEdQVF9BVVRIX1BBU1NXT1JEOj9QR1BUX0FVVEhfUEFTU1dPUkQgaXMgcmVxdWlyZWR9IgpST09UPSIkUEdQVF9QUk9KRUNUX1JPT1QiCm1rZGlyIC1wICIkUk9PVC9sb2NhbF9kYXRhIgojIFVwc3RyZWFtIHNldHRpbmdzLnlhbWwgaGFyZGNvZGVzIHNlcnZlci5hdXRoLmVuYWJsZWQ6IGZhbHNlIChubyBlbnYgZXhwYW5zaW9uKSwgc28gdHVybiB0aGUgQVBJCiMgYXV0aCBvbiB0aHJvdWdoIHRoZSBhdXRvLWxvYWRlZCBzZXR0aW5ncy5vdmVycmlkZS55YW1sLiBUaGUgc2VjcmV0IGlzIHRoZSBmdWxsIEF1dGhvcml6YXRpb24KIyBoZWFkZXIsIGJ1aWx0IGZyb20gdGhlIHNhbWUgY3JlZGVudGlhbHMgYXMgdGhlIENhZGR5IGdhdGV3YXksIHNvIG9uZSBsb2dpbiBwYXNzZXMgYm90aCBsYXllcnMuClBHUFRfQVVUSF9TRUNSRVQ9IkJhc2ljICQocHJpbnRmICclczolcycgIiRQR1BUX0FVVEhfVVNFUk5BTUUiICIkUEdQVF9BVVRIX1BBU1NXT1JEIiB8IGJhc2U2NCB8IHRyIC1kICdcbicpIgpleHBvcnQgUEdQVF9BVVRIX1NFQ1JFVApwcmludGYgJyVzXG4nICdzZXJ2ZXI6JyAnICBhdXRoOicgJyAgICBlbmFibGVkOiB0cnVlJyAnICAgIHNlY3JldDogJHtQR1BUX0FVVEhfU0VDUkVUfScgPiAiJFJPT1Qvc2V0dGluZ3Mub3ZlcnJpZGUueWFtbCIKIyBUaGUgbGF1bmNoZXIgcmV3cml0ZXMgdGhpcyBleGFjdCBsaW5lIHRvIGh0dHA6Ly8xMjcuMC4wLjE6JFBPUlQsIHdoaWNoIGEgcmVtb3RlIGJyb3dzZXIgY2Fubm90CiMgcmVhY2guIENoYW5nZSB0aGUgbGluZSBzbyB0aGUgcmV3cml0ZSBtaXNzZXMgYW5kIHRoZSBVSSBrZWVwcyB3aW5kb3cubG9jYXRpb24ub3JpZ2luICh0aGUgZ2F0ZXdheSkuCnNlZCAtaSAnc3xjb25zdCBERUZBVUxUX0JBU0VfVVJMID0gd2luZG93LmxvY2F0aW9uLm9yaWdpbiA9PT0gIm51bGwifGNvbnN0IERFRkFVTFRfQkFTRV9VUkwgPSAod2luZG93LmxvY2F0aW9uLm9yaWdpbiA9PT0gIm51bGwiKXwnICIkUk9PVC91aS9pbmRleC5odG1sIgpncmVwIC1xICdjb25zdCBERUZBVUxUX0JBU0VfVVJMID0gKHdpbmRvdy5sb2NhdGlvbi5vcmlnaW4gPT09ICJudWxsIiknICIkUk9PVC91aS9pbmRleC5odG1sIiB8fCB7IGVjaG8gIlByaXZhdGVHUFQgVUkgYmFzZSBVUkwgcGF0Y2ggZGlkIG5vdCBhcHBseSIgPiYyOyBleGl0IDE7IH0KZXhlYyBwcml2YXRlLWdwdCBzZXJ2ZSAtLWhvc3QgMC4wLjAuMAo= | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/health`
- **Volume:** `/home/worker/app/local_data`
- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7VUlfVVNFUk5BTUU6P1VJX1VTRVJOQU1FIGlzIHJlcXVpcmVkfSIKOiAiJHtVSV9QQVNTV09SRDo/VUlfUEFTU1dPUkQgaXMgcmVxdWlyZWR9Igo6ICIke1VQU1RSRUFNOj9VUFNUUkVBTSBpcyByZXF1aXJlZH0iCkhBU0g9IiQoY2FkZHkgaGFzaC1wYXNzd29yZCAtLXBsYWludGV4dCAiJFVJX1BBU1NXT1JEIikiCmNhdCA+IC9ldGMvY2FkZHkvQ2FkZHlmaWxlIDw8RU9GCnsKCWF1dG9faHR0cHMgb2ZmCglhZG1pbiBvZmYKCXNlcnZlcnMgewoJCXByb3RvY29scyBoMSBoMmMKCX0KfQo6JFBPUlQgewoJQGNyb3Nzc2l0ZSB7CgkJbm90IG1ldGhvZCBHRVQgSEVBRCBPUFRJT05TCgkJaGVhZGVyX3JlZ2V4cCBTZWMtRmV0Y2gtU2l0ZSBeKGNyb3NzLXNpdGV8c2FtZS1zaXRlKSQKCX0KCXJvdXRlIHsKCQlyZXNwb25kIC9nYXRld2F5LWhlYWx0aCAib2siIDIwMAoJCXJlc3BvbmQgQGNyb3Nzc2l0ZSAiQ3Jvc3Mtc2l0ZSByZXF1ZXN0IGJsb2NrZWQiIDQwMwoJCWJhc2ljX2F1dGggewoJCQkkVUlfVVNFUk5BTUUgJEhBU0gKCQl9CgkJcmVkaXIgLyAvdWkvIDMwMgoJCXJldmVyc2VfcHJveHkgJFVQU1RSRUFNCgl9Cn0KRU9GCmV4ZWMgY2FkZHkgcnVuIC0tY29uZmlnIC9ldGMvY2FkZHkvQ2FkZHlmaWxlIC0tYWRhcHRlciBjYWRkeWZpbGUK | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/privategpt-docs-qanda-auth-gateway)
