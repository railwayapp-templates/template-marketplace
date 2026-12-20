# Deploy Ghost + SQLite on Railway

Ghost 6 blog and newsletter platform on SQLite, with a persistent volume.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/9VGb60)

## About

[Ghost](https://ghost.org/) is an open-source publishing platform for blogs, newsletters and paid memberships, and an alternative to Medium, Substack and WordPress. It includes a modern editor, email newsletters, member subscriptions and engagement analytics.

This template deploys the official Ghost Docker image (Ghost 6, Alpine) as a single service, with a SQLite database and all content on one persistent volume at `/var/lib/ghost/content`. There is no separate database to run, which keeps it simple and cheap. Ghost recommends MySQL for production, so use this template for personal, low-traffic or test blogs. Once deployed, open `https://<your-domain>/ghost` to create the owner account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ghost | `ghost:6-alpine` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `url` | - | Public URL of the blog. Change it if you add a custom domain. |
| `PORT` | 2368 | Port Ghost listens on. |
| `mail__from` | - | Sender address for transactional emails, e.g. noreply@yourdomain.com. Optional. |
| `database__debug` | false | Log SQL queries. |
| `mail__transport` | SMTP | Mail transport; leave as SMTP. |
| `database__client` | sqlite3 | Database driver. |
| `mail__options__host` | - | SMTP server host. Optional. |
| `mail__options__port` | - | SMTP server port, e.g. 587. Optional. |
| `mail__options__auth__pass` | - | SMTP password. Optional. |
| `mail__options__auth__user` | (secret) | SMTP username. Optional. |
| `database__useNullAsDefault` | true | Required by Ghost for SQLite. |
| `database__connection__filename` | /var/lib/ghost/content/data/ghost.db | SQLite file on the persistent volume. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/ghost/content`

**Category:** Blogs

[View on Railway →](https://railway.com/deploy/9VGb60)
