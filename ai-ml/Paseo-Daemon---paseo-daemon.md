# Deploy Paseo Daemon on Railway

Paseo Daemon [Nov '26] (Claude Code/Codex/OpenCode/Pi Agents) Self Host

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paseo-daemon)

## About

Run the Paseo daemon on Railway and move your coding agents off your laptop. Claude Code, Codex, OpenCode and Pi run in the cloud around the clock, and you manage them from the Paseo desktop app, the mobile app, the CLI or the bundled web UI. Close your laptop, and the agents keep working.

> **Required first step:** after the first deploy, open the service's deploy logs, copy the GitHub login code, and authorize it at [github.com/login/device](https://github.com/login/device). The daemon cannot clone your repos until you do. No coding agents are bundled either, so install yours from a Paseo terminal (see [Installing coding agents](#installing-coding-agents)).

Paseo is a free, open-source agentic development environment. The desktop app bundles its own daemon, which means agents normally run on your own machine and use its CPU, RAM, battery and network. If the machine sleeps, the agents stop.

This template runs the daemon headless from the official `ghcr.io/getpaseo/paseo` image. The daemon serves its API, WebSocket and web UI on one HTTPS domain. Your devices become thin clients, and the workloads run on Railway.

- **Paseo daemon**: runs agents, worktrees, terminals and sessions, and serves the web UI on port `6767`
- **Volume**: persists daemon state, agent logins (`.claude`, `.codex`) and your workspace across redeploys
- **HTTPS domain**: Railway terminates TLS and proxies WebSockets to the daemon
- **Password auth**: `PASEO_PASSWORD` is generated at deploy time and protects the API and WebSocket

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Paseo | `ghcr.io/getpaseo/paseo:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 6767 | Default PORT is 6767 |
| `PASEO_PASSWORD` | (secret) | Password use to connect |
| `PASEO_HOSTNAMES` | - | Allowed hostnames, healthcheck one is required. |
| `PASEO_TRUSTED_PROXIES` | true | Trust proxies |

## Configuration

- **Start command:** `bash -c 'export PATH="$HOME/.local/bin:$PATH"; as(){ if [ "$(id -u)" = 0 ]; then gosu paseo "$@"; else "$@"; fi; }; gitid(){ as gh auth setup-git; if [ -z "$(as git config --global user.email)" ]; then l=$(as gh api user --jq .login); i=$(as gh api user --jq .id); as git config --global user.name "$l"; as git config --global user.email "$i+$l@users.noreply.github.com"; echo "[setup] git identity set to $l"; fi; }; if [ "$(id -u)" = 0 ]; then mkdir -p "$HOME/workspace" "$HOME/.local/bin"; if ! command -v gh >/dev/null; then a=$(dpkg --print-architecture); u=$(curl -fsSLI -o /dev/null -w %{url_effective} https://github.com/cli/cli/releases/latest); v=${u##*/v}; curl -fsSL "https://github.com/cli/cli/releases/download/v$v/gh_${v}_linux_$a.tar.gz" | tar xz -C /tmp && cp "/tmp/gh_${v}_linux_$a/bin/gh" "$HOME/.local/bin/gh" && echo "[setup] installed gh $v" || echo "[setup] gh install failed"; fi; find "$HOME" -maxdepth 3 -xdev -user 0 -exec chown paseo:paseo {} +; if [ ! -L /workspace ]; then rm -rf /workspace && ln -s "$HOME/workspace" /workspace; fi; fi; cd "$HOME"; command -v claude >/dev/null || as bash -c "curl -fsSL https://claude.ai/install.sh | bash"; if as gh auth status >/dev/null 2>&1; then gitid; else ( until echo "[setup] GitHub not connected: open https://github.com/login/device and enter the code below"; echo | as gh auth login --web -h github.com -p https 2>&1; do sleep 5; done; echo "[setup] GitHub connected"; gitid ) & fi; exec /usr/bin/tini -- /usr/local/bin/paseo-docker-entrypoint'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/paseo`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/paseo-daemon)
