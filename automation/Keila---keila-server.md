# Deploy Keila on Railway

Keila open-source newsletter tool, a Mailchimp alternative, with Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/keila-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/keila-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=keila)

[Keila](https://github.com/pentacent/keila) is an open-source newsletter tool and Mailchimp alternative: contact lists with custom fields and segments, sign-up forms with double opt-in, a block, Markdown or MJML campaign editor, scheduled sending, open and click tracking, and an API. This template runs the official image, pinned to a release, on its own Postgres, and creates your admin account on the first boot.

- **Yours from the first second.** The admin account is created from `KEILA_USER` and the generated `KEILA_PASSWORD` on the first boot, and sign-up is closed: only you, and the users you add under Admin, can sign in.
- **Two services.** Keila (the web app and its background sending queue) and Postgres, which holds contacts, campaigns and the queue. Images you upload into campaigns and forms sit on a volume, so everything survives redeploys and upgrades.
- **Secrets generated.** The session key, the salt behind public campaign and unsubscribe links, the admin password and the Postgres password are generated at deploy.
- **A clear page instead of a crash loop.** If a variable is malformed, Postgres is unreachable or the service has too little memory, the domain shows a page that says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Keila | [two-workspaces/keila](https://github.com/two-workspaces/keila) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Keila | 4000 | Port Keila listens on; leave it at 4000. |
| `DB_URL` | Keila | - | Postgres connection, wired to the bundled Postgres; leave as is. |
| `URL_HOST` | Keila | - | Domain Keila is opened on, without https://. Links in emails and forms use it. On a custom domain, set it to that domain and redeploy. |
| `URL_PORT` | Keila | 443 | Public port of the domain; leave as is. |
| `KEILA_USER` | Keila | (secret) | Email you sign in with. The admin account is created from it on the first boot only; change the email later in Keila under Account. |
| `URL_SCHEMA` | Keila | https | Railway serves the domain over https; leave as is. |
| `HASHID_SALT` | Keila | - | Salt for the public IDs in campaign, form and unsubscribe links; generated at deploy. Never change it once you have sent mail, or old links break. |
| `KEILA_PASSWORD` | Keila | (secret) | Password of the admin account (10+ characters), generated at deploy and used on the first boot only. Change it later in Keila under Account. |
| `SECRET_KEY_BASE` | Keila | (secret) | Signs sessions and links; generated at deploy. Changing it signs everyone out. |
| `MAILER_SMTP_HOST` | Keila | - | SMTP relay for Keila's own emails (password resets, new-user activation). Empty turns those off; newsletters don't need it. Railway opens outbound SMTP on the Pro plan only. |
| `MAILER_SMTP_PORT` | Keila | 587 | SMTP port. |
| `MAILER_SMTP_USER` | Keila | (secret) | SMTP user (defaults to MAILER_SMTP_FROM_EMAIL). |
| `DISABLE_REGISTRATION` | Keila | true | true keeps sign-up closed, so only the admin and the users the admin creates can sign in. Set false to let anyone register. |
| `MAILER_SMTP_PASSWORD` | Keila | (secret) | SMTP password. |
| `MAILER_SMTP_FROM_EMAIL` | Keila | - | Sender address of Keila's own emails. |
| `POSTGRES_DB` | Postgres | keila | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/auth/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Languages:** Shell, Elixir, Dockerfile

[View on Railway →](https://railway.com/deploy/keila-server)
