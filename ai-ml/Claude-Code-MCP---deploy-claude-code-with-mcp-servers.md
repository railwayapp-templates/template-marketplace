# Deploy Claude Code MCP on Railway

Run Claude Code with MCP servers on an always-on Ubuntu box

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-claude-code-with-mcp-servers)

## About

This template runs Claude Code on an always-on Ubuntu 26.04 box, reachable by browser or SSH. Built for developers who want MCP tools in their terminal agent.

This template gives you an Ubuntu 26.04 LTS box with Claude Code 2.1.314 installed, reachable from a browser terminal and over SSH on one tmux session.

Railway runs the container, terminates TLS on the web terminal, proxies SSH, and handles restarts. You still own the box.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ubuntu | `ghcr.io/onepush-dev/ubuntu-claude-code:26.04-claude2.1.314` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Container timezone. |
| `PORT` | 7681 | Port of the ttyd web terminal behind the public domain (7681). |
| `SSH_PORT` | 2222 | Port sshd listens on; Railway's TCP proxy forwards to it (2222). |
| `TMUX_SESSION` | main | Name of the tmux session shared by browser and SSH, where Claude Code keeps running. |
| `SUDO_NOPASSWD` | true | Let the terminal user run sudo without a password. |
| `TERMINAL_USER` | (secret) | Linux user for browser and SSH logins (default ubuntu). |
| `TERMINAL_TITLE` | Ubuntu + Claude Code | Browser tab title of the web terminal. |
| `TTYD_FONT_SIZE` | 15 | Font size of the browser terminal. |
| `TMUX_AUTO_ATTACH` | true | Attach interactive SSH logins to the shared tmux session. |
| `TTYD_MAX_CLIENTS` | 0 | Max simultaneous browser clients (0 = unlimited). |
| `SSH_PASSWORD_AUTH` | (secret) | Allow SSH password logins; set false for key-only SSH. |
| `TERMINAL_PASSWORD` | (secret) | Login password for the web terminal and SSH, generated per deploy. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 2222
- **Volume:** `/home`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-claude-code-with-mcp-servers)
