# Deploy Agentes.chat with Bucket Drive & Daily Backups on Railway

Agentes AI team chat with Drive in a bucket and daily database backups

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agenteschat-with-bucket-drive-and-daily-)

## About

[agentes.chat](https://agentes.chat/) is an open-source workspace where people and AI agents collaborate in channels, threads, and direct messages. Agents can pick up tasks, run recurring workflows, and use connected tools. You choose the AI provider and decide which actions require approval. This community Railway template is maintained by jviars and deploys the upstream release under your Railway account.

![The engineering channel in agentes.chat, showing an investigation and an approval request](https://agentes.chat/landing/app-engineering-en-1280.webp)

*Product screenshot from agentes.chat.*

This template is built for running Agentes for the long haul, with storage that stays cheap as your Drive grows and a database you can get back if something goes wrong.

- **The Drive lives in a bucket, not on a disk.** Every file people and agents upload or make goes to a Railway storage bucket, **agentes-files**. Buckets cost about a tenth of volume storage per GB, egress is free, and downloads come straight from the bucket by short-lived private links, so large files never pass through the app. Without a bucket or a files folder, Agentes keeps Drive files inside Postgres, which makes the database, and every backup of it, grow with your files.
- **The database is backed up every day.** A **db-backup** service, running the upstream project's own backup image, dumps Postgres at 03:00 UTC into a second private bucket, **agentes-backups**, and deletes dumps after 14 days. Change `BACKUP_INTERVAL_HOURS` and `BACKUP_RETENTION_DAYS` to suit you, and set `BACKUP_AGE_RECIPIENT` to an age public key to encrypt each dump before it leaves Railway.
- **The agents' computer sets itself up.** At every start, **agent-computer** installs Chrome, a desktop, Claude Code and Codex from your own server's installer, fetches the runner that matches your server's version, and connects as *This server's computer*. Agents work as a non-root user, and their home folder sits on a volume, so sign-ins and work survive redeploys.
- **No idle disks.** The app keeps nothing on local disk, so only Postgres and the agents' home have volumes.

| Service | What it runs |
| --- | --- |
| **agentes.chat** | The official `ghcr.io/agentes-chat/agentes:latest` image: chat, the API, and background jobs. The only service with a public domain. |
| **Postgres** | PostgreSQL 18 on Railway's Postgres image. Accounts, conversations, tasks, and routines live here. |
| **agent-computer** | A Debian 12 container (`node:22-bookworm`) that runs the agentes.chat host runner on Bun, with Chrome, a desktop, Claude Code and Codex. The agents' home, `/home/agent`, is a volume. Its setup script is the `COMPUTER_SETUP` variable, so you can read exactly what it does. |
| **db-backup** | The upstream `ghcr.io/agentes-chat/backup:latest` image: a daily `pg_dump` of Postgres to the **agentes-backups** bucket. |
| **agentes-files** (bucket) | The Drive: every file people and agents upload or make. |
| **agentes-backups** (bucket) | The database dumps, kept 14 days by default. |

After deploying, open the generated web URL promptly to create the owner account. Add an AI provider in **Settings → AI and usage**, then check **Settings → Devices** for the computer. The computer takes a few extra minutes on each deploy while it installs its browser and desktop packages; list fewer tools in `COMPUTER_REQUIREMENTS` (for example `browser,claude`) to start faster.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agent-computer | `node:22-bookworm` | Database |
| db-backup | `ghcr.io/agentes-chat/backup:latest` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| agentes.chat | `ghcr.io/agentes-chat/agentes:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `SERVER_URL` | agent-computer | - | The Agentes address this computer connects to. Follows agentes.chat's PUBLIC_URL. |
| `COMPUTER_SETUP` | agent-computer | # The agents' computer for this Agentes server. Runs as root on every start, then hands over to the
# "agent" user. Only /home/agent (the volume) survives a redeploy: the browser and coding tools are
# reinstalled fresh each time, while the agents' files, sign-ins and Bun stay put.
set -euo pipefail
export HOME=/root
say() { printf '[computer] %s\n' "$*"; }
: "${SERVER_URL:?SERVER_URL is empty}"
: "${HOST_COMPUTER_TOKEN:?HOST_COMPUTER_TOKEN is empty}"

# 1. Wait for the app. On a first deploy it is still setting up its database.
for try in $(seq 1 90); do
  if curl -fsS -o /dev/null "$SERVER_URL/api/health"; then break; fi
  say "waiting for $SERVER_URL to answer ($try)"
  sleep 10
done

# 2. One unprivileged user owns the volume. Agents never work as root.
id agent >/dev/null 2>&1 || useradd --no-create-home --home-dir /home/agent --shell /bin/bash --uid 1001 agent
mkdir -p /home/agent
chown agent:agent /home/agent

# 3. Browser, desktop and coding tools, from this server's own installer.
installer=$(mktemp)
curl -fsSL "$SERVER_URL/api/machines/install.sh" -o "$installer"
sh "$installer" --requirements "${COMPUTER_REQUIREMENTS:-browser,desktop,claude,codex}" ||
  say "something did not install; Settings > Devices in Agentes shows what is missing"

# 4. Containers here have no user namespaces and a small /dev/shm: start Chrome without its sandbox
#    and with shared memory on disk. Only the agents' own browser runs on this machine.
chrome=/opt/google/chrome/chrome
if [ -x "$chrome" ] && [ ! -e "$chrome.bin" ]; then
  mv "$chrome" "$chrome.bin"
  printf '#!/bin/sh\nexec %s --no-sandbox --disable-dev-shm-usage --disable-gpu "$@"\n' "$chrome.bin" > "$chrome"
  chmod 755 "$chrome"
  say "Chrome adjusted for containers"
fi

# 5. Bun at the version this server's installer pins, then the server's runner, as the agent user.
export AGENTES_BUN_VERSION
AGENTES_BUN_VERSION=$(sed -n "s/^BUN_VERSION='\(.*\)'$/\1/p" "$installer")
rm -f "$installer"
say "handing over to the agent user"
exec runuser -u agent -- env HOME=/home/agent bash -euo pipefail -c '
  bun="$HOME/.bun/bin/bun"
  have=$("$bun" --version 2>/dev/null || true)
  if [ ! -x "$bun" ] || { [ -n "$AGENTES_BUN_VERSION" ] && [ "$have" != "$AGENTES_BUN_VERSION" ]; }; then
    curl -fsSL https://bun.sh/install | bash -s ${AGENTES_BUN_VERSION:+"bun-v$AGENTES_BUN_VERSION"} >/dev/null
  fi
  mkdir -p "$HOME/.agentes-runner"
  curl -fsSL "$SERVER_URL/runner/agentes-runner.mjs" -o "$HOME/.agentes-runner/agentes-runner.mjs"
  echo "[computer] runner starting on Bun $("$bun" --version)"
  exec "$bun" "$HOME/.agentes-runner/agentes-runner.mjs" host --server "$SERVER_URL" --token-env HOST_COMPUTER_TOKEN --name Railway
'
 | The script this service runs at every start: installs the browser, desktop and coding tools, adjusts Chrome for containers, then starts the Agentes runner as a non-root user. |
| `HOST_COMPUTER_TOKEN` | agent-computer | (secret) | The same pairing token as on agentes.chat, so the server accepts this computer. Read from there; don't edit. |
| `COMPUTER_REQUIREMENTS` | agent-computer | browser,desktop,claude,codex | What to install for the agents, comma separated: browser, desktop, claude, codex. Leave out what you don't use for faster starts. |
| `S3_REGION` | db-backup | - | Region of the agentes-backups bucket. Filled in from the bucket. |
| `S3_ENDPOINT` | db-backup | - | S3 endpoint of the agentes-backups bucket, where the dumps go. Filled in from the bucket. |
| `S3_PROVIDER` | db-backup | Other | Tells the backup tool this is a generic S3 store. Leave as is. |
| `DATABASE_URL` | db-backup | - | The database to back up: the Postgres service in this project. |
| `S3_ACCESS_KEY_ID` | db-backup | - | Access key for the agentes-backups bucket. Filled in from the bucket. |
| `S3_BACKUP_BUCKET` | db-backup | - | Name of the bucket the dumps are written to. Filled in from the bucket. |
| `BACKUP_AGE_RECIPIENT` | db-backup | - | Optional. An age public key (age1...). When set, each dump is encrypted before upload, so the bucket alone can't read it. Keep the private key off Railway. |
| `S3_SECRET_ACCESS_KEY` | db-backup | (secret) | Secret key for the agentes-backups bucket. Filled in from the bucket. |
| `BACKUP_INTERVAL_HOURS` | db-backup | 24 | Hours between dumps, counted from 03:00 UTC: 24 is once a day, 6 is four times a day. |
| `BACKUP_RETENTION_DAYS` | db-backup | 14 | Days to keep each dump before it is deleted. |
| `RCLONE_S3_FORCE_PATH_STYLE` | db-backup | false | Railway buckets are addressed by bucket name in the host. Leave as is. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | agentes.chat | 3000 | The port Agentes serves on inside the container. Railway routes the public domain here. |
| `S3_BUCKET` | agentes.chat | - | The agentes-files bucket's name, filled in from the bucket. |
| `S3_REGION` | agentes.chat | - | The agentes-files bucket's region, filled in from the bucket. |
| `TELEMETRY` | agentes.chat | off | Whether this server sends anonymous usage numbers to the Agentes project. Off here; set it to on to share them. |
| `PUBLIC_URL` | agentes.chat | - | The address people open Agentes at. Defaults to the Railway domain; replace it if you attach your own domain. |
| `S3_ENDPOINT` | agentes.chat | - | Drive files live in the agentes-files bucket, not on a disk. This is that bucket's S3 endpoint, filled in from the bucket. |
| `DATABASE_URL` | agentes.chat | - | Points Agentes at the Postgres service in this project, over the private network. |
| `AGENTES_SECRET` | agentes.chat | (secret) | Encrypts every secret Agentes saves (AI keys, connector logins, mailboxes). Made once at deploy. Copy it somewhere safe: a database backup can't be restored without it, and changing it makes saved secrets unreadable. |
| `S3_ACCESS_KEY_ID` | agentes.chat | - | Access key for the agentes-files bucket, filled in from the bucket. |
| `HOST_COMPUTER_TOKEN` | agentes.chat | (secret) | Pairs this server with the agent-computer service, so agents have a computer with no extra setup. Made at deploy; keep it private. |
| `S3_SECRET_ACCESS_KEY` | agentes.chat | (secret) | Secret key for the agentes-files bucket, filled in from the bucket. |

## Configuration

- **Start command:** `bash -c 'eval "$COMPUTER_SETUP"'`
- **Volume:** `/home/agent`
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agenteschat-with-bucket-drive-and-daily-)
