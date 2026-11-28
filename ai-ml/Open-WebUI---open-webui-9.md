# Deploy Open WebUI on Railway

Self-hosted chat interface for OpenAI-compatible APIs and Ollama

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-webui-9)

## About

[Open WebUI](https://github.com/open-webui/open-webui) is a self-hosted chat interface for large language models. It works with OpenAI-compatible APIs and Ollama, and adds conversation history, document upload, RAG, user accounts and role-based access.

This template runs the official `ghcr.io/open-webui/open-webui:main` image with a persistent volume at `/app/backend/data`, so accounts, chats and uploaded files survive redeploys. A secret key for sessions is generated for you, and the built-in SQLite database means no separate database service is needed. On first visit, the first account you create becomes the administrator. Then add your model provider in Admin Settings, Connections: an OpenAI-compatible API URL and key, or the address of an Ollama server.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Open WebUI | `ghcr.io/open-webui/open-webui:main` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `WEBUI_SECRET_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/backend/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/open-webui-9)
