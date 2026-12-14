# Deploy linkding on Railway

Self-hosted bookmark manager with tags, search and browser extensions

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/linkding-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/linkding-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=linkding-server)

[linkding](https://github.com/sissbruecker/linkding) is a fast, minimal, self-hosted bookmark manager: save links with tags and notes, find them again with full-text search and filters, keep a reading list of unread links, share bookmarks with other users or publicly, and add pages from any browser with the official Firefox and Chrome extensions or a bookmarklet. It imports and exports the standard browser bookmark file, attaches uploaded files to bookmarks, and has a REST API used by mobile apps and scripts. This template runs the official linkding 1.47.0 image on Railway with its database on a persistent volume and an admin account created from your variables.

Deploy, wait for the green check, and open the Railway domain. Sign in as `admin` with the generated `LD_SUPERUSER_PASSWORD`, which is on the service's Variables tab.

**The admin account is made once.** On the first boot linkding creates `LD_SUPERUSER_NAME` with `LD_SUPERUSER_PASSWORD`. After that the variables are not read again for the password: change it in linkding (Settings > General > Change password). The first boot refuses to start with an empty name or a password under 12 characters, and shows a page saying so, so a fresh install never ends up with an account nobody can sign in to.

**No public sign-up.** linkding has no registration page. Add more users in the admin panel at `/admin` (Users > Add user); each user gets their own bookmarks. Sharing is off until a user turns it on in their settings, and public sharing (an anonymous page and feed of shared bookmarks) is a separate switch, also off.

**Browser extension and apps.** Install the linkding extension for Firefox or Chrome, then create an API token in Settings > Integrations and enter your Railway URL and the token. The same token works for the REST API (`Authorization: Token …`) and the third-party mobile apps.

**Your data lives on the volume at `/etc/linkding/data`:** the SQLite database, uploaded files, favicons and preview images, and the secret key. Redeploys, restarts and upgrades keep them. Back them up with Railway's volume backups, or export your bookmarks as an HTML file in Settings > General.

**Custom domain.** Add it in the service's Networking settings; nothing else to change. Sign-in and forms work on the Railway domain and a custom domain alike.

**Page archiving.** This template uses linkding's standard image, so it does not make HTML snapshots of saved pages: that needs the "plus" image, which runs a headless Chromium for every snapshot and does not fit the 0.5 GB of Railway's Free plan. Uploading a file (a PDF, a saved page) to a bookmark works, and the Internet Archive integration (Settings > General) asks the Wayback Machine to keep a snapshot of every page you save.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| linkding | [two-workspaces/linkding](https://github.com/two-workspaces/linkding) (root: /) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 9090 | Port linkding listens on - leave as is |
| `LD_SUPERUSER_NAME` | admin | Admin username, created on the first boot only |
| `LD_SUPERUSER_PASSWORD` | (secret) | Admin password, generated for you and set on the first boot only - change it later in linkding's Settings |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/etc/linkding/data`

**Category:** Other · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/linkding-server)
