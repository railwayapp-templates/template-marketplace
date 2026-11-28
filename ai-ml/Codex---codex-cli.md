# Deploy Codex on Railway

OpenAI Codex CLI box: browser terminal + SSH, git, gh, Node, home persists

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/codex-cli)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/codex-cli?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=codex)

This template gives you an always-on Ubuntu 24.04 workstation with the [OpenAI Codex CLI](https://github.com/openai/codex) pre-installed. Open your Railway domain for a terminal in the browser, or SSH in through Railway's TCP proxy. Your home directory lives on a volume, so repos, your Codex login, GitHub auth and dotfiles survive every redeploy.

One service, one volume. The image ships `codex`, `git`, `gh`, Node 22, Python 3 + `uv`, `tmux`, `ripgrep`, `jq`, `vim`, build tools and an OpenSSH server. A `ttyd` web terminal (basic-auth gated) and `sshd` (password or key) both drop you into the same `tmux` session, so you can start a long Codex run from your laptop and pick it up from your phone. SSH host keys are stored on the volume, so your client never sees a "host key changed" warning after a redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| codex | `ghcr.io/two-workspaces/codex:9a3d469` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the box. |
| `PORT` | 7681 | Port of the browser terminal. Do not change. |
| `GH_TOKEN` | (secret) | Optional. GitHub token so `gh` and git pushes work without an interactive login. |
| `WEB_USER` | (secret) | Username for the browser terminal login. |
| `WEB_PASSWORD` | (secret) | Password for the browser terminal login. This gates root access to the box - keep it strong. |
| `ROOT_PASSWORD` | (secret) | Password for `ssh root@<tcp-proxy-host> -p <port>`. Clear it to allow key-only SSH login. |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI API key for pay-as-you-go. Leave empty to sign in with your ChatGPT plan inside the box: `codex login --device-auth`. |
| `AUTHORIZED_KEYS` | - | SSH public key(s), one per line, for key-based root login. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 22
- **Volume:** `/root`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/codex-cli)
