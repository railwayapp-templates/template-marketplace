# Deploy Wiki.js 2.5 Wiki with Admin Preconfigured (Postgres) on Railway

Markdown and visual wiki on Postgres; admin ready, setup wizard closed.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wikijs-25-wiki-with-admin-preconfigured-)

## About

Wiki.js is a modern open-source wiki with Markdown, visual and HTML editors, page history, fine-grained permissions, built-in search and many login providers. This template runs Wiki.js 2.5 on PostgreSQL 18 with the administrator created for you and the setup wizard already completed, so nobody else can claim your wiki.

Wiki.js 2 starts with a setup wizard on a fresh database, and whoever completes it first becomes the administrator. On a public URL that is a race. This template finishes the wizard in a pre-deploy step on a private port, using the e-mail and generated password from your variables, before the public site serves.

Pages, uploads, users and settings are stored in PostgreSQL, so the Wiki.js service itself is stateless and redeploys without data loss. By default the new wiki is private: guests must sign in. Upstream's default (public read access) is one variable away.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Wiki.js | [baranberkay96/wikijs-railway](https://github.com/baranberkay96/wikijs-railway) (branch: main) (root: /services/wikijs) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL (Wiki.js uses the DB_* parts). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Wiki.js | 3000 | Port Wiki.js listens on. |
| `DB_HOST` | Wiki.js | - | Postgres host on the private network. |
| `DB_NAME` | Wiki.js | - | Postgres database. |
| `DB_PASS` | Wiki.js | - | Postgres password. |
| `DB_PORT` | Wiki.js | 5432 | Postgres port. |
| `DB_TYPE` | Wiki.js | postgres | Database engine. |
| `DB_USER` | Wiki.js | (secret) | Postgres user. |
| `LOG_LEVEL` | Wiki.js | info | Log level (error, warn, info, verbose, debug). |
| `WIKI_SITE_URL` | Wiki.js | - | Public URL stored on the first setup (later: Administration > General). |
| `WIKI_ADMIN_EMAIL` | Wiki.js | admin@example.com | Administrator login e-mail, created on the first deploy. Use your own address. |
| `WIKI_ADMIN_RESET` | Wiki.js | false | true: on the next deploy, set WIKI_ADMIN_PASSWORD on the WIKI_ADMIN_EMAIL account again (then set back to false). |
| `WIKI_GUEST_ACCESS` | Wiki.js | false | true: keep Wiki.js' default public read access for guests. false: sign-in required (set on the first deploy). |
| `WIKI_ADMIN_PASSWORD` | Wiki.js | (secret) | Administrator password (12+ characters), used on the first deploy (and with WIKI_ADMIN_RESET=true). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Tags:** wikijs, wiki, documentation, knowledge-base, markdown · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/wikijs-25-wiki-with-admin-preconfigured-)
