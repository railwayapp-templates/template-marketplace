# Deploy Whoop MCP Server on Railway

Ask Claude or ChatGPT about your WHOOP recovery, sleep and strain data.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/whoop-mcp-claude)

## About

![Whoop MCP Server icon](https://raw.githubusercontent.com/yuridivonis/whoop-mcp-server/HEAD/docs/icon.svg)

Whoop MCP Server is an open-source MCP server that lets Claude, ChatGPT and other MCP apps answer questions about your own WHOOP data: recovery, HRV, sleep stages, strain and workouts. Host it on Railway and ask "How did I sleep this week?" from any device, for about a dollar or two a month. It's an independent MIT-licensed project, not affiliated with WHOOP.

---

Claude and ChatGPT reach MCP servers over the internet, so a server running on your laptop only works while that laptop is on and only in desktop apps. A hosted server works from web and mobile too — but it must be private, because it can read your health data.

On Railway, the server gets an HTTPS address, generated secrets for token encryption and the AI-app password, and a volume for its sign-ins. AI apps connect with OAuth 2.1 and need your password plus your approval before they can read anything.

**You'll create a free WHOOP developer app.** After deploying, open the server's page: it shows the exact redirect URL and fields to enter at WHOOP's developer dashboard. Paste the app's client ID and secret over the placeholders, redeploy, and approve WHOOP once on your first question.

Typical cost: **~$1–3/month** on Railway for this lightweight service, within the $5 Hobby plan.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Whoop MCP Server | `ghcr.io/yuridivonis/whoop-mcp-server:1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the MCP server listens on; it must match the domain's target port (3000). |
| `WHOOP_CLIENT_ID` | replace-with-your-client-id | Client ID of your WHOOP developer app. Deploy first; the server's page shows the redirect URL to register. |
| `ENCRYPTION_SECRET` | (secret) | Generated key that encrypts your saved WHOOP tokens. Leave it unchanged. |
| `MCP_AUTH_PASSWORD` | (secret) | Generated password your AI app asks for when you add this server. Copy it from here. |
| `WHOOP_CLIENT_SECRET` | (secret) | Client secret of your WHOOP developer app, shown next to the client ID. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/whoop-mcp-claude)
