# Deploy Executor v2 (Self-Hosted) on Railway

Self-host the Executor v2 beta to connect any agent to everything.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/executor-v2-self-hosted)

## About

Executor is a tool gateway for AI agents. It connects agents to your apps and accounts through one MCP endpoint, with organizations, invitations and browser sign-in. This template runs the Executor v2 beta on Railway with persistent storage and a public HTTPS domain.

This template deploys the official self-hosted image `ghcr.io/usefulsoftwareco/executor-selfhost:2.0.0-beta.53` as a single Railway service. It mounts persistent storage at `/app/data`, exposes the dashboard, API and MCP endpoint through a public domain, and uses `/health` as the deployment healthcheck. Open the domain after the first deployment to create the administrator account and organization.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Executor | `ghcr.io/usefulsoftwareco/executor-selfhost:2.0.0-beta.61` | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `BETTER_AUTH_URL` | Public origin for the dashboard, sign-in and MCP endpoint. With your own domain, set it to that origin, such as https://example.com, before adding the app wildcard domain. |
| `EXECUTOR_APP_UI_BASE_URL` | Base for app web pages. With your own domain, set it to https://apps.example.com and add the wildcard domain *.executor.apps.example.com. Railway domains can't serve them. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/executor-v2-self-hosted)
