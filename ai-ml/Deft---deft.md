# Deploy Deft on Railway

Workspace where people and AI agents share chat, tasks and docs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deft)

## About

[Deft](https://github.com/Maneek21/Deft) is a self-hosted workspace where people and AI agents work side by side: team chat in spaces and threads, tasks and projects, a knowledge base of pages, approvals for what agents want to do, and MCP connections so your agents (and Claude, Codex or Cursor) can read and act on the workspace. It is licensed AGPL-3.0. This template runs Deft 0.3.0-preview.163 on Railway with Postgres and pgvector, the owner account ready on the first boot.

This is a community template, not made or supported by the Deft authors. Deft is still in preview, with frequent releases.

Before deploying, set `ADMIN_EMAIL` to your email. Deploy, wait for the green check (the first boot creates the database, which takes a minute or two), and open the Railway domain. Sign in with `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD`, both on the Deft service's Variables tab. Change the password in your profile afterwards; the variable is only used on the first boot.

**Why the owner is created for you:** a fresh Deft server makes whoever signs up first the owner of the workspace. On a public address that could be a stranger, so this template creates the owner from your variables before the site opens. After that, direct sign-up is closed and people join through invite links you create under Settings > Members.

**AI features:** paste provider keys under Settings > AI (Anthropic, OpenAI, OpenRouter, or an Ollama server you run). You can also set `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `OPENROUTER_API_KEY` on the Deft service as fallbacks. Without a key, chat, tasks and pages work and the AI features stay off.

**Your data:** messages, tasks, pages and settings are in the Postgres service; uploaded files are on the Deft service's volume at `/data`. Redeploys keep both, and the database is upgraded automatically when Deft is.

**Custom domain:** add it under the Deft service's Settings > Networking, set `PUBLIC_URL=https://deft.example.com` and redeploy.

**Telemetry:** like upstream, Deft sends one anonymous ping to get.deft.ing when the workspace is created and when someone joins (an install ID, the event, the version, the time). Set `DEFT_TELEMETRY=off` on the Deft service to turn it off.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector@sha256:ccc6e83d6e35e931dc7c5def2022729d5a6c370318d099181995567ff1fb4d6b` | Database |
| Deft | [two-workspaces/deft](https://github.com/two-workspaces/deft) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | deft | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |
| `PORT` | Deft | 8080 | Port Caddy listens on in front of Deft's web app and API; the Railway domain points here. Leave it at 8080. |
| `ADMIN_NAME` | Deft | Owner | Display name of the owner, used on the first boot. |
| `JWT_SECRET` | Deft | (secret) | Signs sign-in tokens. Generated; keep it secret. |
| `PUBLIC_URL` | Deft | - | Address people open Deft at, written into the web app on every start. Set it to your custom domain when you add one. |
| `ADMIN_EMAIL` | Deft | admin@example.com | Email of the workspace owner, created on the first boot. Change it to yours before deploying. |
| `DATABASE_URL` | Deft | - | Postgres with pgvector over the private network; leave as is. |
| `ADMIN_PASSWORD` | Deft | (secret) | Generated password for the owner; copy it from here to sign in. Only used on the first boot. |
| `ENCRYPTION_KEY` | Deft | - | Encrypts the AI provider keys you save in Settings. Generated; never change it once keys are saved. |
| `OPENAI_API_KEY` | Deft | (secret) | Optional: fallback OpenAI key, also used for semantic search embeddings and transcription. |
| `WORKSPACE_NAME` | Deft | My Workspace | Name of the workspace, used on the first boot. |
| `ANTHROPIC_API_KEY` | Deft | (secret) | Optional: fallback Anthropic key for the agent. You can instead paste keys per workspace under Settings > AI. |
| `JWT_REFRESH_SECRET` | Deft | (secret) | Signs refresh tokens; must differ from JWT_SECRET. Generated. |
| `OPENROUTER_API_KEY` | Deft | (secret) | Optional: fallback OpenRouter key (many models with one key). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/deft)
