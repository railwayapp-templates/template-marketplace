# Deploy Open WebUI on Railway

Self-hosted ChatGPT-style chat UI for Ollama, OpenAI and local LLMs.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-webui-6)

## About

Open WebUI is a self-hosted chat interface for large language models: conversations, model switching, document chat with RAG, prompt presets and multi-user accounts, in a UI that will feel familiar to anyone who has used ChatGPT. It talks to OpenAI-compatible APIs and to Ollama, so you choose the backend and keep the chat history on your own infrastructure.

Open WebUI is the front end. It does not run models itself — it needs somewhere to send inference requests, and this is the decision to make before you deploy.

**An OpenAI-compatible API** is the straightforward path. Set `OPENAI_API_KEY` and Open WebUI will use it; the same variable works for any provider that speaks the OpenAI protocol, including a LiteLLM or OpenRouter gateway, by pointing the base URL at it.

**Ollama** is the other path. Set `OLLAMA_BASE_URL` at an Ollama instance you run elsewhere. Note that Railway has no GPUs, so running Ollama alongside this on Railway means CPU inference, which is slow enough to be frustrating for anything but the smallest models. Point it at a GPU host instead.

Chat history, user accounts, uploaded documents and the vector index all live in `/app/backend/data`, which this template mounts as a volume, so your conversations survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openwebui-railway | [Amritasha/openwebui-railway](https://github.com/Amritasha/openwebui-railway) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PORT` | 8080 |
| `WEBUI_AUTH` | true |
| `ENABLE_SIGNUP` | true |
| `OPENAI_API_KEY` | (secret) |
| `WEBUI_SECRET_KEY` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/backend/data`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/open-webui-6)
