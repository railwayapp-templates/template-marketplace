# Deploy Budibase on Railway

Low-code platform for internal tools, apps, forms and workflows

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/low-code)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/low-code?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=budibase)

[Budibase](https://github.com/Budibase/budibase) is an open-source low-code platform for building internal tools: admin panels, approval flows, forms, portals and dashboards on top of your own data. It connects to PostgreSQL, MySQL, SQL Server, MongoDB, REST APIs, Google Sheets and more, or stores data in its own built-in database, and adds automations, role-based access and AI agents. This template runs Budibase 4.1.0 on Railway as upstream's single image, with data on a volume and the admin account ready on first boot.

This is a community template, not made or supported by the Budibase authors.

Set `BB_ADMIN_USER_EMAIL` to your email address when deploying. The first boot takes a few minutes (it sets up the database, file store, cache and AI proxy inside the container); when the deploy turns green, open the Railway domain and sign in with that email and the generated `BB_ADMIN_USER_PASSWORD` from the service's Variables tab.

**Why the admin is created for you:** a fresh Budibase asks whoever opens it first to create the admin account. On a public address that could be a stranger, so this template creates the admin from your variables instead. If you change either variable later, Budibase adds or keeps an admin with that email on the next start; it never deletes accounts.

**Memory:** Budibase 4 runs its app, worker, database, file store, cache and AI proxy in one container and uses about 3.5 GB of memory at rest, more while apps and automations run. It needs a plan that allows at least 4 GB for one service (Hobby or above), and that memory is most of what this template costs to run. With less, the service shows a "Budibase needs more memory" page instead of crashing; raise the limit and redeploy.

**Your data:** apps, tables, users, uploaded files and the generated secrets all live on the volume at `/data`, so redeploys and upgrades keep them. Back up with Budibase's own app export, or a Railway volume backup.

**The built-in database:** CouchDB's HTTP API is reachable under `/db/` on your domain, as in upstream's image. It is protected by the user `admin` and the generated `COUCHDB_PASSWORD`. The image's default password (`admin`) is never used here.

**Email, single sign-on, AI:** set these up in the Budibase portal under Settings (SMTP, OIDC or Google sign-in, and your AI provider keys). Without SMTP, invite people with the invite link Budibase shows instead of by email.

**Custom domain:** add it under the service's Settings > Networking, then set `PLATFORM_URL=https://tools.example.com` and redeploy.

**Upgrades:** the template pins a Budibase release. When this template's repository moves to a newer one, Railway shows an update on your service; apply it when you are ready.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Budibase | [two-workspaces/budibase](https://github.com/two-workspaces/budibase) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Port the Railway domain and healthcheck use. Leave it at 80. |
| `PLATFORM_URL` | - | Public address, used in email links and single sign-on callbacks. Set it to your custom domain when you add one. |
| `COUCHDB_PASSWORD` | (secret) | Generated password of CouchDB's admin user (admin). CouchDB answers under /db/ on your domain, so keep it secret. |
| `BB_ADMIN_USER_EMAIL` | admin@example.com | Email of the admin account, created on the first boot. Change it to yours before deploying. |
| `BB_ADMIN_USER_PASSWORD` | (secret) | Generated password for the admin account; copy it from here to sign in. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/low-code)
