# Deploy Omnigent on Railway

Omnigent: run Claude Code, Codex and Pi as a team, with a host on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/omnigent-1)

## About

[Omnigent](https://github.com/omnigent-ai/omnigent) is an open-source server for running coding agents as a team: Claude Code, Codex, Pi, Cursor, OpenCode and others work in shared sessions you open from a browser or your phone, with accounts, policies (spend caps, approvals) and scheduled tasks. It's built by the Databricks AI team, Neon and contributors. This template runs the Omnigent 0.18.0 server on Postgres, plus a host on Railway, so sessions keep running when your laptop is closed.

Omnigent splits into a server (web UI, accounts, sessions, Postgres) and hosts, the machines where the agents run. Upstream expects every user to start a host on their own laptop. This template adds one more: the `Host` service runs Omnigent's official host image, which ships the Claude Code, Codex and Pi CLIs, signs in as the admin and registers itself as `railway`. Pick it in the host picker when you start a session.

The first admin is created on the first start from `OMNIGENT_ACCOUNTS_INIT_ADMIN_USERNAME` and the generated `OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD`. Without that, Omnigent's first-run form (`POST /auth/setup`) stays open on the public URL until someone claims it, and upstream's own Railway notes warn about exactly that. Teammates join through invite links (Admin, Members, Invite); there's no open sign-up.

To give the agents a model, set `CLAUDE_CODE_OAUTH_TOKEN` (run `claude setup-token` on your computer to use your Claude subscription) or `ANTHROPIC_API_KEY` for Claude Code, `OPENAI_API_KEY` for Codex, or `OPENROUTER_API_KEY` for Pi with any OpenRouter model, on the Host service. `GIT_TOKEN` lets agents clone private repos and push.

Before publishing I tested it on Railway. `/health` answered, `/auth/me` returned 401 without a session, and the first-run form returned 409 because the admin already existed. The admin signed in and made an invite link, and a second account registered with it and signed in. The Host came up online as `railway`. I started a Pi session on it with `openai/gpt-5-mini` through OpenRouter and asked for one exact word, and Pi replied with it in 4 seconds; a second session with no model chosen used Pi's own OpenRouter default and answered too. After restarting the server, the Host and Postgres, both accounts signed in, the Host reconnected under the same host id, and the earlier sessions still had their replies. I didn't run Claude Code or Codex in the test, since I had no keys for them there.

Idle, the server used about 0.18 GB of RAM, the Host 0.18 GB and Postgres 0.12 GB. Each open Pi session kept about 0.2 GB on the Host (two took it to 0.57 GB), so close sessions you're done with. The host image is big (1.75 GB compressed, since it carries every agent CLI), and the Host's first deploy took about two minutes in my test.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Omnigent | `ghcr.io/omnigent-ai/omnigent-server:v0.18.0` | Web service |
| Host | `ghcr.io/omnigent-ai/omnigent-host:v0.18.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | omnigent | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
| `PORT` | Omnigent | 8000 | Port Railway routes to |
| `ARTIFACT_DIR` | Omnigent | /data/artifacts | Artifacts, kept on the volume |
| `DATABASE_URL` | Omnigent | - | Postgres over the private network |
| `OMNIGENT_URL` | Omnigent | - | Open this and sign in with OMNIGENT_ACCOUNTS_INIT_ADMIN_USERNAME and _PASSWORD |
| `OMNIGENT_AUTH_ENABLED` | Omnigent | 1 | Multi-user login (built-in accounts). Never set 0 on a public URL: everyone becomes the same user |
| `OMNIGENT_ACCOUNTS_BASE_URL` | Omnigent | - | Public URL used in invite links and the login cookie |
| `OMNIGENT_ADMIN_CREDENTIALS_PATH` | Omnigent | (secret) | Admin credential state, kept on the volume |
| `OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD` | Omnigent | (secret) | Its password (generated). Change it later under Account, Change password |
| `OMNIGENT_ACCOUNTS_INIT_ADMIN_USERNAME` | Omnigent | (secret) | The first admin's username, created on the first start |
| `GIT_TOKEN` | Host | (secret) | Optional: GitHub token, so agents can clone private repos and push |
| `OMNIGENT_URL` | Host | - | The server this host registers with |
| `OPENAI_API_KEY` | Host | (secret) | Optional: an OpenAI API key for Codex |
| `ANTHROPIC_API_KEY` | Host | (secret) | Optional: an Anthropic API key for Claude Code and Pi |
| `OPENROUTER_API_KEY` | Host | (secret) | Optional: an OpenRouter key for Pi (any OpenRouter model) |
| `HOST_LOGIN_PASSWORD` | Host | (secret) | Its password. If you change it in Omnigent, update it here too |
| `HOST_LOGIN_USERNAME` | Host | (secret) | Account the host signs in as (its sessions run here) |
| `CLAUDE_CODE_OAUTH_TOKEN` | Host | (secret) | Optional: your Claude subscription token for Claude Code (run `claude setup-token` on your computer) |
| `OMNIGENT_RUNNER_ENV_PASSTHROUGH` | Host | OPENROUTER_API_KEY | Extra variables passed to the agents |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/bash -c 'mkdir -p ~/.omnigent; grep -qs "^host:" ~/.omnigent/config.yaml || printf "host:\n  name: railway\n" >> ~/.omnigent/config.yaml; until curl -fsS -o /dev/null "$OMNIGENT_URL/health"; do echo "waiting for $OMNIGENT_URL"; sleep 5; done; if printf "%s\n%s\n" "$HOST_LOGIN_USERNAME" "$HOST_LOGIN_PASSWORD" | omnigent login "$OMNIGENT_URL" >/dev/null 2>&1; then echo "signed in to $OMNIGENT_URL as $HOST_LOGIN_USERNAME"; else echo "sign-in failed, using the saved token"; fi; exec omnigent host --no-open --non-interactive "$OMNIGENT_URL"'`
- **Volume:** `/root`

**Category:** AI/ML · **Tags:** omnigent, claude-code, codex, coding-agent, ai-agents, agent-orchestration

[View on Railway →](https://railway.com/deploy/omnigent-1)
