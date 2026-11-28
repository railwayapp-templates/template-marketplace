# Deploy OpenChamber on Railway

Password-protected web UI for the OpenCode coding agent

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openchamber)

## About

[OpenChamber](https://github.com/openchamber/openchamber) is a web and desktop interface for the [OpenCode](https://opencode.ai) AI coding agent: chat with agents, review diffs, manage sessions, run a terminal and work on git repositories from any browser, including your phone. This template runs it as a private, always-on coding agent in the cloud.

This template builds the official Docker image from the repository and runs it as one service:

- OpenChamber on port 3000 with a public domain, with OpenCode started inside the container
- Password protection on the web UI, with a generated OPENCHAMBER_UI_PASSWORD
- A persistent volume at /data holding OpenChamber settings, OpenCode config, auth and sessions, the SSH key and your workspaces
- OpenCode starts in /home/openchamber/workspaces, which lives on the volume

The first build takes a few minutes.

**After deploy:**

1. Open the service Variables tab and copy OPENCHAMBER_UI_PASSWORD.
2. Open https://YOUR-RAILWAY-DOMAIN and sign in with it.
3. Connect a model provider in the OpenChamber settings (OpenCode supports Anthropic, OpenAI, OpenRouter, GitHub Copilot, local-compatible APIs and more). Credentials are stored on the volume.
4. Clone a repository into /home/openchamber/workspaces from the built-in terminal and open it as a project.
5. For private git over SSH, copy the public key printed in the deploy logs (or run `cat ~/.ssh/id_ed25519.pub` in the terminal) and add it to your git host. It is generated once and kept on the volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenChamber | [openchamber/openchamber](https://github.com/openchamber/openchamber) (branch: main) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port OpenChamber listens on; the public domain targets it. |
| `OPENCHAMBER_UI_PASSWORD` | (secret) | Generated password for the web UI. Required, because the UI is public. |
| `OPENCHAMBER_OPENCODE_CWD` | /home/openchamber/workspaces | Default working directory for OpenCode, kept on the volume. Clone your repositories here. |

## Configuration

- **Start command:** `/bin/sh -c "mkdir -p /data/home && for d in .config .local .ssh workspaces; do if [ ! -e /data/home/$d ]; then if [ -d /home/openchamber/$d ]; then cp -a /home/openchamber/$d /data/home/; else mkdir -p /data/home/$d; fi; fi; rm -rf /home/openchamber/$d; ln -s /data/home/$d /home/openchamber/$d; done; chown -R 1000:1000 /data/home && exec setpriv --reuid=1000 --regid=1000 --init-groups sh /home/openchamber/openchamber-entrypoint.sh"`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** TypeScript, JavaScript, MDX, CSS, Java, Swift, HTML, Shell, Nix, Dockerfile, Ruby, Zig, NSIS

[View on Railway →](https://railway.com/deploy/openchamber)
