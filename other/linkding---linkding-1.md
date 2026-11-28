# Deploy linkding on Railway

Self-hosted bookmark manager, minimal and fast

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/linkding-1)

## About

[linkding](https://github.com/sissbruecker/linkding) is a self-hosted bookmark manager that is designed to be minimal, fast and easy to set up.

This template runs the official `sissbruecker/linkding:latest` image with a persistent volume at `/etc/linkding/data` (SQLite database, favicons, snapshots). An admin account named `admin` is created on first start; its password is the generated `LD_SUPERUSER_PASSWORD` variable on the service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| linkding | `sissbruecker/linkding:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `LD_SUPERUSER_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'export LD_SUPERUSER_NAME=admin; exec ./bootstrap.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/etc/linkding/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/linkding-1)
