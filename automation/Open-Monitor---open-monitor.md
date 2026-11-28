# Deploy Open Monitor on Railway

Self-hosted web monitoring with an LLM filter and webhooks

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-monitor)

## About

Open Monitor watches web searches and web pages on a schedule. An LLM checks each new result against the goal you wrote and drops what doesn't match, and what's left is sent to your webhook, signed. You manage it through an HTTP API (OpenAPI spec at `/openapi.json`) or a built-in dashboard.

The template builds one service from the GitHub repo's Dockerfile and mounts a volume at `/data`, where the SQLite database lives. The scheduler runs inside the server once a minute, so nothing else needs to be deployed. You provide an OpenRouter key for the LLM judge (the free models work) and a Tavily key for web search. `API_KEY` and `SESSION_SECRET` are generated for you. After deploy, open the service URL, sign in with your dashboard username and password, and the setup walks you through your first monitor. Keep it at one replica, since SQLite is a single file on one volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| open-monitor | [Dhananjay-JSR/open-monitor](https://github.com/Dhananjay-JSR/open-monitor) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `API_KEY` | (secret) | Bearer token for the API. Generated for you |
| `LLM_API_KEY` | (secret) | OpenRouter key for the judge. Free models work: openrouter.ai/keys |
| `TRUST_PROXY` | 1 | Keep at 1. Railway runs behind a proxy that terminates HTTPS |
| `DASHBOARD_USER` | (secret) | Username for the dashboard login |
| `SESSION_SECRET` | (secret) | Signs dashboard login sessions. Generated for you |
| `TAVILY_API_KEY` | (secret) | Tavily key for web search: app.tavily.com |
| `DASHBOARD_PASSWORD` | (secret) | Password for the dashboard login |

## Configuration

- **Healthcheck:** `/health`
- **Volume:** `/data`

**Category:** Automation · **Languages:** JavaScript, CSS, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/open-monitor)
