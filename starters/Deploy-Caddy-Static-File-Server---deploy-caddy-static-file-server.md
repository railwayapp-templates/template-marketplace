# Deploy Deploy Caddy Static File Server on Railway

Serve and browse files over HTTPS with Caddy file_server

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-caddy-static-file-server)

## About

This template runs Caddy as a file server on Railway, serving a site root with file_server so you can publish downloads with directory listings or host a private share.

This template runs the official Caddy 2.11.7 image as one service called caddy.

Your files and config stay in your own Railway project. Railway handles the build, runtime, and PORT injection.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| caddy | `ghcr.io/onepush-dev/caddy:2.11.7` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | HTTP listen port. Railway injects this automatically. | HTTP listen port. Railway injects this automatically. |
| `UPSTREAM` | Optional reverse-proxy target as host:port. When empty, Caddy serves static files from /srv. | Optional reverse-proxy target as host:port. When empty, serves static files from /srv. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters

[View on Railway →](https://railway.com/deploy/deploy-caddy-static-file-server)
