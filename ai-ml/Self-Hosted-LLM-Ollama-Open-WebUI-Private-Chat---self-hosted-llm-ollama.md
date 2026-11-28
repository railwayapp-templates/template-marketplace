# Deploy Self-Hosted LLM (Ollama + Open WebUI Private Chat) on Railway

Run open-source LLMs privately: Ollama + Open WebUI chat. No per-seat fees.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/self-hosted-llm-ollama)

## About

![Open WebUI, the chat interface for Ollama models](https://raw.githubusercontent.com/open-webui/open-webui/main/banner.png)

Run open-source LLMs on your own server with **Ollama** (184,000+ GitHub stars) and **Open WebUI** (156,000+ stars), the most popular pair for private AI chat. This template deploys an Ollama model server and a ChatGPT-style web interface on Railway, connected over a private network, with Google's Gemma 3 270M model downloaded on first boot. ChatGPT Plus and Claude Pro each cost $20 per user per month. A self-hosted LLM with small models runs for about $10–20/month in total, and your prompts never leave your server.

---

Running an LLM yourself usually means a machine with enough memory, installing Ollama, keeping it running, putting a web UI in front of it, adding HTTPS and logins, and making sure gigabytes of model files aren't lost on every restart. On a laptop it stops when the lid closes. On a VPS you maintain it yourself.

On Railway the whole stack is set up from the first deploy. Both services share a private network, the web interface gets an HTTPS domain automatically, and both volumes persist models and chats. To add models, list them in `OLLAMA_DEFAULT_MODELS` or pull them from Open WebUI's admin settings.

**CPU only, so pick small models.** Railway runs this template on CPU, with no GPU. Small models such as Gemma 3 270M (292 MB) and Gemma 3 1B (806 MB) answer at usable speed. A 4B model (3.4 GB) works but is slower, and 12B or 27B models need far more memory and will feel slow. For coding or long reasoning, connect a cloud model through `OPENAI_API_KEY` and keep private chats on the local models.

Typical cost: **~$10–20/month** on Railway with small models. Memory is the main cost at about $10 per GB per month, so larger models cost more. ChatGPT Plus is $20 per user per month; here one deployment serves your whole team.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Open WebUI | `ghcr.io/open-webui/open-webui` | Web service |
| ollama | `ollama/ollama` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `OPENAI_API_KEY` | Open WebUI | (secret) | Enter your OpenAI API Key to access all the OpenAI models inside Open WebUI" |
| `OLLAMA_BASE_URL` | Open WebUI | - | Points OpenWebUI to the internal Ollama API endpoint for model access. |
| `WEBUI_SECRET_KEY` | Open WebUI | (secret) | Secret key used by OpenWebUI to secure sessions and authentication. |
| `CORS_ALLOW_ORIGIN` | Open WebUI | * | Allows the web UI to connect from any origin. |
| `OLLAMA_HOST` | ollama | :: | Allows Ollama to listen on all interfaces |
| `OLLAMA_ORIGINS` | ollama | - | Comma-separated list of allowed origins for CORS. Needed if you’re connecting a web app (like OpenWebUI) from a different host/domain |
| `OLLAMA_DEFAULT_MODELS` | ollama | gemma3:270m | Comma separated list of models to download at boot start. Default is gemma3:270m |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/backend/data`
- **Start command:** `bash -c "ollama serve & sleep 5 && for model in $(echo $OLLAMA_DEFAULT_MODELS | tr ',' ' '); do ollama pull $model; done && wait"`
- **Volume:** `/root/.ollama`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/self-hosted-llm-ollama)
