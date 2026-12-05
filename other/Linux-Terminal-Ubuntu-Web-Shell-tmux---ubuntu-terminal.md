# Deploy Linux Terminal | Ubuntu Web Shell + tmux on Railway

Ubuntu 24.04 Linux shell in the browser. tmux, persistent.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-terminal)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/ubuntu-terminal?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=ubuntu-terminal)

This template gives you an [always-on Ubuntu 24.04 shell](https://github.com/two-workspaces/terminal). Open your Railway domain for a terminal in the browser, or reach it from your own terminal with `railway ssh`. Both can share the same `tmux` session, so a job you start from your laptop is still running when you reconnect from your phone. Your home directory lives on a volume, so repos, GitHub auth and dotfiles survive every redeploy.

One service, one volume. The image ships `git`, `gh`, Python 3 + `uv`, `tmux`, `ripgrep`, `jq`, `vim`, build tools. A `ttyd` web terminal (basic-auth gated) drops you into a `tmux` session named `main`, so you can start a long job from your laptop and pick it up from your phone.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ubuntu-terminal | `ghcr.io/two-workspaces/terminal:23da3fc` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the box. |
| `PORT` | 7681 | Port of the browser terminal. Do not change. |
| `GH_TOKEN` | (secret) | Optional. GitHub token so `gh` and git pushes work without an interactive login. |
| `WEB_USER` | (secret) | Username for the browser terminal login. |
| `WEB_PASSWORD` | (secret) | Password for the browser terminal login. This gates root access to the box - keep it strong. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root`

**Category:** Other

[View on Railway →](https://railway.com/deploy/ubuntu-terminal)
