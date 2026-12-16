# Deploy URL Shortener | YOURLS on Railway

Self-hosted short links, custom aliases, click analytics and a private API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/url-shortener)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/url-shortener?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=url-shortener)

[YOURLS](https://github.com/YOURLS/YOURLS) is a self-hosted URL shortener written in PHP. Choose custom keywords, see click counts and referrers, and create short links from your own apps. This template runs YOURLS 1.10.6 with Apache and a private MariaDB database.

Open the Railway domain to reach `/admin/`. Sign in with `YOURLS_USER` (initially `admin`) and the generated `YOURLS_PASS` on the Variables tab. The installer runs before Apache starts. There's no public sign-up or setup step.

The variables define the login on every deployment. To rotate credentials, change the password and `YOURLS_COOKIEKEY` together, then redeploy. This invalidates existing cookies and API signatures. Use a generated password of at least 12 characters.

Connect your own short domain in Networking. Set `YOURLS_SITE` to its HTTPS address without a trailing slash. Keep the old domain connected while its links are in use. Short links use permanent redirects, which browsers may cache.

The admin area, statistics and API require authentication. Anyone with a short link can follow it. Click logs can include IP addresses, referrers and browser details. To disable detailed logging, add `YOURLS_NOSTATS=true`. The upstream installer adds three example links. You can remove them from the dashboard.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| YOURLS | [two-workspaces/yourls](https://github.com/two-workspaces/yourls) | Web service |
| MariaDB | `mariadb:11.4.14` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | YOURLS | 8080 | Web port. Keep this in sync with the public domain. |
| `YOURLS_PASS` | YOURLS | - | Generated login password. Rotate this and the cookie key together. |
| `YOURLS_SITE` | YOURLS | - | Public origin for short links, with HTTPS and no trailing slash. |
| `YOURLS_USER` | YOURLS | (secret) | Sign in at /admin/ with this username. |
| `YOURLS_DB_HOST` | YOURLS | - | Private MariaDB host. |
| `YOURLS_DB_NAME` | YOURLS | - | Database name. |
| `YOURLS_DB_PASS` | YOURLS | - | MariaDB password. |
| `YOURLS_DB_USER` | YOURLS | (secret) | MariaDB user. |
| `YOURLS_COOKIEKEY` | YOURLS | - | Secret used for sessions and API signatures. Rotating invalidates both. |
| `MARIADB_USER` | MariaDB | (secret) | Application database user. |
| `MARIADB_DATABASE` | MariaDB | yourls | Initial database name. |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Generated application database password. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Generated database administrator password. |

## Configuration

- **Healthcheck:** `/health.txt`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/user/plugins`
- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=64M --max-connections=30 --key-buffer-size=8M --performance-schema=OFF`
- **Volume:** `/var/lib/mysql`

**Category:** Other · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/url-shortener)
