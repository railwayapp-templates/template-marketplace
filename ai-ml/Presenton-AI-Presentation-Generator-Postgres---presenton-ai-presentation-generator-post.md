# Deploy Presenton AI Presentation Generator (Postgres) on Railway

Open-source AI slide generator with login, PPTX/PDF export and an API.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/presenton-ai-presentation-generator-post)

## About

Presenton is an open-source AI presentation generator, an alternative to Gamma and Beautiful.ai. Describe a topic or upload a document and it writes the outline, designs the slides and exports PowerPoint or PDF. This template runs Presenton with PostgreSQL, a persistent volume and a login that is always on.

Presenton ships as one container: a Next.js editor, a FastAPI backend, an MCP server and Chromium for exports, behind nginx on port 80. Text comes from the model provider you choose (OpenAI, Anthropic, Google Gemini, OpenRouter, DeepSeek, Ollama or any OpenAI-compatible endpoint); images from GPT image models, Gemini, Pexels or Pixabay.

Users, presentations and provider settings live in PostgreSQL; exports, uploaded documents, images and fonts in a volume. Presenton has its own login: this template creates the admin account from `AUTH_USERNAME` and a generated `AUTH_PASSWORD` before the site goes online, so the first-run setup page is never open to strangers. API keys are optional at deploy time; the admin can add them in Settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Presenton | [baranberkay96/presenton-railway](https://github.com/baranberkay96/presenton-railway) (branch: main) (root: /services/presenton) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Presenton. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `LLM` | Presenton | - | Optional. Text model provider: openai, anthropic, google, openrouter, deepseek, ollama, custom, ... Leave empty to choose in Settings. |
| `PORT` | Presenton | 80 | Port of the image's nginx (fixed at 80). |
| `DATABASE_URL` | Presenton | - | Postgres for users, presentations and settings (private network). |
| `MEM0_ENABLED` | Presenton | false | Presentation memory (Mem0). Needs an OpenAI-compatible MEM0_LLM_BASE_URL/MEM0_LLM_API_KEY; off by default. |
| `AUTH_PASSWORD` | Presenton | (secret) | Admin password (8+ characters). Login is always on. |
| `AUTH_USERNAME` | Presenton | (secret) | Admin user name (3+ characters), created on the first start. |
| `GOOGLE_API_KEY` | Presenton | (secret) | Optional. Google Gemini key (LLM=google). |
| `OPENAI_API_KEY` | Presenton | (secret) | Optional. OpenAI key (LLM=openai, also GPT image generation). |
| `PEXELS_API_KEY` | Presenton | (secret) | Optional. Pexels key for stock images in slides. |
| `ANTHROPIC_API_KEY` | Presenton | (secret) | Optional. Anthropic key (LLM=anthropic). |
| `APP_DATA_DIRECTORY` | Presenton | /app_data | Exports, images, uploads and fonts (volume). |
| `OPENROUTER_API_KEY` | Presenton | (secret) | Optional. OpenRouter key (LLM=openrouter). |
| `PRESENTON_PUBLIC_URL` | Presenton | - | Public URL used in download, edit and preview links. Change it with a custom domain. |
| `DISABLE_ANONYMOUS_TRACKING` | Presenton | true | Turn off Presenton's anonymous usage tracking. |
| `MIGRATE_DATABASE_ON_STARTUP` | Presenton | true | Apply database migrations on start. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v1/auth/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app_data`

**Category:** AI/ML · **Tags:** presenton, presentations, slides, pptx, ai · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/presenton-ai-presentation-generator-post)
