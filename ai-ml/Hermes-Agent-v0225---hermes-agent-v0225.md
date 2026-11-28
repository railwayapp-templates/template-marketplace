# Deploy Hermes Agent (v0.22.5) on Railway

Deploy your private Hermes AI Agent on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-v0225)

## About

Hermes Agent is a self-hosted, autonomous AI agent designed to act as your personal assistant and automate tasks on your behalf. Self-hosting gives you greater privacy and control over your agent, its configuration, and data. This template simplifies deploying Hermes Agent on Railway, providing a ready-to-use foundation for your own AI agent.

This template makes hosting Hermes Agent on Railway straightforward by providing a ready-to-deploy setup based on the official Hermes Agent Docker image. It includes persistent storage for the agent’s data, a web dashboard protected with Basic Authentication, and API access for external integrations. Once deployed, you have your own running Hermes Agent instance without having to manually configure the underlying infrastructure. LLM providers, models, API keys, and optional communication channels are intentionally left for you to configure after deployment, giving you full control over how your agent operates and which external services it connects to.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nousresearch/hermes-agent:stable | `nousresearch/hermes-agent:v0.22.5` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PASSWORD` | (secret) | PASSWORD |
| `USERNAME` | (secret) | USERNAME |
| `API_SERVER_KEY` | - | API_SERVER_KEY |
| `API_SERVER_HOST` | 0.0.0.0 | API_SERVER_HOST |
| `HERMES_DASHBOARD` | 1 | HERMES_DASHBOARD |
| `API_SERVER_ENABLED` | true | API_SERVER_ENABLED |
| `API_SERVER_CORS_ORIGINS` | * | API_SERVER_CORS_ORIGINS |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | (secret) | HERMES_DASHBOARD_BASIC_AUTH_SECRET |
| `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` | (secret) | HERMES_DASHBOARD_BASIC_AUTH_PASSWORD |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | (secret) | HERMES_DASHBOARD_BASIC_AUTH_USERNAME |

## Configuration

- **Start command:** `/opt/hermes/docker/entrypoint-dispatch.sh sleep infinity`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hermes-agent-v0225)
