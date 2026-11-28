# Deploy AnythingLLM v1 Private AI Workspace (RAG + Agents) on Railway

Chat with your documents, RAG and AI agents. Password on by default.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/anythingllm-v1-private-ai-workspace-rag-)

## About

AnythingLLM is an all-in-one AI workspace from Mintplex Labs: chat with your documents (RAG), run AI agents with web browsing and tools, and switch between 30+ LLM providers or your own Ollama server. This community template runs the official AnythingLLM 1.20 image on Railway with a password, a persistent volume and settings that survive redeploys.

AnythingLLM is one Node.js application with two processes: the server (API, web UI, agents, built-in LanceDB vector database and a local embedding model) and a document collector that turns PDFs, Word files, web pages and more into text. Everything it stores lives in one data directory: a SQLite database, your documents, the vectors, downloaded models and the settings you pick in the UI.

On Railway, the template runs that image behind Railway's HTTPS domain with the data directory on a volume. Single-user password mode is on from the first boot, with the password generated at deploy. The settings file that upstream keeps outside the data directory is moved onto the volume, so the LLM provider and keys you choose in the UI are still there after a redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AnythingLLM | [baranberkay96/anythingllm-railway](https://github.com/baranberkay96/anythingllm-railway) (branch: main) (root: /services/anythingllm) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3001 | Port Railway's healthcheck and public domain use; keep it equal to SERVER_PORT. |
| `SIG_KEY` | - | Encryption key for stored credentials. Generated at deploy; never change it once data exists. |
| `SIG_SALT` | - | Encryption salt paired with SIG_KEY. Generated at deploy; never change it once data exists. |
| `AUTH_TOKEN` | (secret) | Sign-in password (single-user password mode), generated at deploy. 8-128 characters of A-Z a-z 0-9 _ - ! @ $ % ^ & * ( ) ; or the instance locks until you fix it. |
| `JWT_SECRET` | (secret) | Signs session tokens. Generated at deploy; changing it signs everyone out. |
| `OPEN_AI_KEY` | - | Optional. OpenAI API key; pick OpenAI as the LLM in onboarding. Leave empty to enter keys in the UI. |
| `SERVER_PORT` | 3001 | Port AnythingLLM listens on. |
| `STORAGE_DIR` | /app/server/storage | Data directory on the Railway volume (upstream's Docker path; the server finds the document collector relative to it): database, documents, LanceDB vectors, models, saved settings. |
| `GEMINI_API_KEY` | (secret) | Optional. Google Gemini API key. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Anthropic API key for Claude models. |
| `DISABLE_TELEMETRY` | true | true = send no anonymous usage telemetry to Mintplex Labs. |
| `OPENROUTER_API_KEY` | (secret) | Optional. OpenRouter API key (hundreds of models with one key). |

## Configuration

- **Healthcheck:** `/api/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/server/storage`

**Category:** AI/ML · **Tags:** anythingllm, rag, llm, ai-agents, chat-with-documents · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/anythingllm-v1-private-ai-workspace-rag-)
