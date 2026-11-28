# Deploy Next AI Draw.io on Railway

Create and edit draw.io diagrams by chatting with an AI model

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/next-ai-drawio)

## About

[Next AI Draw.io](https://github.com/DayuanJiang/next-ai-draw-io) is a Next.js app that combines the draw.io editor with an AI chat: describe a diagram (architecture, flowchart, sequence) and the model draws and edits it for you.

This template runs the official `ghcr.io/dayuanjiang/next-ai-draw-io:latest` image with no server-side AI key, so it costs you nothing to host. On first visit open Settings in the chat panel, choose a provider (OpenAI, Anthropic, Google, OpenRouter and many more) and paste your own API key; it stays in your browser. To serve a key from the server instead, add `AI_PROVIDER`, `AI_MODEL` and the provider's key variable (see env.example in the repo) and also set `ACCESS_CODE_LIST` so strangers cannot spend it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Next AI Draw.io | `ghcr.io/dayuanjiang/next-ai-draw-io:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/next-ai-drawio)
