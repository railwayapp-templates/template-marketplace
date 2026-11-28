# Deploy AgentCase Lab on Railway

Replay and root-cause AI agent failures with 30 demo cases

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-agentcase-lab-ai-agent-debugger)

## About

This template runs a single self-hosted AgentCase Lab service, a Streamlit lab for replaying and root-causing AI agent failures, behind a basic-auth password.

This template runs one container with the Streamlit app pinned to upstream commit a50f9c9, behind a Caddy proxy that asks for a username and password first. Streamlit has no login of its own, so the Caddy basic-auth prompt is the only gate; keep the service private or rotate the password if you share the URL. Because SQLite is a local file, run a single replica.

Railway handles the build, public HTTPS URL, health check, and volume. You own the content you load and any optional model key.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agentcase-lab | `ghcr.io/onepush-dev/agentcase-lab:a50f9c9` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `AGENTCASE_PASSWORD` | (secret) | Generated password for the web UI. Sign in with username admin and this password (HTTP basic auth in front of Streamlit). |

## Configuration

- **Healthcheck:** `/_stcore/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-agentcase-lab-ai-agent-debugger)
