# Deploy Passbolt CE | (Just Updated) Open Source Team Password Manager, Admin Setup Link Generated on Railway

Passbolt CE open source password manager, admin setup link, data kept

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/passbolt-ce-or-just-updated-open-source-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the database password and a setup secret are generated, the server key, JWT keys and database sit on volumes, and the first administrator's setup link is derived from the generated secret so a deploying agent can compute it without reading logs. Passbolt CE is the open-source, self-hosted team password manager: every secret is encrypted in the browser with OpenPGP, so the server stores only ciphertext.

This template runs two services: **passbolt** (the upstream non-root Passbolt CE 5.18.0 image through a thin wrapper, with a volume at `/data` holding the server GPG key, the JWT keypair and avatars) and **mariadb** (MariaDB 11.8 on a volume at `/var/lib/mysql`, reached over the private network). Both survive redeploys, so the server key, every user and every stored secret persist. A first deploy runs the database migrations and generates the keys, which takes a few minutes before the healthcheck turns green.

**What the wrapper fixes.** Upstream keeps the server GPG key and JWT keys inside the container filesystem, so a Railway redeploy without a volume there would regenerate them and lock every user out of their stored secrets. The wrapper symlinks those paths into the `/data` volume. It also creates the first administrator at first boot from variables, with a setup link that is the same on every boot, instead of a console command someone has to run in a shell.

**Using it.** Open the setup link, install the Passbolt browser extension and finish the setup there: generating a user's OpenPGP key happens in the browser, so no script can complete that last step for you. Everything before it is automatic and checked by the snippet below. The administrator's address is the placeholder `admin@example.com`; to use your own, add an `ADMIN_EMAIL` variable on the `passbolt` service before the first deploy. Outgoing email is not configured; Passbolt needs it to invite more users, so add the upstream `EMAIL_TRANSPORT_DEFAULT_*` variables described in the Passbolt documentation.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `passbolt` service)
- Private URL: `http://passbolt.railway.internal:8080`
- Credentials: the variable `PASSBOLT_SETUP_SECRET` on the `passbolt` service. It is not a login: it derives the administrator's setup link (the user id and token are the first 32 hex digits of sha256 of `SECRET:uid` and `SECRET:token`, shaped as UUIDs, as the snippet computes). The Passbolt user's own key and passphrase are created in the browser during setup.
- Auth: every Passbolt API call needs a signed-in session or a JWT issued after setup; there is no static API key. A write with no credential answers 403 and one with a wrong bearer token answers 401. Public sign-up is closed: registering a user answers 403.
- Health: `GET /healthcheck/status` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| passbolt | `ghcr.io/bon5co/passbolt-railway:5.18.0@sha256:ac0aff94b494484c2f1dd7a8e1b1096d0c4e020672931ce9aafce1bf49571f3b` | Web service |
| mariadb | `mariadb:11.8@sha256:6422478cb8e159f080fb1d8ccf65101e26fe51385787fde7d16c3b165a331f15` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PASSBOLT_SETUP_SECRET` | passbolt | (secret) |
| `DATASOURCES_DEFAULT_PASSWORD` | passbolt | (secret) |
| `MARIADB_PASSWORD` | mariadb | (secret) |
| `MARIADB_ROOT_PASSWORD` | mariadb | (secret) |

## Configuration

- **Healthcheck:** `/healthcheck/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then B=$((M / 2 / 1048576)); [ "$B" -lt 128 ] && B=128; else B=512; fi; export MARIADB_DATABASE=passbolt MARIADB_USER=passbolt; echo "[railway] uid=$(id -u) innodbBufferPoolMB=$B owner=$(stat -c %u:%g /var/lib/mysql)"; exec docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=${B}M --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/passbolt-ce-or-just-updated-open-source-)
