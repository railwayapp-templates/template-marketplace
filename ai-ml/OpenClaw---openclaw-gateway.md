# Deploy OpenClaw on Railway

Personal AI agent on your own server: Control UI, Telegram, Discord, more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openclaw-gateway)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/openclaw-gateway?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=openclaw-gateway)

[OpenClaw](https://github.com/openclaw/openclaw) is a personal AI agent you run yourself. It talks to you on Telegram, Discord, WhatsApp, Slack and other chat apps, remembers context, runs scheduled jobs and uses tools: shell, browser, files and GitHub. This template runs the official image with the gateway and its web **Control UI** behind a generated access token. Config, credentials, sessions and the agent workspace are stored on a volume.

One service, one volume at `/data`. The official `ghcr.io/openclaw/openclaw` image runs pinned to a release. On boot, `openclaw doctor --fix` checks and repairs the state. The gateway then starts on port 8080, bound to the Railway network and protected by `OPENCLAW_GATEWAY_TOKEN`.

Before the gateway starts, the start command merges `OPENCLAW_RAILWAY_GATEWAY` into `openclaw.json`. That variable holds three settings:

- local mode
- your Railway domain as the public origin, so the browser UI is allowed
- Railway's proxy range, so logins through Railway's edge are accepted

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenClaw | `ghcr.io/openclaw/openclaw:2026.11.9` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Railway routes the domain and healthcheck to. Do not change. |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI API key. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Anthropic API key for Claude models. |
| `OPENCLAW_STATE_DIR` | /data/.openclaw | Config, credentials and sessions, on the volume. Do not change. |
| `OPENROUTER_API_KEY` | (secret) | Optional. OpenRouter key, one key for hundreds of models. Other providers can be added later in the Control UI or with `openclaw onboard` in the Railway shell. |
| `TELEGRAM_BOT_TOKEN` | (secret) | Optional. Bot token from @BotFather to talk to OpenClaw on Telegram. New chats get a pairing code you approve in the Control UI. |
| `OPENCLAW_GATEWAY_PORT` | 8080 | Gateway port. Do not change. |
| `OPENCLAW_GATEWAY_TOKEN` | (secret) | Admin secret for the Control UI and every client that connects to the gateway. Generated for you; paste it on the Control UI login screen. |
| `OPENCLAW_WORKSPACE_DIR` | /data/workspace | The agent's workspace, on the volume. Do not change. |
| `OPENCLAW_RAILWAY_GATEWAY` | - | Gateway settings merged into openclaw.json on every boot: local mode, the public URL the Control UI is served from (add your custom domain here), and Railway's proxy range so logins through the Railway edge are accepted. No spaces. |

## Configuration

- **Start command:** `/bin/sh -c "set -f; lim=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ $lim != max ] && [ $lim -lt 1900000000 ] 2>/dev/null; then echo OpenClaw needs 2 GB of memory and this service has $((lim/1048576)) MB: serving a notice page instead. Raise the memory limit to 2 GB, then redeploy.; MB=$((lim/1048576)) exec node -e \"const mb=process.env.MB;const msg='OpenClaw could not start: it needs 2 GB of memory and this service has '+mb+' MB (Railway Free allows 0.5 GB and Trial 1 GB). Below 2 GB every restart is killed for memory and loops. Use the Hobby plan or higher, set the memory limit in the service settings to 2 GB or more, then redeploy.';require('http').createServer((q,r)=>{if(q.url==='/healthz'){r.end('ok');return}r.writeHead(503,{'content-type':'text/plain; charset=utf-8'});r.end(msg)}).listen(8080,'::')\"; fi; mkdir -p /data/.openclaw /data/workspace; fp=$(node /app/openclaw.mjs gateway recover-lock 2>&1 | grep -o -- '--confirm [0-9a-f]*' | head -n 1 | cut -d' ' -f2); if [ -n \"$fp\" ]; then echo Recovering the state lock a killed Gateway left behind; node /app/openclaw.mjs gateway recover-lock --confirm $fp; fi; node /app/openclaw.mjs config set gateway $OPENCLAW_RAILWAY_GATEWAY --strict-json --merge; exec tini -s -- node /app/docker-entrypoint.mjs node openclaw.mjs gateway --bind lan --port 8080"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/openclaw-gateway)
