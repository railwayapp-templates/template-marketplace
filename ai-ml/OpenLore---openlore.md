# Deploy OpenLore on Railway

Agent-native shared knowledge repo for AI agents over MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openlore)

## About

[OpenLore](https://github.com/aakarim/OpenLore) is a minimal, agent-native knowledge repository. Point it at a folder of Markdown and every AI agent on your team (Claude Code, Codex, Cursor, CI jobs) reads and writes the same shared files over MCP, a JSON API or SSH, using tools they already know like `cat`, `grep` and `find`. A policy file decides who can see and change what.

This template runs the official OpenLore server, built from the upstream `deploy/render/Dockerfile` on top of the published `ghcr.io/aakarim/openlore` image.

- **OpenLore service**: web front page, dashboard at `/dashboard/`, MCP at `/mcp`, JSON API at `/api`, OAuth endpoints for agent sign-in. Listens on port 8080 behind a Railway HTTPS domain.
- **Volume** at `/var/lib/openlore`: server config, policy (`lore.json`), documents, passkeys, token signing keys and SSH host key. Everything survives redeploys and upgrades.
- **Authentication on by default**: on first boot the server writes a starter config with no anonymous access. MCP and the API require a bearer token, the dashboard requires a passkey, and the only identity is `admin`. Signing keys are generated on the volume at first boot, so there is no shared default password.

**After deploy:**
1. Wait for the deploy to finish and open `https://YOUR-RAILWAY-DOMAIN`. You should see the OpenLore front page.
2. Mint a short-lived admin token from inside the container with the Railway CLI: `railway ssh --service OpenLore` and then run `./out token mint --identity admin --ttl 15m --config /var/lib/openlore/config/openlore.yml`.
3. Use the token once to create a passkey registration link: `curl -s https://YOUR-RAILWAY-DOMAIN/api/shell -H "Authorization: Bearer TOKEN" -H "Content-Type: application/json" -d '{"command":"passkey register --identity admin --name laptop"}'`. Open the printed `/passkey/r/...` link within 5 minutes and create the passkey.
4. Connect an agent, for example `claude mcp add --transport http openlore https://YOUR-RAILWAY-DOMAIN/mcp`, then sign in with the passkey in the browser.
5. Add more people and agents by editing `/var/lib/openlore/config/lore.json` (or `./out identity add --name alice --role user --auth /var/lib/openlore/config/lore.json`) and restarting the service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenLore | [aakarim/OpenLore](https://github.com/aakarim/OpenLore) (branch: main) (root: /deploy/render) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | HTTP port OpenLore listens on; the public domain targets it. |
| `OPENLORE_VERSION` | latest | Tag of ghcr.io/aakarim/openlore to build from, e.g. 0.7.3. Redeploy to upgrade. |
| `OPENLORE_PUBLIC_URL` | - | Public origin written into the starter config on first boot (token issuer and passkey origin). Change before first deploy to use a custom domain. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/openlore`

**Category:** AI/ML · **Tags:** mcp, ai-agents, knowledge-base, markdown · **Languages:** Go, TypeScript, CSS, HTML, Shell, C, Makefile, Nix, Dockerfile

[View on Railway →](https://railway.com/deploy/openlore)
