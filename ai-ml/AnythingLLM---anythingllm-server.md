# Deploy AnythingLLM on Railway

Chat with your documents using any LLM. Password-protected, data kept.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/anythingllm-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/anythingllm-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=anythingllm-server)

[AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) is an all-in-one AI app: upload documents, pick any LLM, and chat with your files in workspaces, with agents, a built-in vector database and a developer API. This template runs AnythingLLM 1.19.0 on Railway, password-protected from the first boot, with your settings and data on a volume.

This is a community template, not made or supported by Mintplex Labs or the AnythingLLM project.

A stock AnythingLLM container has two traps on a public host. It starts with no password, so anyone who finds the address can use your instance and your LLM keys. And it saves what you set in the UI (provider, API keys, the password) to a file inside the container, which a redeploy resets. This template closes both.

**Sign in:** open your Railway domain and enter `ADMIN_PASSWORD`, which the template generates. Find it in the service's **Variables** tab. To change it, use **Settings > Security** in the app. The variable is read on the first boot only, so editing it later does nothing.

**Pick a model:** AnythingLLM ships with no LLM connected. In the setup screen or under **Settings > LLM** choose a provider (OpenAI, Anthropic, Gemini, OpenRouter, Groq, an Ollama server of your own and many more) and paste its key. Your choice is saved on the volume and survives redeploys.

**Your data:** documents, the SQLite database, the LanceDB vector store, the embedding model and the settings file all live on the volume at `/app/server/storage`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AnythingLLM | [two-workspaces/anythingllm](https://github.com/two-workspaces/anythingllm) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3001 | Port Railway routes to and health-checks. Keep 3001: the app listens there. |
| `ADMIN_PASSWORD` | (secret) | Password for the instance, set on first boot. Change it later in Settings > Security: editing this variable after the first boot has no effect. |
| `DISABLE_TELEMETRY` | true | true stops the anonymous usage telemetry AnythingLLM sends to its makers. |

## Configuration

- **Healthcheck:** `/api/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/server/storage`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/anythingllm-server)
