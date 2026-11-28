# Deploy code-server 4 VS Code in Your Browser on Railway

VS Code in your browser with a password, saved home, Node.js and Python.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/code-server-4-vs-code-in-your-browser)

## About

code-server is Coder's open-source build of VS Code that runs on a server and opens in any browser. This template deploys code-server 4.145.2 behind its own password login, with a persistent home directory for your projects, extensions and settings, and a ready toolchain: git, Node.js 26 LTS, Python 3 and build tools.

code-server needs one long-running process, a public HTTPS URL, a password and storage that survives redeploys. This community template builds on coder's pinned `codercom/code-server:4.145.2-debian` image and adds Node.js from nodejs.org (SHA-256 checked) plus Debian's Python, gcc, make, ripgrep, jq and tmux. A start script makes the Railway volume at `/home/coder` usable by the unprivileged `coder` user, checks the password, optionally clones a Git repository and installs extensions, and then starts code-server with password authentication. The `/healthz` endpoint is Railway's healthcheck.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| code-server | [baranberkay96/code-server-railway](https://github.com/baranberkay96/code-server-railway) (branch: main) (root: /services/code-server) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Time zone of the terminal and tools, e.g. Europe/Istanbul. |
| `PORT` | 8080 | Port code-server listens on. The public domain and the healthcheck use it. |
| `GIT_REPO` | - | Optional. Git URL cloned into ~/project on the first start (public, or with a token in the URL). |
| `PASSWORD` | (secret) | Login password for code-server, generated at deploy (copy it from this variable). Min 8 characters; otherwise the login stays locked. |
| `EXTENSIONS` | - | Optional. Open VSX extension ids installed at start, space-separated, e.g. 'ms-python.python esbenp.prettier-vscode'. |
| `APT_PACKAGES` | - | Optional. Debian packages (space-separated) reinstalled in the background after every redeploy, e.g. 'postgresql-client'. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/coder`

**Category:** Other · **Tags:** code-server, vscode, ide, editor, dev-environment · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/code-server-4-vs-code-in-your-browser)
