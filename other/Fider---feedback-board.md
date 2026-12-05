# Deploy Fider on Railway

Feedback board: collect, vote on and prioritise feature requests

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/feedback-board)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/feedback-board?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=fider)

[Fider](https://github.com/getfider/fider) is an open-source feedback board. Your users post ideas and feature requests, vote on them and comment, and you reply, merge duplicates, tag them and set a status (planned, started, completed, declined) so everyone can see what is coming. It is a self-hosted alternative to Canny, UserVoice and Productboard portals. This template runs Fider 0.41.0 on Railway with Postgres, the board and its administrator ready on the first boot.

This is a community template, not made or supported by the Fider authors.

Before deploying, set `ADMIN_EMAIL` to your email. Deploy, wait for the green check, open the Railway domain and click **Sign in**, then enter that email. Fider signs people in with a code or link sent by email, and until you add an email provider that email is written to the Fider service's **Deploy Logs** instead: open them and copy the six-digit code or the `signin/verify` link from the line starting `railway-mail`.

**Why the board is created for you:** a fresh Fider server shows a sign-up page that makes whoever fills it in first the administrator. On a public address that could be a stranger, so this template creates the board and its administrator from your variables before the server starts, and switches that sign-up page off.

**Email for everyone else:** your users sign in by email too, so a public board needs a real email provider. [Mailgun](https://www.mailgun.com)'s HTTP API works on every Railway plan: set `EMAIL_MAILGUN_API`, `EMAIL_MAILGUN_DOMAIN`, `EMAIL_MAILGUN_REGION` (US or EU) and set `EMAIL_NOREPLY` to an address on that domain. On Railway's Pro plan you can use any SMTP server instead (`EMAIL_SMTP_HOST`, `EMAIL_SMTP_PORT`, `EMAIL_SMTP_USERNAME`, `EMAIL_SMTP_PASSWORD`); Railway blocks outbound SMTP on the other plans. You can also let people sign in with Google, GitHub or any OAuth provider under Site Settings > Authentication.

**Your data:** posts, votes, comments, users and uploaded images are all in the Postgres service, on its volume. Redeploys and upgrades keep them.

**Custom domain:** add it under the Fider service's Settings > Networking, then set `BASE_URL=https://feedback.example.com` and redeploy, so links in emails point to it.

**Private boards:** under Site Settings > Privacy you can make the board private (only invited people can see it) or stop new users from signing up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Fider | [two-workspaces/fider](https://github.com/two-workspaces/fider) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Fider | 3000 | Port Fider listens on; the Railway domain points here. Leave it at 3000. |
| `BASE_URL` | Fider | - | Address people open Fider at, used in links and emails. Set it to your custom domain when you add one. |
| `ADMIN_NAME` | Fider | Admin | Display name of the administrator, used on the first boot. |
| `BOARD_NAME` | Fider | Feedback | Name of your feedback board, set on the first boot. Change it later under Site Settings. |
| `JWT_SECRET` | Fider | (secret) | Signs sign-in sessions. Generated; keep it secret. |
| `ADMIN_EMAIL` | Fider | admin@example.com | Email of the administrator, created on the first boot. Change it to yours before deploying: you sign in with it. |
| `DATABASE_URL` | Fider | - | Postgres over the private network; leave as is. |
| `EMAIL_NOREPLY` | Fider | - | Sender address of Fider's emails. With Mailgun, use an address on your Mailgun domain. |
| `EMAIL_SMTP_HOST` | Fider | - | Optional: SMTP server, used when no Mailgun key is set. Railway allows outbound SMTP on the Pro plan only. |
| `EMAIL_SMTP_PORT` | Fider | 587 | Optional: SMTP port. |
| `EMAIL_MAILGUN_API` | Fider | - | Optional: Mailgun API key. Mailgun's HTTP API works on every Railway plan. Without Mailgun or SMTP, emails (sign-in codes too) are written to the deploy logs. |
| `EMAIL_SMTP_PASSWORD` | Fider | (secret) | Optional: SMTP password. |
| `EMAIL_SMTP_USERNAME` | Fider | (secret) | Optional: SMTP user name. |
| `EMAIL_MAILGUN_DOMAIN` | Fider | - | Optional: the domain you send from in Mailgun, for example mg.example.com. |
| `EMAIL_MAILGUN_REGION` | Fider | US | Optional: US or EU, where your Mailgun account lives. |
| `POSTGRES_DB` | Postgres | fider | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |

## Configuration

- **Healthcheck:** `/_health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Shell, Go, Dockerfile

[View on Railway →](https://railway.com/deploy/feedback-board)
