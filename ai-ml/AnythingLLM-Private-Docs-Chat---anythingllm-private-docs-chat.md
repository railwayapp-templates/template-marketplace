# Deploy AnythingLLM Private Docs Chat on Railway

Password-protected AnythingLLM with persistent docs, chats and settings

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/anythingllm-private-docs-chat)

## About

AnythingLLM is an all-in-one private ChatGPT for your documents. Upload PDFs, Word files, web pages and code, organize them into workspaces, and chat with them using any LLM: OpenAI, Anthropic, OpenRouter, Ollama or any OpenAI-compatible endpoint. It also ships AI agents, MCP tools, an embeddable chat widget and a developer API.

This template runs the official `mintplexlabs/anythingllm:railway-1.19.0` image, the build AnythingLLM publishes for Railway, with one volume at `/storage`. That image keeps the SQLite database, your settings, uploaded documents, LanceDB vectors and the built-in embedding model under `/storage`, so everything survives redeploys. Templates built on the generic image keep the database and settings on the container disk and lose them on every redeploy.

The instance is password protected from the first boot. A fresh AnythingLLM with no password is open to whoever loads the URL first, who can then set their own password and lock you out. This template generates `AUTH_TOKEN` (the password), `JWT_SECRET`, `SIG_KEY` and `SIG_SALT` for you, so anonymous visitors only ever see the login screen.

It boots with zero API keys: the native embedder and LanceDB run inside the container. You only add an LLM provider key when you want to chat.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AnythingLLM | `mintplexlabs/anythingllm:railway-1.19.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3001 | Port Railway's healthcheck and edge proxy probe. Must equal SERVER_PORT (3001). |
| `SIG_KEY` | - | Passphrase for encrypting stored data and session payloads. Pinned here so it never changes between deploys. Do not rotate after first boot. |
| `SIG_SALT` | - | Salt paired with SIG_KEY for encrypting stored data. Do not rotate after first boot. |
| `AUTH_TOKEN` | (secret) | Instance password, generated at deploy. Required to open the UI and every internal API call, so a fresh instance cannot be claimed by whoever finds the URL first. To change it, edit this variable and redeploy (a password changed in the UI reverts to this value on the next deploy). |
| `JWT_EXPIRY` | 30d | Optional. How long a login session lasts before the password is asked again, for example 7d or 12h. |
| `JWT_SECRET` | (secret) | Signs login session tokens. Password protection is only enforced when both AUTH_TOKEN and JWT_SECRET are set. Rotating it signs everyone out. |
| `OPEN_AI_KEY` | - | Optional. OpenAI API key when LLM_PROVIDER is openai. You can also paste keys in the UI instead. |
| `SERVER_PORT` | 3001 | Port the AnythingLLM server (UI, internal API, developer API and /api/ping) listens on. Node binds all interfaces, IPv4 and IPv6. Keep equal to PORT. |
| `STORAGE_DIR` | /storage | Persistent storage: SQLite database, settings (.env), documents, LanceDB vectors and the built-in embedder model. Must stay /storage: the official railway image hardcodes its database at /storage/anythingllm.db, and it is the volume mount path. |
| `LLM_PROVIDER` | - | Optional. Chat model provider, for example openai, anthropic, openrouter, ollama or generic-openai. Easier to pick in the UI on first login, where it is saved to the volume. A value set here always overrides the UI. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Anthropic API key when LLM_PROVIDER is anthropic. You can also paste keys in the UI instead. |
| `DISABLE_TELEMETRY` | true | Optional. Set to false to send AnythingLLM's anonymous usage telemetry to the upstream project. |
| `ANYTHINGLLM_CHROMIUM_ARGS` | --no-sandbox,--disable-setuid-sandbox | Flags for the built-in Chromium used to scrape links and websites. Upstream Docker grants SYS_ADMIN for the sandbox, which Railway cannot do, and the container runs as root, so Chromium needs these flags to start. |

## Configuration

- **Healthcheck:** `/api/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/storage`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/anythingllm-private-docs-chat)
