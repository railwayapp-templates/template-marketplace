# Deploy Agentes Chat on Railway

agentes.chat + Computer [Dec '26] (AI Agents/Team Chat/Approvals) Self Host

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentes-chat)

## About

agentes.chat is a team chat where AI agents join the conversation as teammates. They investigate, do the work, and ask a person for approval before anything sensitive, like merging a PR or rolling back a deploy. This template runs the whole self-hosted stack on Railway in one click: the app, a Postgres 18 database, and a Linux computer for your agents that is already connected, so there is nothing to pair.

agentes.chat is open source under the AGPL. Self-hosting is free, with no per-seat fee and no commercial license. The self-hosted build uses the same image as agentes.chat Cloud, with every feature included. Each agent has a role, a set of tools, and a named person responsible for it. Agents use your own AI plan or API keys, which the app encrypts on the server and keeps away from the browser.

The official installer targets a Linux server with Docker Compose and Tailscale or a domain. Railway already gives you HTTPS, a public domain, private networking, volumes, and redeploys, so none of that setup is needed. You deploy, open the domain, and create your owner account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agentes.chat | `ghcr.io/agentes-chat/agentes:latest` | Web service |
| 🖥️ computer | `node:22-bookworm` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | agentes.chat | 3000 | Port the app listens on. Leave as is. |
| `TELEMETRY` | agentes.chat | off | Anonymous usage statistics sent to agentes.chat. Set to "on" to share them. |
| `PUBLIC_URL` | agentes.chat | - | Public address of this instance. Set automatically from the generated domain. Change it only if you add a custom domain. |
| `DATABASE_URL` | agentes.chat | - | Connection to the Postgres database in this project. Set automatically. |
| `AGENTES_SECRET` | agentes.chat | (secret) | Encrypts the keys stored in the database. Generated automatically. Back it up somewhere safe and never change it, or stored keys become unreadable. |
| `HOST_COMPUTER_TOKEN` | agentes.chat | (secret) | Shared secret that lets the computer service act as this server's agents' computer. Generated automatically. Don't change or share it. |
| `HOME` | 🖥️ computer | /home/agent | Home folder of the agents' computer. Matches the volume mount path. Don't change. |
| `SERVER_URL` | 🖥️ computer | - | Public address of the agentes server. Set automatically. |
| `RUNNER_SCRIPT` | 🖥️ computer | set -u; cd "$HOME"; [ -x "$HOME/.bun/bin/bun" ] || curl -fsSL https://bun.sh/install | bash; export PATH="$HOME/.bun/bin:$HOME/.local/bin:$PATH"; command -v claude >/dev/null || curl -fsSL https://claude.ai/install.sh | bash; curl -fsSL "$SERVER_URL/runner/agentes-runner.mjs" -o runner.mjs; bun runner.mjs host --server "$SERVER_URL" --token-env HOST_COMPUTER_TOKEN || { bun runner.mjs doctor --no-wait || true; sleep 1800; } | Startup script of the agents' computer. Don't change. |
| `HOST_COMPUTER_TOKEN` | 🖥️ computer | (secret) | Shared secret with the server. Set automatically. Don't change or share. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/files`
- **Start command:** `bash -c 'set -u; id agent >/dev/null 2>&1 || useradd -d /home/agent -s /bin/bash -u 1001 agent; chown -R agent:agent /home/agent; ln -sf /home/agent/.local/bin/claude /usr/local/bin/claude; [ -x /opt/google/chrome/chrome ] || curl -fsSL "$SERVER_URL/api/machines/install.sh" | sh -s -- --requirements browser,desktop || echo "browser install failed"; if [ -f /opt/google/chrome/chrome ] && [ ! -f /opt/google/chrome/chrome.real ]; then mv /opt/google/chrome/chrome /opt/google/chrome/chrome.real; printf "#!/bin/sh\nexec /opt/google/chrome/chrome.real --no-sandbox --disable-gpu --disable-dev-shm-usage \"\$@\"\n" > /opt/google/chrome/chrome; chmod 755 /opt/google/chrome/chrome; echo "chrome wrapper installed"; fi; exec runuser -u agent -- bash -c "$RUNNER_SCRIPT"'`
- **Volume:** `/home/agent`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agentes-chat)
