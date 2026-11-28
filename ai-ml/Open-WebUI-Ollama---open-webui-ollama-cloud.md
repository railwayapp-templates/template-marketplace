# Deploy Open WebUI + Ollama on Railway

Open WebUI with Ollama Cloud models: private AI chat with no GPU to manage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-webui-ollama-cloud)

## About

![Open WebUI chat interface](https://raw.githubusercontent.com/open-webui/open-webui/main/demo.png)

Open WebUI is the most popular self-hosted AI chat interface, with **156,000+ GitHub stars**: a ChatGPT-style app with chat history, documents, web search, image generation and multi-user accounts. This template connects it to **Ollama Cloud**, so you get open models like gpt-oss, DeepSeek, Qwen and Gemma without running a GPU. ChatGPT Business costs $20–25 per seat — host Open WebUI on Railway for ~$5–10/month plus the model plan you choose.

---

Self-hosted AI chat usually means one of two hard paths: renting a GPU to run models yourself, or wiring Open WebUI to paid APIs and managing keys. Ollama Cloud sits in between — open models, hosted for you, through the same Ollama API Open WebUI already speaks.

On Railway, Open WebUI runs with persistent storage for every account and conversation, behind HTTPS, and points at Ollama Cloud from the start. You can add OpenAI-compatible providers, OpenRouter or your own Ollama server later from the admin settings.

**Sign up first — the first account becomes admin.** Create your account right after deploying, then restrict sign-ups. Also add a `WEBUI_SECRET_KEY` variable: without a persistent key, everyone is logged out each time the container is recreated. Ollama Cloud needs an API key from ollama.com.

Typical cost: **~$5–10/month** on Railway, plus Ollama Cloud (free starter credits, or Pro at $20/month with $60 of usage). ChatGPT Business is $20 per seat billed annually ($25 monthly); Claude Team standard seats are $20–25.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| open-webui | `ghcr.io/open-webui/open-webui:main` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `OLLAMA_BASE_URL` | https://ollama.com | Ollama Base URL |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/backend/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/open-webui-ollama-cloud)
