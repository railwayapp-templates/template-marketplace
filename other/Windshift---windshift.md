# Deploy Windshift on Railway

Jira alternative: boards, sprints, service desk, wiki, time tracking

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/windshift)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/windshift?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=windshift)

[Windshift](https://github.com/Windshiftapp/windshift) is a self-hosted, open-source work management platform and Jira alternative. Teams plan work on boards and backlogs, run sprints and milestones, handle customer requests in a service desk with SLAs and a customer portal, write a knowledge base, track time, and manage test cases, all in one app. It can import projects from Jira (connected, or from a CSV export) and Plane. This template runs Windshift 1.0.0-rc1 on Railway with Postgres, with the administrator ready on the first boot.

This is a community template, not made or supported by the Windshift authors.

Before deploying, set `ADMIN_EMAIL` to your email. Deploy, wait for the green check, open the Railway domain and sign in with `admin` (or that email) and the password in the Windshift service's `ADMIN_PASSWORD` variable (generated for you). Change the password under your profile afterwards.

**Why the administrator is created for you:** a fresh Windshift shows a setup page that makes whoever fills it in the administrator, and until then its API doesn't ask for a login. On a public address that could be a stranger, so on the first boot this template runs Windshift's own setup from inside the container, before the public port opens.

**Who can sign in:** there is no public sign-up. Invite your team under **Admin > Users**; they get a link to set their password (with email set up) or you set it for them. Customers reach a service desk only through a portal you create.

**Your data:** work items, boards, pages and users are in the Postgres service; attachments, plugins and prompt overrides are on the Windshift service's volume at `/data`. Redeploys and upgrades keep both. Attachments can go to an S3 bucket instead (`STORAGE_BACKEND=s3` and the `S3_*` variables).

**Custom domain:** add it under the Windshift service's Settings > Networking, then set `BASE_URL=https://work.example.com` and redeploy. Passkeys are tied to the domain in `BASE_URL`, so set it before people register passkeys.

**Email (optional):** invitations, notifications and the service desk's email channel need an SMTP server, set in Windshift under Admin. Railway allows outbound SMTP on the Pro plan only. Without it, an administrator can still set people's passwords.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Windshift | [two-workspaces/windshift](https://github.com/two-workspaces/windshift) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | windshift | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |
| `PORT` | Windshift | 8080 | Port Caddy listens on in front of Windshift; the Railway domain points here. Leave it at 8080. |
| `BASE_URL` | Windshift | - | Address people open Windshift at, used for links, emails, sign-in origins and passkeys. Set it to your custom domain when you add one. |
| `SSO_SECRET` | Windshift | (secret) | Signs sessions and encrypts stored SSO and integration credentials. Generated; keep it the same for the life of the install. |
| `ADMIN_EMAIL` | Windshift | admin@example.com | Email of the administrator, created on the first boot. Change it to yours before deploying. |
| `POSTGRES_DB` | Windshift | - | Postgres database; leave as is. |
| `POSTGRES_HOST` | Windshift | - | Postgres over the private network; leave as is. |
| `POSTGRES_PORT` | Windshift | 5432 | Postgres port; leave as is. |
| `POSTGRES_USER` | Windshift | (secret) | Postgres user; leave as is. |
| `ADMIN_PASSWORD` | Windshift | (secret) | Password of the administrator, set on the first boot (12 to 72 characters). Generated; read it here to sign in, then change it in your profile. |
| `ADMIN_USERNAME` | Windshift | (secret) | Username of the administrator, created on the first boot. You can sign in with it or the email. |
| `POSTGRES_PASSWORD` | Windshift | (secret) | Postgres password; leave as is. |
| `WINDSHIFT_METRICS_TOKEN` | Windshift | (secret) | Bearer token for the Prometheus /metrics endpoint. Generated; without a token the endpoint would be public. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/windshift)
