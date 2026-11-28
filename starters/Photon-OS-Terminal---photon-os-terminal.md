# Deploy Photon OS Terminal on Railway

Minimal Photon OS 5.0 browser terminal with persistent storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/photon-os-terminal)

## About

A Photon OS shell that runs in your browser. It runs VMware Photon OS 5.0 with [ttyd](https://github.com/tsl0922/ttyd) serving a real Bash shell over HTTPS, protected by a username and password that Railway generates for you. Open the URL, log in, and you have a root prompt. No SSH keys, no VPN, no local install.

Hosting a browser terminal means three things: keeping a long-lived container alive, putting it behind authentication on a public URL, and making its filesystem survive restarts. This template does all three. The image is built from a Dockerfile, ttyd starts with HTTP basic auth, and a volume is mounted at `/root` so your home directory, your checkouts and anything you install stay put across redeploys and restarts.

Photon OS is VMware's minimal container host Linux, tuned for small footprint and fast boot. It uses `tdnf`, a lighter reimplementation of dnf, and keeps the package set deliberately narrow. If your organisation runs Photon on vSphere or Tanzu, this is the matching userland.

Railway terminates TLS and assigns the public domain automatically, so the terminal is reachable the moment the first deploy goes green. There is nothing to configure after you click Deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| photon-railway | [Amritasha/photon-railway](https://github.com/Amritasha/photon-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 7681 | Port the ttyd web terminal listens on. Matches the service HTTP port. |
| `PASSWORD` | (secret) | Password for the web terminal, generated once at deploy. Find it under this service’s Variables tab after deploying. |
| `USERNAME` | (secret) | Username for the web terminal login. Change it if you prefer something other than root. |
| `INSTALL_CLAUDE_CODE` | false | Set to true to install Claude Code into the terminal on first boot. Off by default; it needs a Claude Pro/Max/Team account or a funded ANTHROPIC_API_KEY. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root`

**Category:** Starters · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/photon-os-terminal)
