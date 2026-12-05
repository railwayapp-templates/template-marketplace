# Deploy Linux on Railway

Linux server: web terminal, apps that stay up, installs that persist.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/linux)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/linux?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=linux)

This template gives you an [always-on Ubuntu 24.04 server](https://github.com/two-workspaces/linux) you can actually host things on. A plain Linux container forgets everything outside its volume on every redeploy and has nothing to keep your programs running. Here `apt install` sticks, programs you register with `svc` restart after crashes and redeploys, and whatever listens on port 8080 is served at your Railway domain.

One service, one volume at `/data`. You reach the box in three ways:

- **The Railway domain** serves your app on port 8080, or a welcome page until something listens there.
- **`/terminal/`** on the same domain is a password-protected web terminal.
- **`railway ssh`** from your own terminal opens a shell in the box.

The web terminal is a `tmux` session named `main`, and `tmux attach -t main` joins it from `railway ssh`.

What persists:

- **Your home directory and `/srv`** live on the volume.
- **Packages you `apt install`** are recorded on the volume, together with any apt sources and keys you added, and reinstalled on boot.
- **Services** you add with `svc` are a script plus a supervisor entry on the volume. They start again after every redeploy.
- **Your crontab** is kept on the volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| linux | `ghcr.io/two-workspaces/linux:930f607` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the server. |
| `PORT` | 7681 | Port of the server's web front (app, /terminal/, /healthcheck). Do not change. |
| `APP_PORT` | 8080 | Port your app listens on inside the server. Whatever runs there is served at this service's Railway domain. |
| `WEB_USER` | (secret) | Username for the web terminal at /terminal/. |
| `WEB_PASSWORD` | (secret) | Password for the web terminal at /terminal/. This gates root access to the server - keep it strong. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/linux)
