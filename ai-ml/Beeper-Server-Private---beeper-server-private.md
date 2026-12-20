# Deploy Beeper Server (Private) on Railway

Headless Beeper on Railway: all your chats over one private API and MCP.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/beeper-server-private)

## About

[Beeper](https://www.beeper.com) puts your chat networks (WhatsApp, LinkedIn, Instagram, Telegram, Signal and more) in one inbox. **Beeper Server** is its headless edition: the Beeper Client API, an MCP server and live events, with no window. This template runs it 24/7 on Railway, reachable **only from your other services in the same project**. No public URL.

The template deploys one service:

- **beeper**: Beeper Server, downloaded from Beeper and checked against its published checksum, with its data on a volume (backed up daily). Other services reach it at `http://beeper.railway.internal:23373` with a token.

### Setup

**1. Deploy.** There are no variables to fill in. The first build takes 2–4 minutes.

**2. Sign in.** On your computer: `railway link` (pick this project), then `railway ssh --service beeper`. In that shell run `beeper-login you@example.com`, type the code Beeper emails you, and confirm the new device from another signed-in Beeper app (emoji check).

**3. Check your networks.** `beeper-cli accounts`. Networks connected through Beeper's cloud show up by themselves; add a missing one with `beeper-cli accounts add`.

**4. Connect your client.** `beeper-token` prints the token. From a service in the same project, call `http://${{beeper.RAILWAY_PRIVATE_DOMAIN}}:${{beeper.PORT}}` with `Authorization: Bearer `: REST API under `/v1`, MCP at `/v0/mcp`, events at `/v1/ws`.

### Keep it private

Whoever holds the token can read **and send** in every chat. Don't generate a public domain for this service; if a tool outside Railway needs it, put an access layer in front (Cloudflare Access, Tailscale), never the bare port.

### Known limitations

- Drafts, OAuth sign-in for MCP clients and read-only tokens need Beeper Desktop's window: use the token header.
- The MCP server is always on, behind the same token as the API.

### Troubleshooting

- **`ACTION NEEDED` in the logs**: the server isn't signed in yet. Do step 2.
- **Client gets `401`**: run `beeper-token` again (signing in again replaces the token).
- **Client can't connect**: same project **and** environment, `http://` on port `23373`, and a runtime that allows private addresses.

More in the [README](https://github.com/lludol/beeper-server-railway#readme).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| beeper | [lludol/beeper-server-railway](https://github.com/lludol/beeper-server-railway) (root: /beeper) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 23373 | Port of the Beeper Client API, MCP and events (private network). Also used by the Railway healthcheck. |

## Configuration

- **Healthcheck:** `/v1/info`
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile, TypeScript

[View on Railway →](https://railway.com/deploy/beeper-server-private)
