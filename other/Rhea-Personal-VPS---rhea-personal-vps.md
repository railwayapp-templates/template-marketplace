# Deploy Rhea Personal VPS on Railway

Dedicated single-user personal VPS node for Rhea Charts.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rhea-personal-vps)

## About

Deploy your own dedicated, single-user Rhea Personal VPS instance connected to your Rhea Charts account.

Rhea Personal VPS is a lightweight Go service that runs in your own Railway project with encrypted storage and a public HTTPS endpoint.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| rhea-vps | [Dlaby23/rhea-personal-node](https://github.com/Dlaby23/rhea-personal-node) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `RHEA_NODE_TOKEN` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** Go, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/rhea-personal-vps)
