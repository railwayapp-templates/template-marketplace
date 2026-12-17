# Deploy OpenCode Web Workspace on Railway

OpenCode AI coding agent in your browser, with a persistent workspace

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opencode-web-workspace)

## About

OpenCode is an open-source AI coding agent. This template runs its server and web UI on Railway, so you can open a browser tab from any device, point the agent at a repository and keep working where you left off. The workspace, sessions and provider logins live on a persistent volume.

The template deploys one service from the official OpenCode container image. It starts opencode serve on port 4096 inside /data/workspace and puts the web UI behind a password that Railway generates at deploy time. A volume mounted at /data holds the workspace folder, OpenCode session history, and config and credentials, so a redeploy or restart does not wipe your work. After deploying, open the public URL, sign in with the username opencode and the generated OPENCODE_PASSWORD, connect a model provider from the UI, then clone a repository into the workspace from the built-in terminal.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenCode | `ghcr.io/anomalyco/opencode:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 4096 | Port the OpenCode server listens on. Matches the public HTTP proxy port; leave at 4096. |
| `XDG_DATA_HOME` | /data/share | Where OpenCode stores sessions and provider logins. Kept on the /data volume so they persist. |
| `XDG_CONFIG_HOME` | /data/config | Where OpenCode stores its config. Kept on the /data volume so it persists. |
| `OPENCODE_PASSWORD` | (secret) | Generated password for the OpenCode web UI. Sign in with username opencode and this value. |
| `OPENCODE_SERVER_PASSWORD` | (secret) | Password the OpenCode server enforces with HTTP basic auth. Mirrors OPENCODE_PASSWORD. |

## Configuration

- **Start command:** `sh -c 'mkdir -p /data/workspace && cd /data/workspace && exec opencode serve --hostname 0.0.0.0 --port 4096'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/opencode-web-workspace)
