# Deploy code-server on Railway

VS Code in your browser with Node, Python, Claude Code and Codex

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/code-server-6)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/code-server-6?utm_campaign=code-server)

![code-server in the browser](https://raw.githubusercontent.com/INAPP-Mobile/code-server/main/assets/screenshot.png)

code-server is VS Code running on a server, accessed in your
browser: editor, integrated terminal, extensions, and git, from any
device. This template preinstalls Node.js, Python, and the Claude
Code and Codex CLIs, keeps your whole home directory on a persistent
volume, and asks for one thing at deploy — the password you sign in
with. Choose a strong one: anyone with it gets a terminal.

What gets deployed:

- **code-server 4.151.0** — official upstream image, pinned by digest
- **Node.js 22 + Python 3** with build tools, ready in the terminal
- **Claude Code and Codex CLIs** preinstalled at build time
- **Persistent volume at `/home/coder`** — workspace, settings, and
  extensions survive redeploys

One service, no companions. The entrypoint runs as root only to hand
the root-owned volume to the `coder` user and seed a welcome
workspace, then code-server runs as that normal user, bound to
Railway's injected port. Telemetry and the update check are off, and
Railway healthchecks the unauthenticated `/healthz` endpoint.

The first build takes a few minutes because Node, Python, and the
agent CLIs are installed into the image — that is deliberate, so a
fresh deploy opens ready to work instead of downloading toolchains
on first boot while the healthcheck waits.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| code-server | [INAPP-Mobile/code-server](https://github.com/INAPP-Mobile/code-server) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/coder`

**Category:** Starters · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/code-server-6)
