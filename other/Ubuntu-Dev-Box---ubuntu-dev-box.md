# Deploy Ubuntu Dev Box on Railway

Ubuntu 26.04 dev box: SSH, web terminal, Claude Code, Codex and tuios.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-dev-box)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/ubuntu-dev-box?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=ubuntu-dev-box)

This template gives you an always-on Ubuntu 26.04 dev box with [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and the [OpenAI Codex CLI](https://github.com/openai/codex) pre-installed. Open your Railway domain for a terminal in the browser, or SSH in through Railway's TCP proxy. The browser terminal is a `tmux` session, so a job you start from your laptop is still running when you reconnect from your phone. Your home directory lives on a volume, so repos, agent logins, GitHub auth and dotfiles survive every redeploy.

One service, one volume. The image ships `claude`, `codex`, `git`, `gh`, Node 24, Python 3 + `uv`, `tmux`, [`tuios`](https://github.com/Gaurav-Gosain/tuios), `ripgrep`, `jq`, `vim`, build tools and an OpenSSH server. A `ttyd` web terminal (basic-auth gated) opens a `tmux` session named `main`; `sshd` (password or key) gives you a shell, and `tmux attach -t main` joins the same session. SSH host keys are stored on the volume, so your client never sees a "host key changed" warning after a redeploy. Both agents are optional: the box is a plain Ubuntu shell until you sign one in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ubuntu-dev-box | `ghcr.io/two-workspaces/ubuntu-dev-box:16f63bd` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the box. |
| `PORT` | 7681 | Port of the browser terminal. Do not change. |
| `GH_TOKEN` | (secret) | Optional. GitHub token so `gh` and git pushes work without an interactive login. |
| `WEB_USER` | (secret) | Username for the browser terminal login. |
| `MULTIPLEXER` | tmux | What the browser terminal opens: `tmux` (default) or `tuios`, a tiling window manager that tracks your coding agents. |
| `WEB_PASSWORD` | (secret) | Password for the browser terminal login. This gates root access to the box - keep it strong. |
| `ROOT_PASSWORD` | (secret) | Password for `ssh root@<tcp-proxy-host> -p <port>`. Clear it to allow key-only SSH login. |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI API key for Codex. Leave empty to sign in with your ChatGPT plan inside the box: `codex login --device-auth`. |
| `AUTHORIZED_KEYS` | - | SSH public key(s), one per line, for key-based root login. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Anthropic API key, if you prefer pay-as-you-go over a subscription login. |
| `CLAUDE_CODE_OAUTH_TOKEN` | (secret) | Optional. Token from `claude setup-token` on your own machine (Pro/Max subscription). Leave empty to run /login inside the box instead. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 22
- **Volume:** `/root`

**Category:** Other

[View on Railway →](https://railway.com/deploy/ubuntu-dev-box)
