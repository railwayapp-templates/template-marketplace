# Deploy Brainkeep on Railway

Shared memory for AI agents and teams: MCP server with a web panel

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/brainkeep)

## About

Brainkeep is shared, user-controlled memory for AI agents: a small MCP server (Rust + SQLite) that Claude Code, claude.ai, Codex or any MCP client uses to save and recall decisions, discoveries, progress and links across sessions, tools and people, with revision history and verified authorship.

One container serves MCP at `/mcp` and a web panel at `/panel`. Memories and generated credentials live in a volume mounted at `/data`, so restarts and redeploys keep them. On first start the server generates its internal keys. Sign in to `/panel` with `PANEL_ADMIN_KEY`, which the template generates and you can copy from the service's Variables tab, then invite your team by email: each person gets the MCP URL and a personal token. Keep a single replica, because one process owns the SQLite database.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Brainkeep | [aledepaoligampel/brainkeep](https://github.com/aledepaoligampel/brainkeep) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 18765 | Port the server listens on. Keep 18765; the public domain targets it. |
| `PANEL_ADMIN_KEY` | - | Admin key for /panel (64 hex, generated). Copy it from Variables after deploy to sign in. |
| `GOOGLE_CLIENT_ID` | - | Optional, both or neither. Google OAuth client for claude.ai and panel sign-in. |
| `GOOGLE_CLIENT_SECRET` | (secret) | Optional, both or neither. Google OAuth client for claude.ai and panel sign-in. |
| `BRAINKEEP_ADMIN_EMAIL` | - | Optional. Admin's Google email, to sign in to the panel with Google. |
| `BRAINKEEP_CLIENT_IP_HEADER` | X-Real-IP | Header with the client IP for login rate limits. Keep X-Real-IP on Railway. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Rust, Python, Svelte, HTML, CSS, JavaScript, Shell

[View on Railway →](https://railway.com/deploy/brainkeep)
