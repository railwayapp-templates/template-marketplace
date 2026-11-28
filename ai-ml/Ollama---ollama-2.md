# Deploy Ollama on Railway

Ollama and Open WebUI. Nothing to fill in.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ollama-2)

## About

Ollama runs open models. Open WebUI is the chat page in front of it. This template starts both. The deploy form asks for nothing.

Ollama keeps the models and answers the API. Open WebUI is the only service with a public address. The two talk on Railway private networking. Models stay on a volume at `/root/.ollama`. Accounts, chats, and settings stay on a volume at `/data`.

Ollama has no login of its own. Leave it off the public internet. Anyone who can reach a public Ollama can pull models and run them on your bill.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ollama | `ollama/ollama:0.40.16` | Database |
| open-webui | `ghcr.io/open-webui/open-webui:v0.13.3` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | ollama | 11434 |
| `OLLAMA_HOST` | ollama | [::]:11434 |
| `OLLAMA_KEEP_ALIVE` | ollama | 5m |
| `OLLAMA_NUM_PARALLEL` | ollama | 1 |
| `OLLAMA_MAX_LOADED_MODELS` | ollama | 1 |
| `DATA_DIR` | open-webui | /data |
| `OLLAMA_BASE_URL` | open-webui | http://ollama.railway.internal:11434 |
| `WEBUI_SECRET_KEY` | open-webui | (secret) |
| `AIOHTTP_CLIENT_TIMEOUT` | open-webui | 600 |

## Configuration

- **Healthcheck:** `/`
- **Volume:** `/root/.ollama`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/ollama-2)
