# Deploy Ollama | Self-Hosted LLM API (OpenAI API Alternative) on Railway

Run open LLMs on CPU behind an API key: chat, embeddings, OpenAI-style API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ollama-or-self-hosted-llm-api-openai-api)

## About

Ollama is a self-hosted server for open large language models. Run Qwen, Gemma, Llama, DeepSeek and other open models on your own server, and call them through Ollama's API or an OpenAI-compatible `/v1` API. Use it in place of the OpenAI API for chat and embeddings, with no per-token bill and no data leaving your server.

![Ollama](https://github.com/ollama/ollama/assets/3325447/0d0b44e2-8f4a-4e99-9b52-a5c1c741c8f7)

This template runs the official Ollama build on CPU in one Railway service, with models on a volume. It keeps only the CPU parts of the upstream image, which drops most of its 3.4 GB.

Out of the box, Ollama has no login: anyone who finds the URL can use your models, pull new ones and delete them. This template keeps Ollama on localhost and puts Caddy in front, so every request needs a generated API key.

After deploying:

1. Wait for the starting model, `qwen3:1.7b`, to download; the logs say when.
2. Copy `API_KEY` from the Variables tab.
3. Send requests with `Authorization: Bearer `, or point an OpenAI client at `https:///v1`.

A GitHub Action checks for new Ollama releases every day and smoke-tests each one before it reaches you. Railway then shows an update notice in your project, and you apply it when it suits you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ollama | [railhost/ollama-railway](https://github.com/railhost/ollama-railway) (branch: main) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MODELS` | qwen3:1.7b | Models to pull on boot, separated by commas, such as qwen3:1.7b,nomic-embed-text. Models already on the volume are kept. Names come from ollama.com/library. |
| `API_KEY` | (secret) | Every request must send the header Authorization: Bearer <API_KEY>. OpenAI clients send it when you set this as their API key. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/ollama-or-self-hosted-llm-api-openai-api)
