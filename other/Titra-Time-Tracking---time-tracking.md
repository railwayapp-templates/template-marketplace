# Deploy Titra Time Tracking on Railway

Time tracker for freelancers and teams: projects, timesheets, reports

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/time-tracking)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/time-tracking?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=titra)

[Titra](https://github.com/kromitgmbh/titra) is open-source time tracking for freelancers and small teams. You track time against projects and tasks with a timer or by hand, see it per day, week or month, share projects with your team, and export timesheets and reports for invoicing (CSV, Excel, or straight into tools like Zammad, Wekan and GitLab). It is a self-hosted alternative to Toggl, Harvest and Clockify. This template runs Titra 1.2.1 on Railway with MongoDB, with the administrator ready on the first boot.

This is a community template, not made or supported by the Titra authors.

Before deploying, set `ADMIN_EMAIL` to your email. Deploy, wait for the green check, open the Railway domain and sign in with that email and the password in the Titra service's `ADMIN_PASSWORD` variable (generated for you). Change the password under your profile afterwards.

**Why the administrator is created for you:** a fresh Titra server lets anyone register, and the first account becomes the administrator. On a public address that could be a stranger, so on the first boot this template creates your administrator account while Titra listens on localhost only, before the public port opens.

**Who can sign up:** self sign-up is closed on the server, not just hidden: add your team under **Administration > Users**. Set `ALLOW_SIGNUP=true` if you want anyone with the address to create an account. Anonymous logins stay off unless you switch them on under Administration > Settings.

**Your data:** projects, tasks, time entries and users are all in the MongoDB service, on its volume. Redeploys and upgrades keep them.

**Custom domain:** add it under the Titra service's Settings > Networking, then set `ROOT_URL=https://time.example.com` and redeploy.

**Email (optional):** password resets and notifications need SMTP in `MAIL_URL`, for example `smtps://user:password@smtp.example.com:465`. Railway allows outbound SMTP on the Pro plan only. Without it, an administrator can still set anyone's password under Administration > Users.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MongoDB | `mongo:8.0.38` | Database |
| Titra | [two-workspaces/titra](https://github.com/two-workspaces/titra) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | Generated MongoDB root password, set on first boot |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | MongoDB root user, created on first boot |
| `PORT` | Titra | 3000 | Port Titra listens on; the Railway domain points here. Leave it at 3000. |
| `MAIL_URL` | Titra | - | Optional: SMTP server for password-reset and notification emails, for example smtps://user:password@smtp.example.com:465. Railway allows outbound SMTP on the Pro plan only. |
| `ROOT_URL` | Titra | - | Address people open Titra at, used in links and emails. Set it to your custom domain when you add one. |
| `MONGO_URL` | Titra | - | MongoDB over the private network; leave as is. |
| `ADMIN_NAME` | Titra | Admin | Display name of the administrator, used on the first boot. |
| `ADMIN_EMAIL` | Titra | admin@example.com | Email of the administrator, created on the first boot. Change it to yours before deploying: you sign in with it. |
| `ALLOW_SIGNUP` | Titra | false | true lets anyone with the address create an account. Leave it false and add people under Administration > Users. |
| `ADMIN_PASSWORD` | Titra | (secret) | Password of the administrator, set on the first boot (at least 12 characters). Generated; read it here to sign in, then change it in your profile. |

## Configuration

- **Start command:** `docker-entrypoint.sh mongod --bind_ip_all --ipv6 --wiredTigerCacheSizeGB 0.25`
- **Volume:** `/data/db`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/time-tracking)
