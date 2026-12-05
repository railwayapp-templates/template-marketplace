# Deploy code-server on Railway

VS Code in the browser: password login, Node, Python, sudo, persistent home

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/code)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/code?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=code-server)

[code-server](https://github.com/coder/code-server) runs VS Code in your browser: the editor, extensions, the integrated terminal and Git, on a server you can reach from any device. This template runs it on Railway behind a password, with Node.js, Python and build tools ready in the terminal, and a volume that keeps your projects, settings and extensions across redeploys.

This is a community template, not made or supported by Coder or Microsoft.

code-server needs a long-running server with storage that survives restarts, a password in front of it, and a public HTTPS address that passes WebSockets. Railway gives it all three. This template:

- opens on a password generated at deploy time (the `PASSWORD` variable)
- keeps `/home/coder` on a volume: your projects in `~/workspace`, extensions, settings, shell history and anything you install with `npm -g --prefix ~/.local` or `pip install --user`
- prepares the volume for the `coder` user, so the editor and terminal never hit permission errors
- adds Node.js LTS with npm and npx, Python 3 with pip and venv, gcc and make, ripgrep, jq, tmux and zip to the official image

**Open it:** visit the service's domain and enter the `PASSWORD` from the service's Variables tab.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| code-server | `ghcr.io/two-workspaces/code-server:08ba80e` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port code-server listens on. Do not change |
| `PASSWORD` | (secret) | Password for the editor login. Anyone with it gets a terminal with sudo, so keep it strong |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/coder`

**Category:** Other

[View on Railway →](https://railway.com/deploy/code)
