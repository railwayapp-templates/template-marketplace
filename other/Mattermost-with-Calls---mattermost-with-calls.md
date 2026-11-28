# Deploy Mattermost (with Calls) on Railway

Slack alternative with voice calls; files and settings survive redeploys

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mattermost-with-calls)

## About

Mattermost is open source team chat: channels, direct messages, threads, file sharing, search, and integrations, in an app your team runs itself. This template runs Mattermost Team Edition 12 with voice calls switched on and everything your team creates kept safe across redeploys.

The template deploys three services:

- **Mattermost**: the server and web app, with a volume for uploaded files and installed plugins
- **Postgres**: messages, accounts, and Mattermost's own settings
- **setup**: a one-shot job that creates your admin account and turns voice calls on for everyone, then shows Completed

What it does differently:

- **Your files survive redeploys.** Uploads and installed plugins live on a volume. Templates without one lose every attachment on the next redeploy.
- **Your settings survive redeploys.** System Console changes are stored in Postgres instead of a file inside the container.
- **Voice calls work out of the box.** Mattermost ships its Calls plugin in test mode, where only admins can start a call. Here every user can, with no extra networking.
- **Nobody can claim your server.** The admin account is created for you with a generated password, instead of going to whoever opens the URL first. Open signup is off; people join through invite links.
- **Always the newest stable Mattermost.** New deploys pull the current release (not a release candidate), and Mattermost upgrades its own database on start.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Mattermost | `mattermost/mattermost-team-edition:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| setup | `python:3.12-slim` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Mattermost | 8065 | Mattermost port. |
| `MM_CONFIG` | Mattermost | - | Keep settings in Postgres so System Console changes survive redeploys. |
| `MM_SQLSETTINGS_DATASOURCE` | Mattermost | - | Database connection. |
| `MM_SQLSETTINGS_DRIVERNAME` | Mattermost | postgres | Database driver. |
| `MM_SERVICESETTINGS_SITEURL` | Mattermost | - | Public URL. Change it when you add a custom domain. |
| `MM_PLUGINSETTINGS_DIRECTORY` | Mattermost | /mattermost/data/plugins | Server plugins on the volume, so installed plugins survive redeploys. |
| `MM_TEAMSETTINGS_ENABLEOPENSERVER` | Mattermost | false | People join through invite links, not open signup. |
| `MM_PLUGINSETTINGS_CLIENTDIRECTORY` | Mattermost | /mattermost/data/client-plugins | Web app plugins on the volume. |
| `MM_EMAILSETTINGS_SENDPUSHNOTIFICATIONS` | Mattermost | true | Push notifications to the Mattermost mobile apps. |
| `MM_EMAILSETTINGS_PUSHNOTIFICATIONSERVER` | Mattermost | https://push-test.mattermost.com | Mattermost's free push notification service (TPNS). Use your own proxy or HPNS if you have a licence. |
| `POSTGRES_DB` | Postgres | mattermost | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. |
| `SETUP_SCRIPT` | setup | """One-shot seeder for the Mattermost Railway template, run as
`printenv SETUP_SCRIPT > /tmp/setup.py && exec python -u /tmp/setup.py` (stdlib only).

On a fresh server it creates the system admin from MM_ADMIN_* (Mattermost makes the
first account an admin even with open signup off), so nobody who opens the URL first
can claim the server. Then it turns Mattermost Calls on for everyone: the plugin
ships in test mode, where only admins can start calls, and that setting has no env
variable. It sets that only while it was never set, so a rerun never undoes a
choice made later in the System Console. Idempotent; safe to redeploy.
"""
import json
import os
import sys
import time
import urllib.error
import urllib.request

API = os.environ["MATTERMOST_URL"].rstrip("/") + "/api/v4"


def call(method, path, body=None, token=None):
    req = urllib.request.Request(API + path, method=method, data=json.dumps(body).encode() if body is not None else None,
                                 headers={"Content-Type": "application/json", **({"Authorization": f"Bearer {token}"} if token else {})})
    try:
        with urllib.request.urlopen(req, timeout=30) as r:
            return r.status, r.headers, json.loads(r.read() or b"null")
    except urllib.error.HTTPError as e:
        return e.code, e.headers, json.loads(e.read() or b"null")


for attempt in range(60):
    try:
        if call("GET", "/system/ping")[0] == 200:
            break
    except OSError as e:
        print(f"waiting for Mattermost: {e}", flush=True)
    time.sleep(5)
else:
    sys.exit("Mattermost never answered")

user, password, email = os.environ["MM_ADMIN_USERNAME"], os.environ["MM_ADMIN_PASSWORD"], os.environ["MM_ADMIN_EMAIL"]
status, _, body = call("POST", "/users", {"username": user, "password": password, "email": email})
if status == 201:
    print(f"Created system admin {user} <{email}>", flush=True)
elif "pwd" in str((body or {}).get("id", "")):
    sys.exit(f"Mattermost refused MM_ADMIN_PASSWORD: {(body or {}).get('message')}")
else:  # the server already has accounts: created by an earlier run, or by a person
    print(f"Admin not created ({status} {(body or {}).get('id', '')}): the server already has accounts.", flush=True)

status, headers, _ = call("POST", "/users/login", {"login_id": user, "password": password})
if status != 200:
    print(f"Cannot sign in as {user} ({status}), so the admin was changed or made by someone else. Nothing to do.", flush=True)
    sys.exit(0)
token = headers["Token"]

status, _, cfg = call("GET", "/config", token=token)
if status != 200:
    sys.exit(f"Could not read the config: {status}")
calls = cfg["PluginSettings"].setdefault("Plugins", {}).setdefault("com.mattermost.calls", {})
if "defaultenabled" in calls:
    print(f"Calls default left as {calls['defaultenabled']}. Setup complete.", flush=True)
    sys.exit(0)
calls["defaultenabled"] = True
status, _, body = call("PUT", "/config", cfg, token=token)
if status != 200:
    sys.exit(f"Could not enable Calls: {status} {body}")
print("Calls enabled for everyone. Setup complete.", flush=True)
 | Seeder script. Do not edit. |
| `MATTERMOST_URL` | setup | - | First deploy only. Mattermost on the private network. |
| `MM_ADMIN_EMAIL` | setup | - | Your email. It becomes the Mattermost system admin account. |
| `MM_ADMIN_PASSWORD` | setup | (secret) | First deploy only. System admin password. Change it in Mattermost after you sign in. |
| `MM_ADMIN_USERNAME` | setup | (secret) | First deploy only. System admin username. |

## Configuration

- **Healthcheck:** `/api/v4/system/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/mattermost/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "printenv SETUP_SCRIPT > /tmp/setup.py && exec python -u /tmp/setup.py"`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mattermost-with-calls)
