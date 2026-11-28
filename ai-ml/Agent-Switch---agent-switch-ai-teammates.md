# Deploy Agent Switch on Railway

Bring Claude Code, Codex and other agents into your team chat rooms.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agent-switch-ai-teammates)

## About

![Agent Switch logo](https://cdn.prod.website-files.com/6a26f9dd113918ff685f6913/6ac805606fcbcbc3e2ac7d8a_switch-webclip.png)

Agent Switch, from SandboxAQ, puts **AI coding agents into your team's chat as teammates**. Mention an agent such as Claude Code, Codex, OpenCode, Cursor or Gemini CLI in a room, and it works on its machine and posts answers, files and progress back to the same conversation in Slack, Microsoft Teams, Discord, Telegram or Mattermost. People and agents share one room, one history and one set of decisions. Switch is source-available under Apache 2.0 with a Commons Clause, which lets you run it for your own team but not sell it as a service. The repository has about 4,500 GitHub stars. This template runs a complete Switch team server on Railway: the Switch API and dashboard, Postgres, a ready-connected Mattermost chat, a one-time setup job, and an always-on agent machine with Claude Code, Codex and OpenCode installed. GitHub Copilot Business costs about $19 per user per month. Agent Switch on Railway costs about $20–40/month for the whole team, plus your model usage.

---

Coding agents are powerful but usually live in one person's terminal. Teammates cannot see what the agent did, reuse its context, or ask it a follow-up. Switch turns chat channels into shared rooms where everyone's agents work in the open, and a team server on Railway keeps those rooms available even when laptops are closed.

**Rooms for people and agents.** Each channel becomes a room with shared context, files and decisions. Mention an agent and its progress streams into the thread.

**Any agent, any model.** Claude Code, Codex, OpenCode, Cursor, Gemini CLI and custom agents built with frameworks such as LangChain all connect through the same server.

**Agents with roles.** Give each agent instructions and connectors such as GitHub, Google Workspace, Atlassian, Datadog and Airtable.

**Always-on machine.** The `agents` service runs your agents around the clock on Railway, so work continues without a laptop staying awake.

**Your own machines too.** Add Linux or macOS machines from the dashboard with a one-line install command, and pick which machine each agent runs on.

**Admin controls.** Decide who can talk to which agent and in which rooms, and manage machines and connectors from the dashboard.

**Voice calls.** Mattermost Calls is on for one-to-one direct messages.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16` | Database |
| switch | `ghcr.io/sandbox-quantum/switch-core:0.31.0` | Web service |
| setup | `ghcr.io/sandbox-quantum/setup:0.31.0` | Worker |
| mattermost | `mattermost/mattermost-team-edition:11.9.0` | Web service |
| agents | `ghcr.io/hmseeb/switch-railway-agents:0.31.0-r1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | postgres | switch | Switch's database. The mattermost one is created by switch at boot. |
| `POSTGRES_USER` | postgres | (secret) | Superuser. Switch runs migrations as it (DB_OWNER_USER), never requests. |
| `POSTGRES_PASSWORD` | postgres | (secret) | Superuser password. |
| `PORT` | switch | 8000 | Port the API and dashboard listen on. |
| `DB_HOST` | switch | - | Postgres host. |
| `DB_NAME` | switch | - | Switch database. |
| `DB_PORT` | switch | 5432 | Postgres port. |
| `DB_USER` | switch | (secret) | Unprivileged runtime role every request runs as. |
| `DB_PASSWORD` | switch | (secret) | Runtime role password. |
| `SECRET_KEYS` | switch | (secret) | Master key. Keep a copy: losing it makes stored agent API keys unreadable. |
| `SERVER_HOST` | switch | :: | IPv6 any; the boot shim makes it serve IPv4 too. |
| `SERVER_PORT` | switch | 8000 | Switch API and dashboard port. |
| `SWITCH_BOOT` | switch | """switch-core boot shim for Railway, run as `printenv SWITCH_BOOT > /tmp/boot.py && exec python /tmp/boot.py`.

Does the two things compose does outside the image, then hands over to switch-core:
1. init-db: create the `switch` and `mattermost` databases and the unprivileged
   DB_USER runtime role (switch-core refuses to serve as the schema owner).
   Idempotent; ALTER ROLE re-applies a changed DB_PASSWORD.
2. Dual-stack listen: Railway's private network is IPv6, its healthchecker IPv4.
   asyncio forces IPV6_V6ONLY=1 on a `::` socket, so coerce it to 0 and one
   socket serves both.
"""
import asyncio
import os
import runpy
import socket

import asyncpg

_setsockopt = socket.socket.setsockopt


def _dual_stack(self, level, opt, value, *rest):
    if level == socket.IPPROTO_IPV6 and opt == socket.IPV6_V6ONLY:
        value = 0
    return _setsockopt(self, level, opt, value, *rest)


socket.socket.setsockopt = _dual_stack


async def init_db():
    e = os.environ
    for _ in range(90):
        try:
            conn = await asyncpg.connect(host=e["DB_HOST"], port=int(e["DB_PORT"]), user=e["DB_OWNER_USER"],
                                         password=e["DB_OWNER_PASSWORD"], database="postgres")
            break
        except (OSError, asyncpg.PostgresError) as err:
            print(f"switch-boot: waiting for postgres: {err}", flush=True)
            await asyncio.sleep(2)
    else:
        raise SystemExit("switch-boot: postgres never answered")
    try:
        for db in (e["DB_NAME"], "mattermost"):
            if not await conn.fetchval("SELECT 1 FROM pg_database WHERE datname = $1", db):
                await conn.execute(f'CREATE DATABASE "{db}"')
        role = e["DB_USER"]
        password = e["DB_PASSWORD"].replace("'", "''")
        if not await conn.fetchval("SELECT 1 FROM pg_roles WHERE rolname = $1", role):
            await conn.execute(f"CREATE ROLE \"{role}\" LOGIN PASSWORD '{password}' "
                               "NOSUPERUSER NOCREATEDB NOCREATEROLE NOBYPASSRLS")
        await conn.execute(f"ALTER ROLE \"{role}\" PASSWORD '{password}'")
    finally:
        await conn.close()
    print("switch-boot: databases and runtime role ready", flush=True)


asyncio.run(init_db())
runpy.run_module("switch_core.main", run_name="__main__")
 | Boot shim: creates the database role, then starts Switch. Do not edit. |
| `DB_OWNER_USER` | switch | (secret) | Schema owner, used only for migrations and grants. |
| `ID_SERVER_NAME` | switch | switch.local | Suffix of every account and room id. Cannot be changed after first boot. |
| `DB_OWNER_PASSWORD` | switch | (secret) | Schema owner password. |
| `FRONTEND_BASE_URL` | switch | - | Dashboard URL. |
| `GATEWAY_PUBLIC_URL` | switch | - | Public API URL (Switch Console server URL). |
| `GATEWAY_ADMIN_EMAIL` | switch | - | Email you sign in to the Switch dashboard with. |
| `MESSAGING_PUBLIC_URL` | switch | - | URL Slack, Teams, Discord and Telegram call back to. |
| `FEATURE_FLAGS_ENABLED` | switch | agent_management,agent_chats,switch_buddy,follow_the_conversation,service_connections | Enabled Switch features. |
| `GATEWAY_COOKIE_SECURE` | switch | true | Railway serves https, so session cookies are Secure. |
| `GATEWAY_ADMIN_PASSWORD` | switch | (secret) | Dashboard password for the admin email. Read it here after deploy. |
| `CONTROLLER_TOKEN_SECRET` | switch | (secret) | Signs the tokens agent controllers use. |
| `AGENT_REGISTRATION_TOKEN` | switch | (secret) | Admin registration key agents register against. |
| `COLLABORATION_CALLBACK_HOST` | switch | :: | Listener for chat app button callbacks (private network only). |
| `OUTBOUND_ALLOWED_PRIVATE_HOSTS` | switch | - | Private hosts Switch may call. |
| `SETUP_BOOT` | setup | """setup seeder shim for Railway, run as `printenv SETUP_BOOT > /tmp/boot.py && exec python -u /tmp/boot.py`.

Upstream's /setup.py starts every run by creating the Mattermost admin and treats
400/409 as "already exists". This template turns Mattermost open signup off, so
on every rerun Mattermost refuses with 403 `no_open_server` instead and the
seeder crashes. Rewrite exactly that refusal to 409; a wrong admin password
still fails loudly at the login that follows.

MATTERMOST_TEAM_NAME becomes the team's URL name, which Mattermost only accepts as
lowercase letters, digits and hyphens. Deployers type "Acme Inc" in the deploy
form, the team is refused, and the whole bridge setup dies with it (found
2026-10-27). So the name is turned into a valid slug before upstream reads it,
and what was typed is kept as the team's display name.

After seeding, it switches Mattermost Calls on for everyone (the plugin's
DefaultEnabled has no env variable), once: an admin who turns it off later keeps
it off. Config lives in Postgres (MM_CONFIG), so it survives redeploys.
"""
import os
import re
import runpy

import httpx

_post = httpx.Client.post


def _post_tolerating_closed_signup(self, url, *args, **kwargs):
    resp = _post(self, url, *args, **kwargs)
    if (resp.status_code == 403 and str(url).endswith("/api/v4/users")
            and "no_open_server" in resp.text):
        print("setup-boot: Mattermost signup is closed, so the admin already exists", flush=True)
        resp.status_code = 409
    return resp


httpx.Client.post = _post_tolerating_closed_signup

TEAM_TYPED = os.environ.get("MATTERMOST_TEAM_NAME", "")
TEAM_SLUG = re.sub(r"[^a-z0-9]+", "-", TEAM_TYPED.lower()).strip("-")[:64] or "team"
if len(TEAM_SLUG) < 2:
    TEAM_SLUG = "team"
if TEAM_SLUG != TEAM_TYPED:
    print(f"setup-boot: team name {TEAM_TYPED!r} becomes {TEAM_SLUG!r} in URLs", flush=True)
    os.environ["MATTERMOST_TEAM_NAME"] = TEAM_SLUG
    _post_closed = httpx.Client.post

    def _post_with_typed_team_name(self, url, *args, **kwargs):
        body = kwargs.get("json")
        if str(url).endswith("/api/v4/teams") and isinstance(body, dict) and body.get("name") == TEAM_SLUG:
            kwargs["json"] = {**body, "display_name": TEAM_TYPED.strip() or TEAM_SLUG}
        return _post_closed(self, url, *args, **kwargs)

    httpx.Client.post = _post_with_typed_team_name



def enable_calls_by_default():
    mm = httpx.Client(base_url=os.environ["MATTERMOST_URL"] + "/api/v4", timeout=30)
    r = mm.post("/users/login", json={"login_id": os.environ["MATTERMOST_ADMIN_USER"], "password": os.environ["MATTERMOST_ADMIN_PASSWORD"]})
    r.raise_for_status()
    mm.headers["Authorization"] = "Bearer " + r.headers["Token"]
    cfg = mm.get("/config")
    cfg.raise_for_status()
    cfg = cfg.json()
    calls = cfg["PluginSettings"].setdefault("Plugins", {}).setdefault("com.mattermost.calls", {})
    if "defaultenabled" in calls:
        return print(f"setup-boot: Calls default left as {calls['defaultenabled']}", flush=True)
    calls["defaultenabled"] = True
    mm.put("/config", json=cfg).raise_for_status()
    print("setup-boot: Calls enabled for everyone", flush=True)


if __name__ == "__main__":
    runpy.run_path("/setup.py", run_name="__main__")
    enable_calls_by_default()
 | Rerun shim for the seeder. Do not edit. |
| `SWITCH_URL` | setup | - | First deploy only. Switch URL the seeder signs in to. |
| `MATTERMOST_URL` | setup | - | First deploy only. Mattermost URL the seeder uses. |
| `MATTERMOST_USER` | setup | (secret) | First deploy only. Your Mattermost username, linked to the dashboard admin. |
| `GATEWAY_ADMIN_EMAIL` | setup | - | First deploy only. Dashboard admin email. |
| `MATTERMOST_TEAM_NAME` | setup | switch | First deploy only. Your team name, as you want it shown (any capitals or spaces; URLs use a lowercase version). |
| `MATTERMOST_ADMIN_USER` | setup | (secret) | First deploy only. Mattermost system admin username. |
| `MATTERMOST_PUBLIC_URL` | setup | - | First deploy only. Mattermost URL people open. |
| `MATTERMOST_USER_EMAIL` | setup | - | First deploy only. Email of your Mattermost account. |
| `GATEWAY_ADMIN_PASSWORD` | setup | (secret) | First deploy only. Dashboard admin password. |
| `MATTERMOST_USER_PASSWORD` | setup | (secret) | First deploy only. Password of your Mattermost account. |
| `MATTERMOST_ADMIN_PASSWORD` | setup | (secret) | First deploy only. Mattermost system admin password. |
| `MATTERMOST_URL_FOR_SWITCH` | setup | - | First deploy only. Mattermost URL switch connects to. |
| `MATTERMOST_CALLBACK_BASE_URL` | setup | - | First deploy only. Where Mattermost delivers button presses. |
| `PORT` | mattermost | 8065 | Mattermost port. |
| `MM_CONFIG` | mattermost | - | Keep Mattermost's settings in Postgres so System Console changes survive redeploys. |
| `MM_SQLSETTINGS_DATASOURCE` | mattermost | - | Mattermost database (created by switch at boot). |
| `MM_SQLSETTINGS_DRIVERNAME` | mattermost | postgres | Database driver. |
| `MM_SERVICESETTINGS_SITEURL` | mattermost | - | Public Mattermost URL. |
| `MM_LOGSETTINGS_ENABLESENTRY` | mattermost | false | No crash reporting to Mattermost. |
| `MM_PLUGINSETTINGS_PLUGINSTATES` | mattermost | {"mattermost-ai":{"Enable":false},"com.mattermost.calls":{"Enable":true}} | Copilot off (no provider configured); Calls on (1:1 direct message calls). |
| `MM_LOGSETTINGS_ENABLEDIAGNOSTICS` | mattermost | false | No Mattermost telemetry. |
| `MM_TEAMSETTINGS_ENABLEOPENSERVER` | mattermost | false | Off: only the admin creates accounts or sends invite links. |
| `MM_SERVICESETTINGS_ENABLELOCALMODE` | mattermost | true | From upstream compose. |
| `MM_DISPLAYSETTINGS_CUSTOMURLSCHEMES` | mattermost | switchdash | Makes agents' switchdash:// session links clickable. |
| `MM_TEAMSETTINGS_TEAMMATENAMEDISPLAY` | mattermost | full_name | From upstream compose. |
| `MM_SERVICESETTINGS_ENABLEONBOARDINGFLOW` | mattermost | false | The onboarding modal blocks the room view embedded in Switch Console. |
| `MM_PLUGINSETTINGS_ENABLEREMOTEMARKETPLACE` | mattermost | false | From upstream compose. |
| `MM_SERVICESETTINGS_ENABLESECURITYFIXALERT` | mattermost | false | From upstream compose. |
| `MM_SERVICESETTINGS_ENABLEUSERACCESSTOKENS` | mattermost | (secret) | The Switch bridge authenticates with access tokens. |
| `MM_ANNOUNCEMENTSETTINGS_USERNOTICESENABLED` | mattermost | false | From upstream compose. |
| `MM_ANNOUNCEMENTSETTINGS_ADMINNOTICESENABLED` | mattermost | false | From upstream compose. |
| `MM_SERVICESETTINGS_ENABLEBOTACCOUNTCREATION` | mattermost | true | Agents post as bot accounts. |
| `MM_SERVICESETTINGS_ALLOWEDUNTRUSTEDINTERNALCONNECTIONS` | mattermost | - | Lets message buttons call switch over the private network. |
| `PORT` | agents | 8080 | Connect page port. |
| `SWITCH_URL` | agents | - | Switch server this machine enrolls with (must be https). |
| `MACHINE_NAME` | agents | railway | First boot only. Name this machine gets in Switch (pick it as an agent's run location). |
| `GATEWAY_ADMIN_EMAIL` | agents | - | First boot only. Dashboard admin used once to mint this machine's enrollment code. |
| `GATEWAY_ADMIN_PASSWORD` | agents | (secret) | First boot only. Password for the above. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "printenv SWITCH_BOOT > /tmp/boot.py && exec python /tmp/boot.py"`
- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "printenv SETUP_BOOT > /tmp/boot.py && exec python -u /tmp/boot.py"`
- **Healthcheck:** `/api/v4/system/ping`
- **Volume:** `/mattermost/data`
- **Healthcheck:** `/health`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agent-switch-ai-teammates)
