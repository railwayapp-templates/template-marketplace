# Deploy Paseo on Railway

Self-hosted Paseo daemon with web UI for coding agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paseo)

## About

Paseo is a self-hosted orchestrator for coding agents such as Claude Code, Codex, OpenCode, and Pi. This template deploys the official daemon and bundled web UI so you can manage agents from any browser.

This template runs the official `ghcr.io/getpaseo/paseo:latest` Docker image. The container starts the Paseo daemon and serves the web UI on port 6767. You need a persistent volume mounted at `/home/paseo` to keep daemon state and agent credentials, a strong password in the `PASEO_PASSWORD` variable, and a public domain with the target port set to 6767. After deployment you open the generated Railway domain, authenticate with the password, and begin connecting agents or installing plugins.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| railway-paseo | [jiwonme/railway-paseo](https://github.com/jiwonme/railway-paseo) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PASEO_PASSWORD` | (secret) | - |
| `PASEO_HOSTNAMES` | - | The public service or customer domain, of the form `example.up.railway.app` |
| `PASEO_TRUSTED_PROXIES` | true | - |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/paseo`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/paseo)
