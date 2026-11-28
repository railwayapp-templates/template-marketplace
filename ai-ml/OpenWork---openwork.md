# Deploy OpenWork on Railway

OpenWork (Open Work): remote OpenCode worker with persistent storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openwork)

## About

For hosting a persistent remote OpenWork worker on Railway, use [OpenWork with its managed OpenCode runtime](https://railway.com/deploy/openwork). One protected service exposes the OpenWork API and keeps workspace files, runtime state, configuration and scoped tokens on `/data`. Connect a supported desktop or web client using the documented URL and token. This is a remote worker for OpenWork clients, not a promise that every local-first desktop feature runs inside a cloud browser.

Hosting OpenWork on Railway creates a private remote worker containing both the OpenWork server and its managed OpenCode runtime. The template deploys one long-running service, exposes the OpenWork API over HTTPS, and stores the workspace, server configuration, OpenCode state, and scoped tokens on a persistent Railway volume mounted at `/data`. Access is protected by separate client and host tokens. Railway builds the included Dockerfile, routes traffic to port `8787`, and checks `/health` before activating a deployment. This template is intended for a single persistent remote workspace rather than the complete multi-user OpenWork Cloud control plane.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openwork | [XavTo/openwork](https://github.com/XavTo/openwork) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8787 | Public port used by Railway to route traffic. |
| `OPENWORK_PORT` | 8787 | Internal port used by the OpenWork server. |
| `OPENWORK_TOKEN` | (secret) | Client token used by OpenWork apps and collaborators. |
| `OPENWORK_HOST_TOKEN` | (secret) | Owner token used for approvals and token management. |
| `OPENWORK_TOKEN_STORE` | (secret) | Persistent storage file for scoped access tokens. |
| `OPENWORK_CORS_ORIGINS` | * | Origins allowed to access the OpenWork API. |
| `OPENWORK_APPROVAL_MODE` | manual | Requires manual approval before privileged agent actions. |
| `OPENWORK_SERVER_CONFIG` | /data/openwork-orchestrator/server.json | Persistent OpenWork server configuration file. |
| `OPENWORK_APPROVAL_TIMEOUT_MS` | 30000 | Approval request timeout in milliseconds. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** TypeScript, JavaScript, MDX, CSS, Shell, Swift, PowerShell, HTML, Go Template, Dockerfile, NSIS

[View on Railway →](https://railway.com/deploy/openwork)
