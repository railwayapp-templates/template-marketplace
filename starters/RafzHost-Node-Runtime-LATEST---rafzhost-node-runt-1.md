# Deploy RafzHost Node Runtime LATEST on Railway

Ubuntu 24.04 + Node LTS + PM2 + OpenSSH.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rafzhost-node-runt-1)

## About

**Ubuntu 24.04** with Node.js LTS, PM2 and OpenSSH. HTTP health on 8080, SSH on 2222 via TCP proxy. Ready for bots and long-running Node processes.

![RafzHost](https://img101.pixhost.cc/images/77/546441106_skyzopedia.jpg)

Clean Ubuntu 24.04 image with OpenSSH, Node.js LTS, npm and PM2. SSH listens on port 2222 (configurable). Railway TCP proxy maps a public host:port to 2222. An HTTP `/health` endpoint runs on 8080 so the service has a normal public HTTP domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RafzHost Node Runtime LATEST | [Rafflie-CH/rafzhost-ubuntu](https://github.com/Rafflie-CH/rafzhost-ubuntu) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOSTNAME` | rafz-vps | Optional. Custom container hostname. |
| `SSH_PORT` | 2222 | Optional. Internal SSH listen port. TCP proxy must target this port. Default 2222. |
| `SSH_USER` | (secret) | Optional. SSH login username. Default root. |
| `SSH_PASSWORD` | (secret) | Required. SSH login password for SSH_USER / root. |
| `ROOT_PASSWORD` | (secret) | Optional. Alias of SSH_PASSWORD. Leave empty if SSH_PASSWORD is set. |
| `AUTHORIZED_KEYS` | - | Optional. SSH public key(s) for key-based login. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 2222

**Category:** Starters · **Languages:** Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/rafzhost-node-runt-1)
