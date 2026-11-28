# Deploy khovdesk: community management studio server on Railway

Run your Discord community's bot, managed from the khovdesk desktop studio.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/khovdesk-community-management-studio-ser)

## About

khovdesk is a community management studio for Discord servers. A Windows desktop app connects to this server, which runs your bot around the clock: moderation, roles, channels, events, welcome messages, scheduled posts, forms, tickets and team chat. AI agents such as Claude Code can help too, and every change they propose waits for your approval.

&gt; **Two ways to use it.** With the **khovdesk desktop studio** for Windows (a one-time purchase), you get the full app: pages for every part of your server, team chat, plugins, and AI agents whose changes wait for your approval. Without it, the server works on its own as an **MCP server**: Claude Code or any other MCP client can drive your bot directly with its 59 tools.

Replace the agent bullet in Common Use Cases:

- Letting an AI agent draft server changes that a moderator approves in the studio
- Driving your server from Claude Code or another MCP client, no desktop app needed

And under Dependencies:

- The khovdesk desktop studio for Windows (a one-time purchase) for the full app, or any MCP client such as Claude Code

Then add this at the end of Implementation Details:

**Using it as an MCP server:** add it to your MCP client with the public domain and a key.

```json
{ "mcpServers": { "khovdesk": { "type": "http", "url": "https:///mcp", "headers": { "Authorization": "Bearer " } } } }
```

Use `KHOVDESK_READ_KEY` instead for an agent that should only look. With the access key, the agent's changes apply straight away, without the studio's approval step.

This template runs the khovdesk server, a single Node.js service, from a prebuilt image. Before deploying, create a bot in the Discord Developer Portal, turn on the Server Members, Message Content and Presence intents, and invite the bot to your server. Railway asks for two values: the bot token and your server's ID. Both access keys are generated for you, and a volume at `/data` keeps plugin data, accounts and team chat across redeploys. Once the deployment is Active, open the khovdesk studio, choose **Join a server**, and paste the public domain and both keys. Keep one replica: two would answer every event twice.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| khovdesk | `ghcr.io/phahx/khovdesk-server:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Service port. |
| `TARGET_GUILD_ID` | - | Your server's ID: Developer Mode on, right-click the server -> Copy Server ID. Invite the bot before deploying. |
| `KHOVDESK_PLUGINS` | - | Optional: plugins to enable, e.g., scheduled-posts, tickets, forms. |
| `DISCORD_BOT_TOKEN` | (secret) | Developer Portal -> Your App -> Bot -> Reset Token. Turn on Server Members, Message Content and Presence intents first. |
| `KHOVDESK_READ_KEY` | - | Read-only key for AI agents. |
| `KHOVDESK_ACCESS_KEY` | - | Full-access key for the khovdesk studio. Keep it secret. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/khovdesk-community-management-studio-ser)
