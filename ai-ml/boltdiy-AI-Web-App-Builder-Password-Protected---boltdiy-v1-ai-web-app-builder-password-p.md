# Deploy bolt.diy AI Web App Builder (Password-Protected) on Railway

Prompt, run and edit full-stack apps in the browser with any LLM.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/boltdiy-v1-ai-web-app-builder-password-p)

## About

bolt.diy is the open-source version of Bolt.new: describe an app in a prompt and an AI model writes, runs and edits a full-stack web project right in your browser. This community template runs the bolt.diy 1.0 release on Railway behind a password, so only you can use it and the LLM keys you configure.

bolt.diy is a React Router app served by Vite's Cloudflare preview server. The server side forwards prompts to the LLM provider you choose (OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, Groq, Mistral, xAI, Ollama, any OpenAI-compatible endpoint and more). The generated project runs in a WebContainer inside your own browser tab, so installing packages and starting dev servers costs no server resources.

bolt.diy has no sign-in of its own, and keys set on the server are used for every visitor. That is why this template puts a small Caddy gateway with a generated password in front of it; the app itself runs on Railway's private network only. Chats and projects are stored in your browser (IndexedDB), so the server keeps no data and needs no database or volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| bolt | `ghcr.io/stackblitz-labs/bolt.diy:v1.0.3@sha256:89f1061e2ffad4f51125c6f931f18a4b2aaec2a1010799ea6b9608f399d7c99e` | Worker |
| bolt.diy | [baranberkay96/bolt-diy-railway](https://github.com/baranberkay96/bolt-diy-railway) (branch: main) (root: /services/gateway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | bolt | 5173 | Vite preview port (fixed by upstream's start script), private only. |
| `NODE_ENV` | bolt | production | Production build served by Vite's Cloudflare preview server. |
| `XAI_API_KEY` | bolt | (secret) | Optional. xAI (Grok) API key. |
| `GROQ_API_KEY` | bolt | (secret) | Optional. Groq API key. |
| `OPENAI_API_KEY` | bolt | (secret) | Optional. OpenAI API key, used for everyone who signs in. Leave empty to enter keys in the UI (stored in your browser). |
| `VITE_LOG_LEVEL` | bolt | info | Server log level (debug, info, warn, error). |
| `DEFAULT_NUM_CTX` | bolt | 32768 | Context window bolt.diy asks Ollama models for. |
| `MISTRAL_API_KEY` | bolt | (secret) | Optional. Mistral API key. |
| `DEEPSEEK_API_KEY` | bolt | (secret) | Optional. DeepSeek API key. |
| `ANTHROPIC_API_KEY` | bolt | (secret) | Optional. Anthropic API key (Claude). |
| `RUNNING_IN_DOCKER` | bolt | true | Upstream's container mode flag. |
| `OLLAMA_API_BASE_URL` | bolt | - | Optional. Ollama server URL, e.g. http://{ollama-service}.railway.internal:11434. |
| `OPENAI_LIKE_API_KEY` | bolt | (secret) | Optional. Key for the OpenAI-compatible endpoint. |
| `OPEN_ROUTER_API_KEY` | bolt | (secret) | Optional. OpenRouter API key. |
| `OPENAI_LIKE_API_BASE_URL` | bolt | - | Optional. Any OpenAI-compatible endpoint (LiteLLM, vLLM, a gateway). |
| `GOOGLE_GENERATIVE_AI_API_KEY` | bolt | (secret) | Optional. Google Gemini API key. |
| `CLOUDFLARE_INCLUDE_PROCESS_ENV` | bolt | true | Pass this service's variables (the API keys below) to bolt.diy's server worker. |
| `PORT` | bolt.diy | 8080 | Gateway port (healthcheck and public domain target). |
| `BOLT_PASSWORD` | bolt.diy | (secret) | Sign-in password, generated at deploy. 12-72 characters; anything else locks the site until you fix it. |
| `BOLT_UPSTREAM` | bolt.diy | - | bolt.diy on the private network. |
| `BOLT_USERNAME` | bolt.diy | (secret) | Sign-in user name (letters, digits, . _ @ -). |

## Configuration

- **Start command:** `pnpm run start`
- **Healthcheck:** `/_gateway/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Tags:** bolt.diy, bolt, ai-coding, app-builder, webcontainers · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/boltdiy-v1-ai-web-app-builder-password-p)
