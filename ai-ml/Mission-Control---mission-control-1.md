# Deploy Mission Control on Railway

Self-hosted dashboard to dispatch, review and track AI agent runs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mission-control-1)

## About

[Mission Control](https://github.com/builderz-labs/mission-control) is a self-hosted control plane for AI agents: dispatch tasks, review runs, track spend and operate agent runtimes such as OpenClaw, Claude Code and Codex from one dashboard.

This template runs the official `ghcr.io/builderz-labs/mission-control:latest` image with a persistent volume at `/app/.data` (SQLite database and generated keys). An admin account is created for you: the username is `admin` and the password is the generated `AUTH_PASS` variable of the service. Open the service Variables tab, copy `AUTH_PASS`, then sign in at your public URL. The app is in alpha; keep the generated password private.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Mission Control | `ghcr.io/builderz-labs/mission-control:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `AUTH_USER` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/.data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/mission-control-1)
