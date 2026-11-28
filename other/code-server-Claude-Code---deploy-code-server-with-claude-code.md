# Deploy code-server Claude Code on Railway

Run Claude Code in a browser VS Code you host

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-code-server-with-claude-code)

## About

Claude Code inside a browser VS Code you control. code-server 4.141.0 runs on Railway with a persistent home on a volume, so the installer, your login and history survive redeploys. Open the domain, paste the password, and the agent sits beside your code.

code-server is Coder's MIT-licensed VS Code server. It serves the editor, terminal, git, debugging and extensions to any browser. This template pins codercom/code-server:4.141.0 by tag and digest, exposes port 8080, health-checks /healthz and mounts a volume at /home/coder.

Claude Code installs with the native installer, curl -fsSL https://claude.ai/install.sh | bash. That puts a launcher at ~/.local/bin/claude and versions under ~/.local/share/claude/versions, no Node.js involved.

The container starts as root only long enough to chown the volume to uid 1000 and seed shell files, then drops privileges. The editor and terminals never run as root, and that chown runs on first boot only.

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

[View on Railway →](https://railway.com/deploy/deploy-code-server-with-claude-code)
