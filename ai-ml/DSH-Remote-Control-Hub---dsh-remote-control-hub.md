# Deploy DSH Remote Control Hub on Railway

Self-hosted mobile hub to monitor, steer & approve AI coding sessions

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dsh-remote-control-hub)

## About

Hosting DSH Remote Control Hub runs a single lightweight Node.js container protected by your `HUB_TOKEN` admin password. Your local Mac or Linux computers run a 1-line background daemon (`connect-host.sh`) that connects **outbound** over HTTPS to your Railway Hub—meaning your development machines never need a public IP or router port forwarding. Active session metadata and live incremental SSE streams (`state_delta`) stay fast and responsive, while project source files, screenshots, and `HTTP 206` videos stream directly on demand from your computer.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| DSH Remote Control Hub | `ghcr.io/oscarka/pocketagents:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | 端口 |
| `HUB_TOKEN` | (secret) | Admin password to unlock Control Hub (控制台登录密码) |
| `VAPID_SECRET` | (secret) | 自动为每个用户生成独立的手机锁屏推送密钥 |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/dsh-remote-control-hub)
