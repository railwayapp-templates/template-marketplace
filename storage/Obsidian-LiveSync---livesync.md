# Deploy Obsidian LiveSync on Railway

Obsidian sync with CouchDB and LiveSync. Keep your vault on your server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/livesync)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/livesync?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=livesync)

[Self-hosted LiveSync](https://github.com/vrtmrz/obsidian-livesync) is the community Obsidian plugin that syncs your vault between desktop and mobile devices in near real time through a server you own. This template runs that server: the official Apache CouchDB image, pinned to a release, set up the way the plugin's own documentation asks, with your vault database created and a ready Setup URI printed in the deploy logs.

- **Ready for the plugin.** Every boot writes the settings the plugin's "Check server requirements" looks for: login required everywhere, the `WWW-Authenticate` header, CORS for `app://obsidian.md`, `capacitor://localhost` and `http://localhost` with credentials, a 4 GB request limit and 50 MB documents. All checks pass on a fresh deploy.
- **Locked from the start.** CouchDB's admin user and password are generated at deploy. Without them every path answers 401, including the Fauxton admin UI; only `/_up`, which says "ok", is open so Railway can check the service.
- **One service, one volume.** CouchDB keeps every database on a volume at `/opt/couchdb/data`, so your notes survive redeploys and upgrades.
- **Setup URI in the logs.** The deploy logs print a Setup URI made with the plugin's own settings and encryption format, so the first device is set up by pasting it. Vault end-to-end encryption is on, with a generated passphrase.
- **A clear page instead of a crash loop.** If a variable is malformed or the service has too little memory, the domain shows a page that says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LiveSync | [two-workspaces/obsidian-livesync](https://github.com/two-workspaces/obsidian-livesync) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 5984 | Port CouchDB listens on; leave it at 5984. |
| `CORS_ORIGINS` | app://obsidian.md,capacitor://localhost,http://localhost | Origins allowed to call CouchDB from a browser context: Obsidian desktop, mobile and localhost. Leave as is. |
| `COUCHDB_USER` | (secret) | CouchDB admin username, which the plugin signs in with. Generated at deploy so strangers can't guess it; change it and redeploy to rename. |
| `LIVESYNC_URL` | - | Address your devices use to reach this server, written into the Setup URI. On a custom domain, set it to https://your.domain and redeploy. |
| `COUCHDB_SECRET` | (secret) | Signs CouchDB's login cookies, generated at deploy. Changing it signs out cookie sessions. |
| `COUCHDB_DATABASE` | obsidiannotes | Database created on first boot for your first vault and used in the Setup URI. Each vault needs its own database; empty creates none. |
| `COUCHDB_PASSWORD` | (secret) | CouchDB admin password (12+ characters, no spaces), generated at deploy. To change it, edit it here and redeploy, then update it in the plugin on each device. |
| `LIVESYNC_PASSPHRASE` | - | End-to-end encryption passphrase for the vault, put in the Setup URI; notes are encrypted on your devices before they reach the server. Keep a copy; don't change it after the first device is set up. |
| `SETUP_URI_PASSPHRASE` | - | Passphrase that opens the Setup URI printed in the deploy logs. Generated at deploy. |

## Configuration

- **Healthcheck:** `/_up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/couchdb/data`

**Category:** Storage · **Languages:** TypeScript, Shell, Perl, Dockerfile

[View on Railway →](https://railway.com/deploy/livesync)
