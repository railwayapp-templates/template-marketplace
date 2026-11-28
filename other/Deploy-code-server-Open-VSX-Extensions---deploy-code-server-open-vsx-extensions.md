# Deploy Deploy code-server Open VSX Extensions on Railway

Install VS Code extensions from Open VSX or VSIX files

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-code-server-open-vsx-extensions)

## About

This template runs code-server 4.141.0 with the Open VSX registry wired in, so VS Code extensions install straight from the Extensions view and stay on the /home/coder volume. Built for developers moving off Codespaces.

Extensions, settings and workspace all live on your own Railway volume mounted at /home/coder, so nothing about your editor setup sits on a vendor account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| code-server | `codercom/code-server:4.141.0@sha256:72ab24b5680ee597dd647b30d82625752f40109b5f61bef90ffbf1ea1f02dbb8` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port code-server listens on; the public domain routes here. |
| `PASSWORD` | (secret) | Login password, generated per deploy. Copy it from this Variables tab to sign in. |
| `ENTRYPOINTD` | /home/coder/.entrypoint.d | Executable scripts in /home/coder/.entrypoint.d run as coder on every boot (e.g. apt installs). |
| `DEFAULT_WORKSPACE` | /home/coder/workspace | Folder the editor opens by default (/home/coder/workspace); keep it under /home/coder, the volume. |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; W="${DEFAULT_WORKSPACE:-/home/coder/workspace}"; if [ "$(stat -c %u /home/coder)" != 1000 ]; then cp -an /etc/skel/. /home/coder/; chown -R 1000:1000 /home/coder; echo "volume: /home/coder handed to coder (uid 1000)"; fi; runuser -u coder -- mkdir -p "$W" "${ENTRYPOINTD:-/home/coder/.entrypoint.d}"; exec runuser -u coder -- /usr/bin/entrypoint.sh --bind-addr 0.0.0.0:8080 --disable-telemetry --enable-remote-storage "$W"'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/coder`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-code-server-open-vsx-extensions)
