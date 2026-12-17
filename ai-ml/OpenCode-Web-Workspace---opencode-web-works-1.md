# Deploy OpenCode Web Workspace on Railway

OpenCode AI coding agent in your browser, with a persistent workspace

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opencode-web-works-1)

## About

OpenCode is an open-source AI coding agent that works with Claude, GPT, Gemini and many other models. This template runs the OpenCode server and its built-in web UI on Railway, so you can start coding sessions from any browser or attach the OpenCode terminal client to a remote, always-on workspace.

The template runs the official OpenCode image in server mode as a single service. A volume holds everything that should survive a redeploy: the project workspace, session history, provider sign-ins and configuration. The web UI and API are password-protected with a password generated at deploy time, and the same password works for the terminal client. No database is needed. You bring your own model provider, either by signing in from the web UI or by adding a provider API key as a service variable.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenCode | `ghcr.io/anomalyco/opencode:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 4096 | Port OpenCode listens on and Railway routes traffic to. |
| `XDG_DATA_HOME` | /data/share | Keeps OpenCode sessions and auth data on the volume. |
| `XDG_CONFIG_HOME` | /data/config | Keeps OpenCode configuration on the volume. |
| `OPENCODE_PASSWORD` | (secret) | Generated password for the OpenCode web UI and API. The username is opencode. |
| `OPENCODE_SERVER_PASSWORD` | (secret) | Same password under the variable name older OpenCode releases read. |

## Configuration

- **Start command:** `sh -c 'mkdir -p /data/workspace && cd /data/workspace && exec opencode serve --hostname 0.0.0.0 --port 4096'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/opencode-web-works-1)
