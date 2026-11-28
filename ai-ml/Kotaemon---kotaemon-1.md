# Deploy Kotaemon on Railway

Open-source RAG chat UI for asking questions about your documents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kotaemon-1)

## About

[Kotaemon](https://github.com/Cinnamon/kotaemon) is an open-source web UI for chatting with your documents: upload files, index them and ask questions with cited answers, using the LLM and embedding providers you configure.

This template runs the official `ghcr.io/cinnamon/kotaemon:main-lite` image with a persistent volume at `/app/ktem_app_data` for documents, indexes and settings. The UI is protected by a login: the username is `admin` and the password is the generated `KH_FEATURE_USER_MANAGEMENT_PASSWORD` variable, which you can read in the service's Variables tab. After signing in, open Resources and add your LLM and embedding providers (for example an OpenAI-compatible API key).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kotaemon | `ghcr.io/cinnamon/kotaemon:main-lite` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `KH_FEATURE_USER_MANAGEMENT_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/ktem_app_data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/kotaemon-1)
