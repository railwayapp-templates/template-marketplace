# Deploy Archon AI Coding Workflows on Railway

Archon AI coding workflow engine with invite only login and Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/archon-ai-coding-workflows)

## About

Archon is an open-source harness builder for AI coding. You describe a development process as a YAML workflow (plan, implement, validate, review, open a pull request) and Archon runs it with Claude Code, Codex or Pi in isolated git worktrees, from a web dashboard, Slack, Telegram, Discord or GitHub.

This template runs the official `ghcr.io/coleam00/archon:0.14.0` image with PostgreSQL and a small Caddy gateway. Postgres is not optional here: Archon's built-in login (Better Auth) only works on Postgres, and with it every `/api/*` request needs a session. Signup is invite only. You enter the email addresses that may register in `ARCHON_AUTH_ALLOWED_EMAILS` when you deploy, and everyone else is refused.

Archon also trusts an `X-Archon-User` request header as a logged in identity, which is meant for reverse proxies. That is why the Archon service has no public domain. The gateway is the only public service: it removes that header from every request, answers `/internal/*` with 404, and streams `/api/stream/*` unbuffered.

Archon's data (cloned repositories, worktrees, artifacts, logs, plugins) lives on a volume at `/.archon`. Conversations, workflow runs, accounts and encrypted provider keys live in Postgres.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| archon-gateway | `caddy:2.11-alpine` | Web service |
| Archon | `ghcr.io/coleam00/archon:0.14.0` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | archon-gateway | 8080 | Port the gateway listens on. Railway's healthcheck and the public domain both target it. |
| `UPSTREAM` | archon-gateway | - | Private address of the Archon service, including its port. |
| `IDENTITY_HEADER` | archon-gateway | X-Archon-User | Request header the gateway removes before proxying. Archon trusts this header as a logged in identity, so a client that could send it would skip the login. If you set ARCHON_WEB_AUTH_HEADER on Archon, set the same name here. |
| `HOST` | Archon | 0.0.0.0 | Bind address. Do not change it to 127.0.0.1: the gateway and the Railway healthcheck reach Archon over the network. |
| `PORT` | Archon | 3000 | Archon listen port (the server reads PORT). Railway's healthcheck probes $PORT and the gateway proxies to this port, so keep it at 3000. |
| `GH_TOKEN` | Archon | (secret) | Optional. GitHub personal access token used to clone private repositories and open pull requests from workflows. |
| `DATABASE_URL` | Archon | - | Postgres connection string over the private network. Archon applies its schema on every start. Postgres is required here because the built-in Web UI login only works on Postgres. |
| `ARCHON_DOCKER` | Archon | true | Tells Archon it runs in the container image, which fixes its home to /.archon (the volume). Upstream docker-compose sets the same value. |
| `CODEX_API_KEY` | Archon | (secret) | Optional. OpenAI API key used by the Codex provider. OPENAI_API_KEY is not read for this. |
| `WEB_UI_ORIGIN` | Archon | - | Restricts API CORS to the public origin instead of the upstream default of any origin. Update it together with BETTER_AUTH_URL. |
| `CLAUDE_API_KEY` | Archon | (secret) | Optional. Shared Anthropic API key for the whole install (metered billing). CLAUDE_CODE_OAUTH_TOKEN wins when both are set. |
| `BETTER_AUTH_URL` | Archon | - | Public origin users log in on (the gateway domain). Update it if you attach a custom domain to the gateway. |
| `BETTER_AUTH_SECRET` | Archon | (secret) | Signs Web UI login sessions (Better Auth). Its presence together with DATABASE_URL is what turns the login and the server side API gate on. Rotating it signs everyone out. |
| `PI_CODING_AGENT_DIR` | Archon | /.archon/pi | Keeps Pi provider auth and settings on the volume. The default location is under /home/appuser, which is not persisted on Railway. |
| `DEFAULT_AI_ASSISTANT` | Archon | claude | Assistant used for new conversations until one is saved in Settings (a saved setting wins over this variable). Without a default Archon 0.14.0 answers every new conversation with a 500 error. Use the id of a provider you have credentials for, for example claude or codex. |
| `TOKEN_ENCRYPTION_KEY` | Archon | (secret) | 64 hex characters. Encrypts the AI provider keys each user saves in Settings. Never rotate it: stored keys become unreadable and every user has to reconnect. |
| `CLAUDE_CODE_OAUTH_TOKEN` | Archon | (secret) | Optional. Shared Claude subscription token for the whole install (run claude setup-token on your machine). Users can instead save their own provider key in Settings. |
| `ARCHON_TELEMETRY_DISABLED` | Archon | - | Optional. Set to 1 to turn off Archon's anonymous usage telemetry (PostHog). |
| `ARCHON_AUTH_ALLOWED_EMAILS` | Archon | - | Required. Comma separated email addresses allowed to create an account, for example you@acme.com. Only these exact addresses can sign up and there is no email verification, so sign up right after the deploy. Everyone else gets 403. Leaving it empty disables signup completely and nobody can log in. |
| `POSTGRES_DB` | Postgres | archon | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |

## Configuration

- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7VVBTVFJFQU06P1VQU1RSRUFNIGlzIHJlcXVpcmVkfSIKOiAiJHtJREVOVElUWV9IRUFERVI6P0lERU5USVRZX0hFQURFUiBpcyByZXF1aXJlZH0iCmNhdCA+IC9ldGMvY2FkZHkvQ2FkZHlmaWxlIDw8RU9GCnsKCWF1dG9faHR0cHMgb2ZmCglhZG1pbiBvZmYKCXNlcnZlcnMgewoJCXByb3RvY29scyBoMSBoMmMKCX0KfQo6JFBPUlQgewoJaGFuZGxlIC9nYXRld2F5LWhlYWx0aCB7CgkJcmVzcG9uZCAib2siIDIwMAoJfQoJQGludGVybmFsIHBhdGggL2ludGVybmFsIC9pbnRlcm5hbC8qCgloYW5kbGUgQGludGVybmFsIHsKCQlyZXNwb25kICJOb3QgRm91bmQiIDQwNAoJfQoJaGFuZGxlIHsKCQlyZXZlcnNlX3Byb3h5ICRVUFNUUkVBTSB7CgkJCWhlYWRlcl91cCAtJElERU5USVRZX0hFQURFUgoJCQlmbHVzaF9pbnRlcnZhbCAtMQoJCX0KCX0KCWhlYWRlciB7CgkJWC1Db250ZW50LVR5cGUtT3B0aW9ucyBub3NuaWZmCgkJWC1GcmFtZS1PcHRpb25zIERFTlkKCQlSZWZlcnJlci1Qb2xpY3kgc3RyaWN0LW9yaWdpbi13aGVuLWNyb3NzLW9yaWdpbgoJCS1TZXJ2ZXIKCX0KfQpFT0YKZXhlYyBjYWRkeSBydW4gLS1jb25maWcgL2V0Yy9jYWRkeS9DYWRkeWZpbGUgLS1hZGFwdGVyIGNhZGR5ZmlsZQo= | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/health`
- **Volume:** `/.archon`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/archon-ai-coding-workflows)
