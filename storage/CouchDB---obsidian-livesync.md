# Deploy CouchDB on Railway

Sync Obsidian notes across devices with your own CouchDB server. [Nov'26]

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/obsidian-livesync)

## About

![Obsidian Self-hosted LiveSync setup screen](https://raw.githubusercontent.com/vrtmrz/obsidian-livesync/main/images/quick_setup_1.png)

Self-hosted LiveSync is the most popular community sync plugin for Obsidian, with **12,000+ GitHub stars**. It keeps your vault in sync across desktop and mobile in near real time, with optional end-to-end encryption. It needs a CouchDB server, and this template gives you one on Railway, already configured for the plugin, with HTTPS and your notes on a persistent volume. Official Obsidian Sync costs $4–5/month per user. Your own LiveSync server costs about $2–4/month, and your notes never leave infrastructure you control.

---

LiveSync doesn't use a normal file server. It talks to CouchDB, which needs a specific configuration: every request authenticated, CORS opened for the Obsidian desktop and mobile apps, large request and document limits for attachments, and the right auth challenge header. Upstream ships this as a config file plus a helper container that runs after CouchDB starts. Neither works on most PaaS hosts, which is where most self-hosting attempts get stuck.

This template does all of that at boot. On Railway you get automatic HTTPS (which Obsidian mobile requires), a generated admin password, and a database that's ready for the plugin's setup wizard. The CPU scheduler is pinned to the container's real quota, so CouchDB doesn't over-allocate threads on shared hardware.

**Change settings through Railway variables, not Fauxton.** Config edits made in CouchDB's Fauxton UI live inside the container and are lost when it's recreated. Set the matching Railway variable instead; it's re-applied on every deploy.

Typical cost: **~$2–4/month** on Railway for a personal vault. Obsidian Sync is $4/month billed yearly or $5 monthly per user. Railway also lets you share one server between several vaults or family members, each with its own database.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| couchdb | [gridalpha/obsidian-livesync-railway](https://github.com/gridalpha/obsidian-livesync-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the internal health check. Keep it private; the domain uses CouchDB's own port. |
| `COUCHDB_USER` | (secret) | Admin username for CouchDB; enter it in the Self-hosted LiveSync plugin. |
| `COUCHDB_SECRET` | (secret) | Generated key that signs CouchDB login cookies. Leave it unchanged. |
| `COUCHDB_DATABASE` | obsidiannotes | Database created on first start to hold your vault. |
| `COUCHDB_PASSWORD` | (secret) | Generated admin password; paste it into the LiveSync plugin together with the username. |
| `COUCHDB_CORS_ORIGINS` | app://obsidian.md,capacitor://localhost,http://localhost | Origins of the Obsidian desktop and mobile apps, so they can sync. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/couchdb/data`

**Category:** Storage · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/obsidian-livesync)
