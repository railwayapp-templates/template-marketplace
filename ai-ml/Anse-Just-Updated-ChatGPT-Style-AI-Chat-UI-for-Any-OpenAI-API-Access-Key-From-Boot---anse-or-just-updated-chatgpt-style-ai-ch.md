# Deploy Anse | (Just Updated) ChatGPT-Style AI Chat UI for Any OpenAI API, Access Key From Boot on Railway

Anse ChatGPT-style AI chat UI for OpenAI-compatible APIs, key on server

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/anse-or-just-updated-chatgpt-style-ai-ch)

## About

**Built for an LLM agent to deploy and use.** The deploy form has one field, your own LLM API key. Everything else is generated at deploy time, and the contract below lists every address, variable name and one script that checks the service and sends a chat message through it.

Anse is an open-source (MIT) ChatGPT-style web chat client. It talks to OpenAI or any OpenAI-compatible endpoint (OpenRouter, Ollama, vLLM, LiteLLM), keeps conversations in the browser, and installs as a progressive web app on desktop and phone.

This template runs one service: Anse (pinned to one upstream commit) in a small wrapper image, pinned by digest, with no volume because conversations are stored in the browser. Upstream has no authentication, and its server route calls whatever endpoint and key the request body names, so a public deploy of the stock image is an open relay for your LLM key. The wrapper puts one access key in front of every route except `GET /api/health`, pins the upstream to your `LLM_BASE_URL` and `LLM_API_KEY` so the browser never holds the key, and only exposes the OpenAI-compatible provider. The access key is `ANSE_PASSWORD`, generated for you at deploy time. The wrapper listens on Railway's injected `PORT` on IPv4 and IPv6, so the public domain and the private network both work. The LLM endpoint defaults to OpenAI (`https://api.openai.com`, model `gpt-4o`); `LLM_BASE_URL` (without `/v1`) and `LLM_MODEL` can be added as variables to point at OpenRouter, Ollama or any other OpenAI-compatible server.

### Agent contract

- Public URL: `ANSE_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). It serves the chat UI at `/` and the chat relay at `/api/handle/provider-openai`.
- Private URL: `http://anse.railway.internal:8080` (also `ANSE_PRIVATE_URL`).
- Credentials: `ANSE_PASSWORD` (generated, 32 characters; the Basic username is `admin`) and `LLM_API_KEY` (yours, the only field the deploy form asks for).
- Auth: any one of `Authorization: Bearer $ANSE_PASSWORD`, `X-API-Key: $ANSE_PASSWORD`, or HTTP Basic `admin:$ANSE_PASSWORD` (the browser prompts for this one).
- Health: `GET /api/health` returns 200 without credentials.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| anse | `ghcr.io/bon5co/anse:0.1.0@sha256:a5efa7fcd55afc7ade5a9d0732ee41b3fc53ab081ad734d30791e7411cfcdc2b` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `LLM_API_KEY` | (secret) |
| `ANSE_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/anse-or-just-updated-chatgpt-style-ai-ch)
