# Deploy Langflow on Railway

Visual builder for AI agents and RAG workflows

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langflow-3)

## About

[Langflow](https://github.com/langflow-ai/langflow) is a visual builder for AI agents and retrieval-augmented workflows. You drag components onto a canvas, connect them, and run or expose the result as an API.

This template runs the official `langflowai/langflow:latest` image with a persistent volume at `/app/data`, so flows, the local SQLite database and settings survive redeploys. No separate database service is needed. A random admin password and a secret key are generated for you. Open the service's Variables tab in Railway to read `LANGFLOW_SUPERUSER_PASSWORD`, then sign in with the username `langflow` and that password. Add your model provider API keys inside Langflow when you build a flow.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Langflow | `langflowai/langflow:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `LANGFLOW_SECRET_KEY` | (secret) |
| `LANGFLOW_SUPERUSER_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/langflow-3)
