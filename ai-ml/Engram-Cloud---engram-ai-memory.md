# Deploy Engram Cloud on Railway

Sync and search AI coding agent memory across machines and teammates.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/engram-ai-memory)

## About

![Engram logo](https://raw.githubusercontent.com/Gentleman-Programming/engram/v1.20.0/assets/branding/engram-logo-only.png)

Engram is an open source **persistent memory system for AI coding agents**. Your agent forgets everything when a session ends; Engram gives it a place to save decisions, bug fixes, conventions and discoveries, and to search them in later sessions. It's a single Go binary with a local SQLite database and full-text search, it plugs into Claude Code, Codex, Cursor, Gemini CLI, OpenCode and other agents through MCP, and it's MIT-licensed with about 8,200 GitHub stars. This template deploys **Engram Cloud** on Railway: the `engram cloud serve` runtime with its web dashboard, backed by managed PostgreSQL. Each developer's machine keeps its own local memory and pushes selected projects to the cloud server, so memory follows you between laptops and a team can share one searchable index. Tokens for syncing and for the admin dashboard are generated at deploy time. Hosting costs about $5–15/month on Railway.

---

Coding agents are good at a task and bad at remembering why things are the way they are. Engram stores structured observations rather than raw transcripts, so an agent can recall "we use pnpm, not npm" or "this test is flaky because of the timezone" in a new session without reading old chats.

**Local first.** Every machine keeps its own SQLite store, which stays authoritative. Nothing goes to the server until you enroll a project and run a sync, so you choose exactly what is shared.

**What gets stored.** Observations have a type, such as decision, bug fix, discovery or convention, plus a topic key, so an evolving decision is updated instead of piling up contradictory copies.

**MCP tools.** Agents save and search memories through Engram's MCP server, so you don't paste context by hand; the agent decides when to remember and recall.

**Why a cloud server.** Without one, memory lives on a single laptop. With Engram Cloud, you can sync a project from your work machine and import it on another, and a team can push to one server so everyone's agent benefits from the same decisions and fixes.

**Dashboard.** The browser dashboard lists projects, sessions and observations, so you can see what your agents have learned, search it, and check sync activity. Sign in with the admin token.

**Access control.** Sync clients authenticate with a bearer token, and `ENGRAM_CLOUD_ALLOWED_PROJECTS` limits which project names the server accepts. It's `*` by default; set a comma-separated list to lock it down.

**Version note.** This template is pinned to Engram `1.20`. The Engram CLI has since moved to the 3.x series, so install a CLI version that matches the server, or test a newer image tag before upgrading.

Typical cost: **~$5–15/month** on Railway for the Engram server and Postgres. Memory data is small text, so storage grows slowly.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| engram | `ghcr.io/gentleman-programming/engram:1.20` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password |
| `PORT` | engram | 18080 | Port Railway health-checks |
| `ENGRAM_PORT` | engram | 18080 | Port the cloud runtime listens on |
| `ENGRAM_CLOUD_HOST` | engram | 0.0.0.0 | Bind address, image default is loopback |
| `ENGRAM_JWT_SECRET` | engram | (secret) | Signs dashboard session cookies |
| `ENGRAM_CLOUD_ADMIN` | engram | - | Admin token for dashboard and /admin |
| `ENGRAM_CLOUD_TOKEN` | engram | (secret) | Bearer token for CLI sync clients |
| `ENGRAM_DATABASE_URL` | engram | - | Postgres connection string |
| `ENGRAM_CLOUD_TOKEN_PEPPER` | engram | (secret) | Hashes managed per-user tokens |
| `ENGRAM_CLOUD_MAX_PUSH_BYTES` | engram | 8388608 | Max chunk push size in bytes |
| `ENGRAM_CLOUD_ALLOWED_PROJECTS` | engram | * | Server-side project allow-list |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/engram-ai-memory)
