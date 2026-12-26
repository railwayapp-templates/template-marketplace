# Deploy TERMINAL Panel on Railway

One-click VPN panel with built-in VLESS+REALITY Xray node.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/terminal-panel)

## About

TERMINAL Panel is a self-hosted VPN management panel with a built-in Xray node. This Railway template runs both the panel and a local **VLESS + REALITY** server inside the same service — no separate VPS, SSH keys, or systemd setup are needed.

Railway builds the service from the repository `Dockerfile` and keeps the panel running as a single non-root container. The template attaches:

- A persistent Railway Volume at `/data` for SQLite, the master key, backups, the Xray binary, and node configuration.
- A public HTTPS domain forwarding to panel port `8080`.
- A Railway TCP Proxy targeting the local Xray port `24443`.
- Service variables for one-click setup, including an auto-generated 32-byte `TERMINAL_MASTER_KEY`.

On first boot the panel creates a local Xray node, installs the pinned Xray release into `/data`, validates and applies a VLESS + REALITY configuration, and creates a default VPN user. No manual server registration or SSH connection is required.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| terminal-panel | [terminal-rty/terminal-panel](https://github.com/terminal-rty/terminal-panel) (branch: main) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Panel HTTP port used by the public HTTPS domain |
| `TERMINAL_LOCAL_XRAY` | 1 | Run and manage an Xray node inside this service |
| `TERMINAL_MASTER_KEY` | - | Auto-generated base64 32-byte key for encrypting secrets at rest |
| `TERMINAL_SETUP_MODE` | open | Open first-run setup lets the first visitor create the owner account |
| `TERMINAL_LOCAL_XRAY_AUTO` | 1 | Create the local node and run AUTO setup on first boot |
| `TERMINAL_LOCAL_XRAY_PORT` | 24443 | Internal Xray listener port (kept separate from PORT) |

## Configuration

- **Healthcheck:** `/login.html`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 24443
- **Volume:** `/data`

**Category:** Other · **Tags:** vpn, xray, vless, reality, proxy, panel · **Languages:** JavaScript, CSS, HTML, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/terminal-panel)
