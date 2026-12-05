# Deploy Apache Guacamole on Railway

Remote desktop in a browser: RDP and VNC. guacd + Postgres, no client

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/guacamole)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/guacamole?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=guacamole)

[Apache Guacamole](https://github.com/apache/guacamole-client) is a clientless remote desktop gateway: it puts your RDP, VNC, SSH and Telnet machines in a browser tab, with nothing to install on the computer you connect from. This template runs it on Railway as its three parts, the Guacamole web app, the guacd proxy that speaks the remote protocols, and PostgreSQL for users and connections, with the admin login set from variables.

This is a community template, not made or supported by the Apache Software Foundation.

A Guacamole set up by the book needs its database schema loaded by hand, and then ships with the well-known login `guacadmin` / `guacadmin` until someone changes it. This template does both before the app goes online: on the first boot it creates the schema and renames that account to `ADMIN_USERNAME` with the generated `ADMIN_PASSWORD`.

It also:

- serves Guacamole at the root of your domain instead of `/guacamole/`
- reads the real client address from Railway's proxy, so Guacamole's ban on repeated failed logins blocks the attacker, not everyone behind the proxy
- connects the three services over Railway's private network; only the web app is public

**Log in:** open the Guacamole service's domain and sign in with `ADMIN_USERNAME` and the `ADMIN_PASSWORD` from its Variables tab. Then go to **Settings > Connections > New Connection** and add a machine.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Guacamole | `ghcr.io/two-workspaces/guacamole:ac49e95` | Web service |
| guacd | `guacamole/guacd:1.6.0` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Guacamole | 8080 | Tomcat's port. Do not change |
| `GUACD_PORT` | Guacamole | 4822 | guacd's port. Do not change |
| `ADMIN_PASSWORD` | Guacamole | (secret) | Password for that login, set on the first boot only. Change it later in Guacamole's settings |
| `ADMIN_USERNAME` | Guacamole | (secret) | Admin login, created on the first boot (replaces the default guacadmin account) |
| `GUACD_HOSTNAME` | Guacamole | - | The guacd service on the private network. Do not change |
| `WEBAPP_CONTEXT` | Guacamole | ROOT | Serves Guacamole at / instead of /guacamole/. Do not change |
| `POSTGRESQL_PORT` | Guacamole | 5432 | Database port. Do not change |
| `POSTGRESQL_DATABASE` | Guacamole | - | Database name. Do not change |
| `POSTGRESQL_HOSTNAME` | Guacamole | - | Database host. Do not change |
| `POSTGRESQL_PASSWORD` | Guacamole | (secret) | Database password. Do not change |
| `POSTGRESQL_USERNAME` | Guacamole | (secret) | Database user. Do not change |
| `REMOTE_IP_VALVE_ENABLED` | Guacamole | true | Reads the client address from Railway's proxy, so failed-login bans hit the right IP |
| `REMOTE_IP_VALVE_INTERNAL_PROXIES` | Guacamole | .* | Trust Railway's proxy for that header. Do not change |
| `REMOTE_IP_VALVE_REMOTE_IP_HEADER` | Guacamole | x-real-ip | Header Railway puts the client address in. Do not change |
| `POSTGRES_DB` | Postgres | guacamole | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/opt/guacamole/sbin/guacd -f -b :: -L info`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/guacamole)
