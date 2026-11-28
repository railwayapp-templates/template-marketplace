# Deploy Open WebUI · Quick Start on Railway

Self-hosted AI chat for OpenAI-compatible APIs, with Postgres and pgvector

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-webui-quick-start)

## About

Open WebUI is a self-hosted chat interface for large language models. It works with any OpenAI-compatible API (OpenAI, OpenRouter, Groq, Together, LiteLLM and others) and with Ollama, and adds multi-user accounts, chat history, document chat (RAG), web search, tools and model presets. This template runs the official image with Postgres and pgvector, a generated admin account and public sign-up turned off.

This template deploys two services: the official `ghcr.io/open-webui/open-webui:latest` image and Railway's Postgres 18, which ships with the pgvector extension.

- **No open admin sign-up.** Open WebUI normally makes the first person to visit the URL the admin. This template creates the admin account from variables before the server accepts requests, with a generated 32-character password, and turns public sign-up off. Anyone else who tries to sign up gets a 403.
- **Generated secret key.** `WEBUI_SECRET_KEY` is a generated 64-character value stored as a variable, so logins survive redeploys. Without it the image writes a new key inside the container on every deploy and everyone is logged out.
- **Postgres instead of SQLite.** Users, chats, settings and knowledge bases live in Postgres over the private network.
- **Embeddings in pgvector.** Document embeddings go into the same Postgres database (`VECTOR_DB=pgvector`), not Chroma files on disk. Open WebUI enables the extension itself on first boot.
- **Document chat works without an API key.** Uploaded files are embedded locally with `sentence-transformers/all-MiniLM-L6-v2`, which is downloaded once (about 90 MB) to the volume.
- **Volume for uploads.** `/app/backend/data` is a volume, so uploaded files and the model cache survive redeploys.
- **Hardened defaults.** Session cookies are HTTPS-only, CORS and websockets accept only this app's own domain, and the Ollama connection is off so the UI does not keep trying to reach an Ollama server that isn't there.
- **Healthcheck.** Railway waits for `/health` before routing traffic to a new deployment.
- **Tracks upstream.** The image uses the `latest` tag, which Open WebUI builds from its release branch (the same image as `main`), so pulling it again gives you the newest release.

### Getting started

1. Click **Deploy**. Optionally set `WEBUI_ADMIN_EMAIL` to your own email and paste an `OPENAI_API_KEY` (with `OPENAI_API_BASE_URL` if you use another OpenAI-compatible provider). Both can be left as they are.
2. Wait for both services to turn green. The first boot takes a minute or two: it creates the database tables, enables pgvector and downloads the embedding model.
3. Open the **open-webui** service, go to **Variables** and copy `WEBUI_ADMIN_PASSWORD`.
4. Open the service's public URL and log in with `WEBUI_ADMIN_EMAIL` and that password. You can change the password under **Settings > Account**.
5. Add a model provider under **Admin Panel > Settings > Connections**: an OpenAI-compatible URL and key, or an Ollama URL if you run Ollama elsewhere. Your models then appear in the model picker.
6. Add your team under **Admin Panel > Users** (the **+** button). Public sign-up stays off unless you turn it on under **Admin Panel > Settings > Authentication**; new sign-ups then wait as "pending" until you approve them.
7. To chat with documents, create a knowledge base under **Workspace > Knowledge**, upload files, and reference it in a chat with `#`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| open-webui | `ghcr.io/open-webui/open-webui:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `PORT` | open-webui | 8080 | Port Open WebUI listens on |
| `VECTOR_DB` | open-webui | pgvector | Stores document embeddings in Postgres (pgvector) instead of Chroma files on disk |
| `WEBUI_URL` | open-webui | - | Public URL of this instance. Read on first boot only; change it later in Admin Panel > Settings > General |
| `ENABLE_SIGNUP` | open-webui | False | Public sign-up is closed. The admin adds people in Admin Panel > Users |
| `OPENAI_API_KEY` | open-webui | (secret) | Optional. API key for the endpoint above. Read on first boot only; you can add or change keys later in Admin Panel > Settings > Connections |
| `WEBUI_ADMIN_NAME` | open-webui | Admin | Display name of the admin account |
| `WEBUI_SECRET_KEY` | open-webui | (secret) | Signs login sessions. Keep it unchanged after the first deploy or everyone is logged out |
| `CORS_ALLOW_ORIGIN` | open-webui | - | Origins allowed to call the API and open websockets. If you add a custom domain, add it here, separated by semicolons |
| `DEFAULT_USER_ROLE` | open-webui | pending | Role for accounts created by sign-up or SSO if you open them later. Pending accounts wait for admin approval |
| `ENABLE_OLLAMA_API` | open-webui | False | No Ollama server is included. Set to True and add an Ollama URL in Admin Panel > Settings > Connections if you run one |
| `WEBUI_ADMIN_EMAIL` | open-webui | admin@example.com | Email of the admin account created on first boot. You log in with it. Set your own address here if you like |
| `OPENAI_API_BASE_URL` | open-webui | https://api.openai.com/v1 | OpenAI-compatible API endpoint, for example https://openrouter.ai/api/v1. Read on first boot only; later changes go in Admin Panel > Settings > Connections |
| `WEBUI_ADMIN_PASSWORD` | open-webui | (secret) | Generated admin password. Copy it from here after deploying. Only used on first boot; change it later in Settings > Account |
| `WEBUI_SESSION_COOKIE_SECURE` | open-webui | True | Session cookies are only sent over HTTPS |
| `RAG_EMBEDDING_MODEL_AUTO_UPDATE` | open-webui | False | Downloads only the files the local embedding model needs (about 90 MB on the volume) instead of the full model repository (about 900 MB), and skips the Hugging Face update check on every boot |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/backend/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/open-webui-quick-start)
