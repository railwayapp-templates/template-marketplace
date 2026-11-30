# Deploy Moyai on Railway

Background coding agent from the LiteLLM team, always on.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/moyai)

## About

Run [Moyai](https://github.com/BerriAI/moyai), the self-hosted background coding agent from the LiteLLM team, on Railway. Give it a task in chat, then close your laptop. The agent keeps working in its own cloud computer, and you can steer it, answer its questions and download its files from any browser.

Moyai is a shared AI workspace for coding and connected-service tasks. You chat with an agent, and it works on a real Linux computer: it writes and runs code, uses a browser and keeps the results. Pydantic AI runs the agent, Temporal makes each task durable, LiteLLM (or any OpenAI-compatible gateway) supplies the model, and [Modal](https://modal.com) provides the agent's computer.

This template runs Moyai's single-container mode on one Railway service. That's the web app, a worker and a local Temporal server, with SQLite and encrypted files on a Railway volume. It suits one person or a small team. For a larger team, Moyai's own guide covers a split deployment with PostgreSQL, S3 storage and Temporal Cloud.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| moyai | [ashutoshanand13/moyai-railway](https://github.com/ashutoshanand13/moyai-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8787 | Port Moyai listens on. Keep 8787 (matches the public networking setting). |
| `AGENT_MODEL` | - | Model name as your gateway knows it, e.g. gpt-5. Must support the OpenAI Responses API. |
| `MODAL_TOKEN_ID` | (secret) | From `modal token new` (modal.com). The agent's computer runs on Modal; Starter includes free monthly credits. |
| `LITELLM_API_KEY` | (secret) | API key for your model gateway (LiteLLM proxy or OpenAI-compatible endpoint). |
| `LITELLM_API_BASE` | - | HTTPS base URL of your LiteLLM or OpenAI-compatible gateway, ending in /v1. |
| `MOYAI_ADMIN_USER` | (secret) | Username for the first admin account. |
| `MOYAI_PUBLIC_URL` | - | Public HTTPS address of this service. Moyai checks it on every form submit; update it if you add a custom domain. |
| `MODAL_TOKEN_SECRET` | (secret) | Modal token secret, from the same `modal token new` output. |
| `WORKSPACE_PASSWORD` | (secret) | Sign-in password for the admin user, generated at deploy. Find it here under Variables. |
| `MOYAI_SECURE_COOKIES` | true | Marks the session cookie Secure. Keep true: Railway serves HTTPS. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/moyai)
