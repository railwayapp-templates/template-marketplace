# Deploy KiroCrew AI Agent Gateway on Railway

Always-on AI agent gateway: dashboard, Slack/Discord bots, crons, webhooks

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kirocrew-ai-agent-gateway)

## About

[Kiro Crew](https://github.com/kirodotdev/KiroCrew) is a persistent, self-improving workspace for development work that keeps going beyond a single session. Its **gateway** runs your AI crew 24/7: a web dashboard, channel bots (Slack, Discord, Telegram, WeCom, Weixin, Webex), scheduled jobs (crons), authenticated webhooks and the kiro-cli agent runtime — so your agents keep working, monitoring and reacting to events while your laptop is closed.

This template runs the official `ghcr.io/kirodotdev/kirocrew:stable` image (gateway on port 5476) with:

- a persistent volume at `/home/kirocrew` (config, credentials, sessions and memory survive redeploys); the start command fixes volume ownership and then drops to the image's non-root `kirocrew` user
- `KIROCREW_CORS_ORIGINS` set to your Railway domain so the dashboard accepts your browser
- `KIROCREW_ALLOW_UNSANDBOXED=1`: Railway containers do not allow user namespaces, so agent commands run without Kiro Crew's inner sandbox — the container is the isolation boundary (only add credentials you are comfortable exposing to the agent)
- a healthcheck on `/api/health`; every other API route requires a dashboard token
- an opt-in same-host relay (the `KIROCREW_LAUNCHER` variable, plain Python) that forwards Railway's public port to the gateway on 127.0.0.1, enabled with `KIROCREW_RELAY_ENABLED=1`. This is KiroCrew's documented reverse-proxy setup: the per-IP session pin is then shared, and the dashboard token is the access control.

**After deploy (one-time, using the Railway CLI):**
1. In the `kirocrew` service's Variables, set `KIROCREW_RELAY_ENABLED=1` and redeploy. Railway's edge reaches the service from changing IPs, and KiroCrew pins each dashboard session to the client IP, so without this every dashboard call fails with "IP mismatch". With it on, a small same-host relay (the `KIROCREW_LAUNCHER` variable, plain Python) forwards the public port to the gateway on 127.0.0.1. This is KiroCrew's documented reverse-proxy setup: the IP pin is then shared, and the dashboard token is the access control.
2. Install the Railway CLI, run `railway link` to this project, then mint a login link: `railway ssh --service kirocrew` and inside it `su -s /bin/sh kirocrew -c "kirocrew token --ttl 2h --port 5477"` (use `--port 5476` if the relay is off). Open the printed link right away, replacing `http://localhost:<port>` with your Railway domain.
3. Log in the agent runtime: `su -s /bin/sh kirocrew -c "kiro-cli login"` (or set `KIRO_API_KEY` on the service instead).
4. Optionally add channel credentials (`SLACK_BOT_TOKEN` + `SLACK_APP_TOKEN` + `KIROCREW_OWNER_ID`, `DISCORD_BOT_TOKEN`, `TELEGRAM_BOT_TOKEN`, …) as service variables and redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| kirocrew | `ghcr.io/kirodotdev/kirocrew:stable` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | - | Public port Railway routes to (the dashboard, or the relay when KIROCREW_RELAY_ENABLED=1). |
| `KIROCREW_LAUNCHER` | # KiroCrew launcher for Railway.
# Default: drop to the non-root kirocrew user and start the gateway exactly as the image does
# (dashboard on 0.0.0.0:$PORT).
# Opt-in, KIROCREW_RELAY_ENABLED=1: KiroCrew's documented same-host reverse-proxy setup
# (docs/guides/remote-and-mobile.md, "Behind a reverse proxy"). The gateway listens on
# 127.0.0.1:$PORT+1 and this relay forwards Railway's public $PORT to it. Railway's edge
# connects from changing IPs, which breaks KiroCrew's per-IP session pin; behind the relay
# the pin is shared and the dashboard token is the access control.
import asyncio, os, pwd
user = pwd.getpwnam("kirocrew")
os.setgroups([])
os.setgid(user.pw_gid)
os.setuid(user.pw_uid)
os.environ.update(HOME=user.pw_dir, USER="kirocrew")
PUBLIC_PORT = int(os.environ.get("PORT") or 5476)
if os.environ.get("KIROCREW_RELAY_ENABLED") != "1":
    os.execvp("kirocrew-entrypoint", ["kirocrew-entrypoint", "gateway"])
GATEWAY_PORT = PUBLIC_PORT + 1
os.environ.update(KIROCREW_BIND="127.0.0.1", KIROCREW_PORT=str(GATEWAY_PORT))
async def pipe(reader, writer):
    try:
        while data := await reader.read(65536):
            writer.write(data)
            await writer.drain()
    except Exception:
        pass
    finally:
        writer.close()
async def handle(client_reader, client_writer):
    for _ in range(100):
        try:
            gw_reader, gw_writer = await asyncio.open_connection("127.0.0.1", GATEWAY_PORT)
            break
        except OSError:
            await asyncio.sleep(0.3)
    else:
        client_writer.close()
        return
    await asyncio.gather(pipe(client_reader, gw_writer), pipe(gw_reader, client_writer))
async def serve():
    server = await asyncio.start_server(handle, "0.0.0.0", PUBLIC_PORT)
    await server.serve_forever()
if os.fork() == 0:
    asyncio.run(serve())
    os._exit(0)
os.execvp("kirocrew-entrypoint", ["kirocrew-entrypoint", "gateway", "--port", str(GATEWAY_PORT)])
 | Launcher script (plain Python). Do not edit unless you know why. |
| `KIROCREW_CORS_ORIGINS` | - | Origins allowed to use the dashboard. Defaults to this service's Railway domain; update it if you add a custom domain. |
| `KIROCREW_RELAY_ENABLED` | 0 | Set to 1 to run KiroCrew behind a same-host relay (needed for dashboard login on Railway; see README). |
| `KIROCREW_ALLOW_UNSANDBOXED` | - | Railway containers cannot create user namespaces, so agent commands run without KiroCrew's inner sandbox; the container is the isolation boundary. |

## Configuration

- **Start command:** `/bin/sh -c "chown -R kirocrew:kirocrew /home/kirocrew && exec python3 -c \"$KIROCREW_LAUNCHER\""`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/kirocrew`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/kirocrew-ai-agent-gateway)
