# Deploy Kali Linux on Railway

Kali Linux Pro Stack: XFCE desktop, Firefox, Nmap and persistent files.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kali)

## About

Kali Pro Stack runs a private **Kali Linux Rolling XFCE desktop in your browser**, with a terminal, Firefox ESR and persistent personal files. Open the HTTPS address, sign in and use the desktop without installing a VNC client.

This is a real Kali Linux Rolling userspace built from the official distribution image. It includes XFCE, TigerVNC, noVNC and a password-protected reverse proxy. The browser communicates through HTTPS and WebSockets. Internal VNC and WebSocket listeners are bound to loopback, so there is no public raw VNC port.

A persistent Railway volume at `/config` stores the Linux user's home directory, downloads, desktop settings and Firefox profile. The runtime seeds a new profile once, preserves existing files on later starts, checks that the graphical session is ready and shuts down its child processes when Railway stops the service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kali | [XavTo/Railway-Linux-Desktops](https://github.com/XavTo/Railway-Linux-Desktops) (root: /kali) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PASSWORD` | (secret) | - |
| `CUSTOM_USER` | (secret) | Username for browser sign-in. Default: admin. Use the generated PASSWORD as your password. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/kali)
