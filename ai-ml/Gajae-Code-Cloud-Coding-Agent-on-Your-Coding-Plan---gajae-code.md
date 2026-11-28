# Deploy Gajae-Code | Cloud Coding Agent on Your Coding Plan on Railway

Gajae-Code (gjc) agent on your Claude/Codex plan. Browser terminal + SSH.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gajae-code)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/gajae-code?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=gajae-code)

[Gajae-Code](https://github.com/Yeachan-Heo/gajae-code) (`gjc`) is an open-source (MIT) coding-agent harness that runs on a coding plan you already pay for: Claude Pro/Max, ChatGPT Plus/Pro (Codex), GitHub Copilot, Cursor, Kimi, GLM, MiniMax and more, or any of 50+ API-key providers. It can plan before it edits and send its questions to Telegram, Discord or Slack so you can answer from your phone. This template runs it on an always-on Ubuntu 24.04 box that you reach from a terminal in your browser or over SSH. Your home directory lives on a volume, so repos, logins and sessions survive every redeploy.

One service, one volume at `/root`. The image contains:

- `gjc` (the official prebuilt Linux binary, checksum-verified), `git`, `gh`, Node 22, Python 3 with `uv`, `tmux`, `ripgrep`, `jq`, `vim` and build tools
- a `ttyd` web terminal behind a basic-auth login
- an OpenSSH server (password or key login)

The web terminal and SSH both drop you into the same `tmux` session. You can start a long run from your laptop and check on it from your phone. SSH host keys are stored on the volume, so your client never shows a "host key changed" warning after a redeploy.

Gajae-Code is beta software: upstream says to expect rough edges and to verify its output before relying on it for important work.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gajae-code | `ghcr.io/two-workspaces/gajae-code:528186b` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the box. |
| `PORT` | 7681 | Port of the browser terminal. Do not change. |
| `GH_TOKEN` | (secret) | Optional. GitHub token so `gh` and git pushes work without an interactive login. |
| `WEB_USER` | (secret) | Username for the browser terminal login. |
| `WEB_PASSWORD` | (secret) | Password for the browser terminal login. This gates root access to the box - keep it strong. |
| `ROOT_PASSWORD` | (secret) | Password for `ssh root@<tcp-proxy-host> -p <port>`. Clear it to allow key-only SSH login. |
| `AUTHORIZED_KEYS` | - | SSH public key(s), one per line, for key-based root login. |
| `OPENROUTER_API_KEY` | (secret) | Optional. Any provider key works the same way (ANTHROPIC_API_KEY, OPENAI_API_KEY, GEMINI_API_KEY...). Leave empty to /login with your coding plan inside the box. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 22
- **Volume:** `/root`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/gajae-code)
