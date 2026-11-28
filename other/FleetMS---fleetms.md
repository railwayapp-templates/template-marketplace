# Deploy FleetMS on Railway

Fleet maintenance: work orders, inspections and parts. Your own login.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fleetms)

## About

FleetMS is open-source fleet maintenance: work orders, inspections, fuel and parts. You set the admin login on the deploy form, sign-up is invite-only, and every email field is explained.

![FleetMS fleet maintenance on Railway](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@742d7460fa12ba93191b51f4ad610c7817f3c9df/fleetms/banner.png)

You get FleetMS with private Postgres, a volume for files and per-deploy secrets. Sign in at your FleetMS URL with the email and password you typed, then create your organization. Add your team by username, or by email once it's set up.

FleetMS uses about 650 MB of memory, so it needs a Trial or paid plan; the Free plan's 0.5 GB is too small.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| fleetms | [mikedepo/fleetms](https://github.com/mikedepo/fleetms) (branch: railway-deploy) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `PORT` | fleetms | 4000 | Port FleetMS listens on; the public domain points at it. |
| `SMTP_SSL` | fleetms | false | Email: false for port 587 (STARTTLS), true for port 465 (TLS from the start). |
| `ECTO_IPV6` | fleetms | true | Reach Postgres over Railway's private network (IPv6). |
| `POOL_SIZE` | fleetms | 10 | Database connections FleetMS keeps open. |
| `SMTP_PORT` | fleetms | 587 | Email: 587 (STARTTLS) works with most providers. For 465, set SMTP_SSL to true. |
| `EMAIL_FROM` | fleetms | - | Email: the "from" address, e.g. you@gmail.com. With Gmail, use your own Gmail address; with SendGrid, Brevo or Resend, an address or domain they have verified. |
| `SMTP_RELAY` | fleetms | - | Email: your SMTP server, e.g. smtp.gmail.com, smtp-relay.brevo.com, smtp.sendgrid.net or smtp.resend.com. Email over SMTP needs a Railway Pro plan; Free, Trial and Hobby block it. Leave empty to skip email: you can still create your organization and add team members with a username and password, but email invitations, password resets and reminder digests won't be sent. |
| `ADMIN_EMAIL` | fleetms | - | Your email address. It becomes your FleetMS admin login: sign in with it at your FleetMS URL. |
| `SMTP_PASSWORD` | fleetms | (secret) | Email: SMTP password. Gmail: turn on 2-Step Verification, create an app password at myaccount.google.com/apppasswords and paste its 16 characters without spaces (not your normal Gmail password). SendGrid, Brevo, Resend: your SMTP or API key. |
| `SMTP_USERNAME` | fleetms | (secret) | Email: SMTP username. Gmail: your full Gmail address. SendGrid: apikey. Resend: resend. Brevo: the login shown on its SMTP page. |
| `ADMIN_PASSWORD` | fleetms | (secret) | Choose your FleetMS admin password: at least 8 characters. Used once, to create your account on the first start. |
| `EMAIL_FROM_NAME` | fleetms | FleetMS | Email: the sender name people see. |
| `SECRET_KEY_BASE` | fleetms | (secret) | Signs and encrypts cookies. Generated per deploy. |
| `USER_REGISTRATION` | fleetms | false | Public sign-up when FleetMS first starts. Keep false for invite-only: you add your team yourself. You can turn sign-up on later in FleetMS under Admin, Feature flags. |
| `TOKEN_SIGNING_SECRET` | fleetms | (secret) | Signs sign-in tokens. Generated per deploy. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Elixir, Dart, JavaScript, Svelte, Bru, CSS, HTML, Dockerfile, Shell, Batchfile

[View on Railway →](https://railway.com/deploy/fleetms)
