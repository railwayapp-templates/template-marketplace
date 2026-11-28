# Deploy GBrain + Obsidian on Railway

Self-hosted GBrain. Private GitHub vault; edit in Obsidian; agents via MCP.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gbrain-obsidian)

## About

Self-hosted [GBrain](https://github.com/garrytan/gbrain) memory server with a [Quartz](https://quartz.jzhao.xyz/) site for your markdown vault. Four services; markdown lives in a **private GitHub repo** (edit with Obsidian on your computer/phone; agents write through GBrain). Railway volumes are not shareable across services, and containers stay unprivileged.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gbrain-obsidian)

```
Claude / agents ──► Caddy ──► GBrain (Postgres + pgvector)
                     │
                     └──► Quartz (static site from the vault)
                              ▲
                     private GitHub brain repo
                              ▲
              Obsidian (desktop / mobile) via git
```

Agent writes → GBrain commits/pushes → Quartz rebuilds and GBrain re-indexes.  
You edit in Obsidian locally → push to the same repo → Quartz + GBrain pick it up.  
Conflicting pushes are parked by GBrain, never force-pushed.

This template runs GBrain (HTTP + MCP), Quartz (published vault), Caddy (public edge), and Postgres with pgvector. The vault is not stored only on Railway volumes: GBrain and Quartz sync a private GitHub repo over HTTPS so edits stay durable. Use Obsidian (or any markdown editor) on your devices against that same repo.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `pgvector/pgvector:pg18` | Database |
| caddy | [yogevlahyani/gbrain-obsidian-railway](https://github.com/yogevlahyani/gbrain-obsidian-railway) (branch: main) | Web service |
| gbrain | [yogevlahyani/gbrain-obsidian-railway](https://github.com/yogevlahyani/gbrain-obsidian-railway) (branch: main) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | postgres | gbrain | - |
| `POSTGRES_USER` | postgres | (secret) | - |
| `POSTGRES_PASSWORD` | postgres | (secret) | - |
| `ORIGIN_SECRET` | caddy | (secret) | Optional. Leave empty for Railway URL access; set when Cloudflare injects X-Origin-Secret |
| `PORT` | gbrain | 3131 | - |
| `GITHUB_TOKEN` | gbrain | (secret) | Fine-grained PAT with Contents: Read and write |
| `BRAIN_REPO_URL` | gbrain | - | Private GitHub brain repo HTTPS URL |
| `GIT_AUTHOR_NAME` | gbrain | GBrain | - |
| `GIT_AUTHOR_EMAIL` | gbrain | gbrain@users.noreply.github.com | - |
| `GBRAIN_PUBLIC_URL` | gbrain | - | https URL for OAuth/MCP (defaults to the Caddy public domain) |
| `GBRAIN_HTTP_TRUST_PROXY` | gbrain | 1 | - |
| `GBRAIN_ADMIN_BOOTSTRAP_TOKEN` | gbrain | (secret) | - |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/gbrain-obsidian)
