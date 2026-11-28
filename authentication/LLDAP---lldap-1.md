# Deploy LLDAP on Railway

Lightweight LDAP server with web UI for user management

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lldap-1)

## About

LLDAP is a lightweight LDAP server for user management, with a web UI: create users and groups, set passwords, and give your self-hosted apps (Nextcloud, Gitea, Jellyfin, Authelia, and anything else that speaks LDAP) a single source of truth for authentication. One-click deploy creates a single LLDAP service with a persistent volume and no companion database: users, groups, and settings live in SQLite on the volume. After deploy, open the public URL and log in as `admin` with the generated password shown on the deploy form — there is no setup wizard and no email step.

Hosting LLDAP on Railway keeps your user directory on your own volume instead of a SaaS. The deployment is a single always-on Rust service: the wrapper maps Railway's injected `PORT` onto LLDAP's HTTP port on every boot (upstream ignores generic `PORT`), the upstream entrypoint seeds the admin account from the generated deploy-form password, and the SQLite database lives on the volume. The deploy form has three generated fields and nothing to type.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| lldap | [INAPP-Mobile/lldap](https://github.com/INAPP-Mobile/lldap) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `LLDAP_JWT_SECRET` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Authentication · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/lldap-1)
