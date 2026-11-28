# Deploy LocalAI on Railway

OpenAI-compatible API to run open models on CPU, with a web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/localai-2)

## About

[LocalAI](https://github.com/mudler/LocalAI) is a self-hosted, OpenAI-compatible API for running open-source LLMs, image, audio and embedding models on your own hardware.

This template runs the official CPU image `localai/localai:latest` with a persistent volume at `/models`, so downloaded models survive redeploys. Railway has no GPU, so use small quantized models. On first visit open the web UI, go to the model gallery and install a model, then call it at `/v1/chat/completions` like any OpenAI endpoint.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LocalAI | `localai/localai:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/models`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/localai-2)
