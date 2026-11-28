# Deploy code-server on Railway

VS Code in the browser, running on your own Railway service

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/code-server-5)

## About

[code-server](https://github.com/coder/code-server) runs VS Code on a remote server and serves it in the browser, so you can code from any device.

This template runs the official `codercom/code-server:latest` image with a persistent volume at `/home/coder` for your projects, extensions and settings. A random login password is generated and stored in the `PASSWORD` variable of the service. Open the service's Variables tab in Railway to read it, then open the public URL and sign in with it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| code-server | `codercom/code-server:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'sudo chown -R coder:coder /home/coder; exec /usr/bin/entrypoint.sh --bind-addr 0.0.0.0:8080 /home/coder'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/coder`

**Category:** Other

[View on Railway →](https://railway.com/deploy/code-server-5)
