# Deploy Logto on Railway

Auth0 alternative: OIDC sign-in, SSO, MFA and roles for your apps, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/logto-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/logto-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=logto-server)

[Logto](https://github.com/logto-io/logto) is an open-source identity platform, an alternative to Auth0: sign-in and sign-up pages, OIDC and OAuth 2.1 for your apps, social and enterprise SSO, multi-factor sign-in, organizations, and roles for your APIs. This template runs the official Logto 1.47.0 image with its own Postgres, creates your administrator before anyone can reach the Admin Console, and keeps sign-up closed until you open it.

**Two addresses.** Logto serves your apps and its Admin Console on separate host names, so the template has two Logto services built from the same image. **Logto** is the address your apps use for sign-in and the Management API (`ENDPOINT`). **Console** is where you manage everything (`ADMIN_ENDPOINT`). Both share one Postgres.

**Sign in.** Wait for the first deploy, open the **Console** service's domain and sign in with `ADMIN_USERNAME` and `ADMIN_PASSWORD` from that service's **Variables** tab. Nobody else can create a Console account: the administrator exists before the Console answers, and Logto allows no further sign-ups there. Change the password in the Console under your profile. If you forget it, set a new `ADMIN_PASSWORD` in Railway: the Console applies it at the next start and also lifts a lock-out from failed sign-ins.

**Connect an app.** In the Console, **Applications** > **Create application**, pick your framework and follow the guide. The Logto endpoint the guides ask for is the **Logto** service's domain, not the Console's.

**Let people sign up.** Upstream Logto lets anyone register in your tenant from the start. This template switches that off on the first boot, so only users you create or invite exist until you decide otherwise. Turn sign-up on under **Sign-in experience** > **Sign-up and sign-in** when your app needs it.

**Email and SMS.** Verification codes, password resets and invitations need a connector (**Connectors** in the Console). Railway opens outbound SMTP on the Pro plan and above only; on any plan, an HTTP-based email connector (SendGrid, Mailgun, AWS SES, Postmark and others) or an SMS connector works.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:18.7-alpine` | Database |
| Logto | [two-workspaces/logto-server](https://github.com/two-workspaces/logto-server) | Web service |
| Console | [two-workspaces/logto-server](https://github.com/two-workspaces/logto-server) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | logto | Database name; leave as is. |
| `DATABASE_URL` | Postgres | - | Connection URL on the private network; leave as is. |
| `POSTGRES_USER` | Postgres | (secret) | Database user; leave as is. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. Set when the volume is empty; changing it here later doesn't change the database. |
| `PORT` | Logto | 3001 | Port Logto listens on; leave it at 3001. |
| `DB_URL` | Logto | - | Connection to the bundled Postgres; leave as is. |
| `ENDPOINT` | Logto | - | Address your apps use for sign-in. Set it to https://your-domain when you add a custom domain to this service. |
| `LOGTO_ROLE` | Logto | core | This service serves your apps' sign-in (OIDC/OAuth) and the Management API; leave as is. |
| `ADMIN_ENDPOINT` | Logto | - | Address of the Admin Console, taken from the Console service; leave as is. |
| `SECRET_VAULT_KEK` | Logto | (secret) | Generated key that encrypts the tokens Logto keeps for social and SSO sign-ins. Keep it: a new value makes the stored ones unreadable. |
| `PORT` | Console | 3001 | Port Logto listens on; leave it at 3001. |
| `DB_URL` | Console | - | Connection to the bundled Postgres; leave as is. |
| `ENDPOINT` | Console | - | Address your apps use for sign-in, taken from the Logto service; leave as is. |
| `LOGTO_ROLE` | Console | console | This service serves the Admin Console; leave as is. |
| `ADMIN_ENDPOINT` | Console | - | Address of the Admin Console. Set it to https://your-domain when you add a custom domain to this service. |
| `ADMIN_PASSWORD` | Console | (secret) | Password of the Console administrator. Change it here later to reset a forgotten one. |
| `ADMIN_USERNAME` | Console | (secret) | Username of the Console administrator, created on the first boot. |
| `SECRET_VAULT_KEK` | Console | (secret) | Same key as the Logto service; leave as is. |

## Configuration

- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c max_wal_size=256MB'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/oidc/.well-known/openid-configuration`
- **Networking:** Public domain with automatic HTTPS

**Category:** Authentication · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/logto-server)
