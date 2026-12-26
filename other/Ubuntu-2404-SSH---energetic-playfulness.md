# Deploy Ubuntu 24.04 SSH on Railway

Ubuntu 24.04 SSH server (OpenSSH) with TCP proxy. SSH in as root.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/energetic-playfulness)

## About

Ubuntu 24.04 container running an OpenSSH server, reachable over Railway's TCP
proxy. Deploy, then SSH in as `root` with a password generated for you.

This template runs `ubuntu:24.04` with `openssh-server`. Set the `VERSION`
variable to pick another Ubuntu release (e.g. `22.04`, `24.04`, `25.10`). At boot the entrypoint
sets root's password from the `SSH_PASSWORD` variable and starts `sshd` on port
`2222`. Railway's TCP proxy forwards a public `host:port` to that port, so you can
connect from any terminal with a standard SSH client.

The service is stateless — everything is baked into the image and the password
comes from an environment variable, so redeploys are safe.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ubuntu-ssh-railway | [TailsXVIP/ubuntu-ssh-railway](https://github.com/TailsXVIP/ubuntu-ssh-railway) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `VERSION` | 24.04 | Ubuntu release for the base image: e.g. 22.04, 24.04, 25.10 |
| `SSH_PORT` | 2222 | sshd port (default 2222) |
| `SSH_USER` | (secret) | SSH login user (default root) |
| `SSH_PASSWORD` | (secret) | Auto-generated password, e.g. ${{secret(24)}}. View it in the service Variables tab after deploy. |
| `WEB_PASSWORD` | (secret) | Password to open the info page: https://<domain>/?key=<WEB_PASSWORD> |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 2222
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/energetic-playfulness)
