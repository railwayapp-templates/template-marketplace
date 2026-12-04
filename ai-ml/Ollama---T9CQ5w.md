# Deploy Ollama on Railway

A software platform for downloading, running, and managing LLMs.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/T9CQ5w)

## About

Run self-hosted language models with Ollama and chat with them through Open WebUI. This template deploys two services: a private Ollama server for model inference and a public Open WebUI instance for managing models and conversations.

Ollama downloads and runs the models you choose from the [Ollama model library](https://ollama.com/library). Open WebUI connects to Ollama over Railway’s private network. When you send a message, Ollama generates the response and Open WebUI streams it back to your browser.

### Getting started

1. Open the **Open WebUI** service’s public URL and create your admin account.
2. In the admin settings, go to **Settings → Connections** and select **Manage** on the preconfigured Ollama connection.
3. Pull a model. [`llama3.2:1b`](https://ollama.com/library/llama3.2:1b) is a small model you can use to verify the deployment before trying a larger one.
4. Start a new chat, select the downloaded model, and send a message.

A fresh deployment starts with an empty model library. Once downloaded, models stay on Ollama’s persistent volume across redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ollama | `ollama/ollama` | Database |
| Open WebUI | `ghcr.io/open-webui/open-webui` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | Ollama | 11434 |
| `OLLAMA_HOST` | Ollama | [::]:11434 |
| `PORT` | Open WebUI | 8080 |
| `WEBUI_SECRET_KEY` | Open WebUI | (secret) |

## Configuration

- **Healthcheck:** `/api/tags`
- **Volume:** `/root/.ollama`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/backend/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/T9CQ5w)
