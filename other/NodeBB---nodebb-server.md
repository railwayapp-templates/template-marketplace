# Deploy NodeBB on Railway

Community forum with live updates, chat and plugins, on Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nodebb-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nodebb-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=nodebb-server)

[NodeBB](https://github.com/NodeBB/NodeBB) is forum software for communities: categories and topics that update while you read, chat, notifications, groups, reputation, search and a large choice of plugins and themes. This template runs the official NodeBB 4.17.1 image with its own Postgres, creates your administrator before the forum can be reached, and keeps uploads and plugins across redeploys.

**Sign in.** Wait for the first deploy (about two minutes), open the NodeBB service's domain, press **Login** and use `NODEBB_ADMIN_USERNAME` with the generated `NODEBB_ADMIN_PASSWORD` from the service's **Variables** tab. The admin panel is at `/admin`. Set `NODEBB_ADMIN_USERNAME` to a name of your own when you deploy: five wrong passwords lock an account for an hour, so anyone who knows its name can keep its owner from signing in, and `admin` is easy to guess. No one else can claim the forum: NodeBB's web installer is never shown.

**Forgotten password.** Change `NODEBB_ADMIN_PASSWORD` and deploy. That account gets the new password, its lock is removed, and it is signed out everywhere.

**Who can join.** Sign-up is closed at first. Open it in the admin panel under **Settings > Users > Registration Type** (everyone, with your approval, or by invitation), or create accounts yourself under **Manage > Users**. The first posts of new members wait for you in **Manage > Post Queue**; that is NodeBB's own default against spam, and you can switch it off under **Settings > Posts**. Visitors can read the forum without an account; change that per category under **Manage > Privileges**.

**E-mail.** Password resets, invitations and digests need it. Railway opens outbound SMTP on the Pro plan and above only; there, fill in **Settings > Email**. On any plan, install a plugin that sends over HTTPS instead, such as `nodebb-plugin-emailer-sendgrid` or `nodebb-plugin-emailer-mailgun`.

**Plugins and themes.** Install and activate them in the admin panel under **Extend > Plugins**; NodeBB may ask for your password again first. Then press **Rebuild & Restart** on the dashboard. The forum shows "The forum is being updated" for 20 to 60 seconds and comes back with the plugin, which stays installed across redeploys and upgrades. If a plugin keeps NodeBB from starting, set `NODEBB_DISABLE_PLUGINS` to its name (or to `all`) and deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:18.7-alpine` | Database |
| NodeBB | [two-workspaces/nodebb-server](https://github.com/two-workspaces/nodebb-server) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | nodebb | Database created on the first boot. |
| `DATABASE_URL` | Postgres | - | Connection string on the private network. |
| `POSTGRES_USER` | Postgres | (secret) | Private database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |
| `PORT` | NodeBB | 4567 | Port NodeBB listens on; leave it at 4567. |
| `NODEBB_URL` | NodeBB | - | Public address of the forum. Change it when you add a custom domain. |
| `DATABASE_URL` | NodeBB | - | Postgres on the private network; leave as is. |
| `NODEBB_SECRET` | NodeBB | (secret) | Signs every session. Keep it: changing it signs everyone out. |
| `NODEBB_ADMIN_EMAIL` | NodeBB | admin@example.com | Email address of the administrator, used on the first boot. |
| `NODEBB_ADMIN_PASSWORD` | NodeBB | (secret) | Password of the administrator. Changing it here later sets a new one. |
| `NODEBB_ADMIN_USERNAME` | NodeBB | (secret) | Username of the administrator, created on the first boot (2 to 16 characters). |
| `NODEBB_DISABLE_PLUGINS` | NodeBB | - | Plugins to switch off on the next start, if one keeps NodeBB from starting: names, or all. |

## Configuration

- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c max_wal_size=256MB'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/nodebb-server)
