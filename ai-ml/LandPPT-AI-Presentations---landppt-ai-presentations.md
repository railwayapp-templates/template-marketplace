# Deploy LandPPT AI Presentations on Railway

AI presentation generator: turn topics & documents into slide decks

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/landppt-ai-presentations)

## About

[LandPPT](https://github.com/sligter/LandPPT) is an open-source, LLM-powered presentation platform: turn a topic, outline or uploaded documents (PDF, Word, Markdown…) into a complete, professionally designed slide deck. It supports deep research with web search, AI-generated images, a rich template library, an AI editing assistant and export to PDF / HTML / PPTX.

This template deploys:

| Service | Purpose |
|---|---|
| **landppt** | Official `bradleylzh/landppt` image (FastAPI web app, port 8000). Persistent volume at `/app/data` for generated artifacts. Database migrations run automatically on startup |
| **Postgres** | Users, projects, slides and settings |

The image refuses to run as root, so the start command fixes volume ownership and then drops to the app's non-root user (UID 10001). A random `SECRET_KEY` and admin password are generated for every deployment.

**After deploy:**
1. Open the generated domain and log in as **`admin`** with the password from the landppt service's `LANDPPT_BOOTSTRAP_ADMIN_PASSWORD` variable.
2. Change the password, then add your AI provider (OpenAI, Anthropic, Gemini, DeepSeek, Azure, Ollama or any OpenAI-compatible endpoint) in the AI settings.
3. Create a project from a topic or upload documents and generate your first deck.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| landppt | `bradleylzh/landppt:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SECRET_KEY` | landppt | (secret) |
| `LANDPPT_BOOTSTRAP_ADMIN_PASSWORD` | landppt | (secret) |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `/bin/sh -c "chown -R 10001:10001 /app/data && exec /opt/venv/bin/python -c \"import os;os.setgroups([]);os.setgid(10001);os.setuid(10001);os.environ['HOME']='/app';os.execv('/usr/local/bin/docker-entrypoint.sh',['docker-entrypoint.sh','/opt/venv/bin/python','run.py'])\""`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/landppt-ai-presentations)
