# Deploy Overleaf on Railway

Overleaf Community Edition: collaborative LaTeX editor, admin set at boot.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/overleaf-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/overleaf-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=overleaf)

[Overleaf](https://github.com/overleaf/overleaf) is the open-source collaborative LaTeX editor: write papers, theses, reports and books in the browser, with real-time co-editing, a live PDF preview, project history and a rich text mode. This template runs Overleaf Community Edition (the official image, pinned) with its own MongoDB and Redis, a TeX Live that compiles most documents out of the box, and an administrator account created for you on the first boot.

- **Yours from the first second.** The first administrator is created from `OVERLEAF_ADMIN_EMAIL` and the generated `OVERLEAF_ADMIN_PASSWORD` before the web server starts. The `/launchpad` page, where the first visitor of a fresh Overleaf could make themselves administrator, is closed. There is no public sign-up: the administrator adds users.
- **Three services.** Overleaf (its web, real-time, compile and history services and nginx, in one container), MongoDB as a single-node replica set, and Redis. Projects, uploaded files and history are kept on Railway volumes, so they survive redeploys and upgrades.
- **LaTeX packages included.** Upstream's image ships TeX Live's basic scheme only. This template adds the recommended and extra LaTeX collections, fonts, maths and science, TikZ/PGF pictures, and BibLaTeX with Biber. Set `TEXLIVE_PACKAGES=scheme-full` for everything.
- **A clear page instead of a crash loop.** If a secret or the admin login is missing, the volume isn't attached, or the service has less than 1.5 GB of memory, the service shows a page that says what to fix and starts nothing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MongoDB | [two-workspaces/overleaf](https://github.com/two-workspaces/overleaf) (root: /mongodb) | Database |
| Redis | `redis:8.12.0-alpine` | Database |
| Overleaf | [two-workspaces/overleaf](https://github.com/two-workspaces/overleaf) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MONGO_REPLICA_SET` | MongoDB | overleaf | Replica set name (Overleaf needs a replica set) |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | Generated MongoDB root password, set on first boot; do not change it afterwards |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | MongoDB root user, created on first boot |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password |
| `PORT` | Overleaf | 80 | Port of Overleaf's nginx inside the container; leave it at 80. |
| `REDIS_HOST` | Overleaf | - | Redis host for Overleaf's background services; leave as is. |
| `REDIS_PORT` | Overleaf | 6379 | Redis port; leave as is. |
| `TEXLIVE_PACKAGES` | Overleaf | collection-latexrecommended collection-latexextra collection-fontsrecommended collection-mathscience collection-pictures collection-bibtexextra | TeX Live packages added at build. scheme-full adds everything (~4 GB, slower builds); none keeps the basic scheme. |
| `OVERLEAF_APP_NAME` | Overleaf | Overleaf | Name shown in the navigation bar and emails. |
| `OVERLEAF_SITE_URL` | Overleaf | - | Public address of the site. On a custom domain, set it to https://your.domain. |
| `OVERLEAF_MONGO_URL` | Overleaf | - | MongoDB connection, wired to the bundled MongoDB; leave as is. |
| `OVERLEAF_REDIS_HOST` | Overleaf | - | Redis host, wired to the bundled Redis; leave as is. |
| `OVERLEAF_REDIS_PASS` | Overleaf | - | Redis password, wired to the bundled Redis; leave as is. |
| `OVERLEAF_REDIS_PORT` | Overleaf | 6379 | Redis port; leave as is. |
| `OVERLEAF_ADMIN_EMAIL` | Overleaf | admin@example.com | Email (login) of the first administrator, created on the first boot. Also shown to users as the contact address. |
| `OVERLEAF_ADMIN_PASSWORD` | Overleaf | (secret) | Password of the first administrator (12+ characters), set on the first boot only: change it in Overleaf afterwards. |
| `OVERLEAF_SESSION_SECRET` | Overleaf | (secret) | Signs login sessions. Generated; changing it signs everyone out. |
| `OVERLEAF_INVITE_TOKEN_SECRET` | Overleaf | (secret) | Signs project invitations. Generated; changing it voids pending invites. |

## Configuration

- **Volume:** `/data/db`
- **Start command:** `/bin/sh -c "chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes"`
- **Volume:** `/data`
- **Healthcheck:** `/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/overleaf`

**Category:** Other · **Languages:** Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/overleaf-server)
