# Deploy Listmonk + MCP on Railway

Self-hosted listmonk newsletters with Postgres and an MCP server for AI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/listmonk-mcp)

## About

![Listmonk + MCP](https://raw.githubusercontent.com/vergissberlin/railwayapp-listmonk-mcp/main/template-header.svg)

[listmonk](https://listmonk.app) is a fast, self-hosted newsletter and mailing list manager. This template deploys listmonk together with PostgreSQL and the [listmonk MCP server](https://github.com/kieksme/mcp-listmonk), so AI agents such as Claude, Cursor or ChatGPT can manage lists, subscribers, campaigns and templates over the Model Context Protocol. Everything is wired up on first boot: no setup wizard, no manual API user, no copy-pasting tokens.

The template runs three services:

| Service | Source | Public | Healthcheck | Volume |
|---------|--------|--------|-------------|--------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | no | built in | `/var/lib/postgresql/data` |
| Listmonk | listmonk v6 (official image + bootstrap script) | yes | `/health` | `/listmonk/uploads` |
| MCP | `ghcr.io/kieksme/mcp-listmonk` | yes | `/healthz` | none |

What happens on first boot:

1. listmonk waits for Postgres and runs `--install --idempotent`, creating the schema, a super admin (`LISTMONK_ADMIN_USER` / `LISTMONK_ADMIN_PASSWORD`) and an API user (`LISTMONK_API_USER`).
2. The API user's token is set to the generated `LISTMONK_API_TOKEN`. The MCP service reads the same variable through a reference variable, so it can talk to listmonk over the private network right away.
3. `app.root_url` is set to the public Railway domain, so links in emails point to the right place.
4. On every later start the install step is skipped, pending migrations run (`--upgrade`) and the API token is synced again. Changing `LISTMONK_API_TOKEN` and redeploying rotates the token.

All secrets (admin password, API token, `MCP_AUTH_TOKEN`, database password) are generated per deployment and can be found under **Variables** of each service. No secret is written to the logs.

### Connect an MCP client

The MCP endpoint is `https://` + the MCP service's public domain + `/mcp` (Streamable HTTP). Send `MCP_AUTH_TOKEN` as a Bearer token:

```json
{
  "mcpServers": {
    "listmonk": {
      "url": "https://YOUR-MCP-DOMAIN.up.railway.app/mcp",
      "headers": { "Authorization": "Bearer YOUR_MCP_AUTH_TOKEN" }
    }
  }
}
```

Claude Code CLI:

```bash
claude mcp add --transport http listmonk https://YOUR-MCP-DOMAIN.up.railway.app/mcp \
  --header "Authorization: Bearer YOUR_MCP_AUTH_TOKEN"
```

The server exposes 72 tools (subscribers, lists, campaigns, templates, media, imports, bounces, settings, transactional mail and more). Limit them with `LISTMONK_ENABLED_TOOLS` (for example `subscribers,lists`).

### Sending email

listmonk needs an SMTP server to send campaigns. Configure it in the listmonk UI under **Settings → SMTP** (for example Amazon SES, Postmark, Resend, Brevo or your own server). Everything else, including the MCP tools, works before that.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Listmonk | [vergissberlin/railwayapp-listmonk-mcp](https://github.com/vergissberlin/railwayapp-listmonk-mcp) (root: listmonk) | Web service |
| MCP | [vergissberlin/railwayapp-listmonk-mcp](https://github.com/vergissberlin/railwayapp-listmonk-mcp) (root: mcp) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | Listmonk | 9000 |
| `LISTMONK_API_USER` | Listmonk | (secret) |
| `LISTMONK_db__user` | Listmonk | (secret) |
| `LISTMONK_API_TOKEN` | Listmonk | (secret) |
| `LISTMONK_ADMIN_USER` | Listmonk | (secret) |
| `LISTMONK_db__password` | Listmonk | (secret) |
| `LISTMONK_db__ssl_mode` | Listmonk | require |
| `LISTMONK_ADMIN_PASSWORD` | Listmonk | (secret) |
| `PORT` | MCP | 3000 |
| `MCP_AUTH_TOKEN` | MCP | (secret) |
| `LISTMONK_API_USER` | MCP | (secret) |
| `LISTMONK_API_TOKEN` | MCP | (secret) |
| `MCP_SERVER_AUTH_TOKEN` | MCP | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/listmonk/uploads`
- **Healthcheck:** `/healthz`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/listmonk-mcp)
