# Deploy Code Server on Railway

VS Code in your browser: code-server with a persistent /config volume.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/code-server-4145)

## About

[code-server](https://github.com/coder/code-server) runs a full Visual Studio Code in your browser, on your own server, so you can code from any device. This template deploys the well-maintained LinuxServer.io image with password auth and — crucially — a persistent volume, so your projects, settings, and extensions survive redeploys.

Hosting code-server means running the VS Code server process and exposing its web UI behind a password. The catch on most platforms is persistence: code-server keeps your files, user settings, and installed extensions under its home/config directory, and on an ephemeral filesystem all of that is wiped every time the service restarts or redeploys. This template mounts a volume at `/config` — where the LinuxServer image stores the workspace, settings, and extensions — so nothing is lost. The image also fixes volume ownership automatically on boot, so there is no permissions dance.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| code-server | `linuxserver/code-server:4.145.2` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Timezone for the container. |
| `PGID` | 1000 | Group id the server runs as. Leave as is. |
| `PUID` | 1000 | User id the server runs as. Leave as is. |
| `PASSWORD` | (secret) | Password for the web UI. Copy it from this tab to log in. |
| `PROXY_DOMAIN` | - | Lets VS Code port-forwarding and some extensions work over your Railway subdomain. |
| `SUDO_PASSWORD` | (secret) | Password for sudo inside the terminal, so you can install packages. |
| `DEFAULT_WORKSPACE` | /config/workspace | Folder VS Code opens on load. Lives on the persistent volume. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/code-server-4145)
