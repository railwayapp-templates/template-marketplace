# Deploy WeKan on Railway

WeKan open-source kanban boards, a Trello alternative, with MongoDB

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wekan-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/wekan-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=wekan)

[WeKan](https://github.com/wekan/wekan) is an open-source kanban board, a self-hosted alternative to Trello. You organise work in boards with swimlanes, lists and cards, and give cards members, labels, due dates, checklists, attachments, comments and time spent; boards can be private, shared with a team or public, and you can import from Trello, CSV or another WeKan. This template runs WeKan 13.50 on Railway with MongoDB, with your administrator ready on the first boot and registration closed.

This is a community template, not made or supported by the WeKan authors.

Before deploying, set `ADMIN_EMAIL` to your email (and `ADMIN_USERNAME` if you want a different one than `admin`). Deploy, wait for the green check (the first boot takes a minute or two), open the Railway domain and sign in with `ADMIN_USERNAME` and the password in the WeKan service's `ADMIN_PASSWORD` variable (generated for you). Change the password under your profile afterwards.

**Why the administrator is created for you:** a fresh WeKan server lets anyone register, and the first account becomes the administrator. On a public address that could be a stranger, so on the first boot this template creates your administrator while WeKan listens on localhost only, before the public port opens.

**Who can sign up:** self-registration is closed on the server, not just hidden: WeKan then only accepts a sign-up with an invitation code. Add people from the **Admin Panel > People**, or invite them by email from the Admin Panel's registration settings (needs `MAIL_URL`). Set `ALLOW_SIGNUP=true` to let anyone with the address register. The variable is applied on every boot, so it wins over the Admin Panel switch after a redeploy.

**Your data:** boards, cards, comments and users are in the MongoDB service, on its volume; attachments and avatars are on the WeKan service's volume at `/data`. Redeploys and upgrades keep both.

**Custom domain:** add it under the WeKan service's Settings > Networking, then set `ROOT_URL=https://boards.example.com` and redeploy.

**Email (optional):** invitations, password resets and due-date notifications need SMTP in `MAIL_URL`, for example `smtps://user:password@smtp.example.com:465`, and a sender in `MAIL_FROM`. Railway allows outbound SMTP on the Pro plan only. Without it, an administrator can still add people and set their passwords in the Admin Panel.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| WeKan | [two-workspaces/wekan](https://github.com/two-workspaces/wekan) | Web service |
| MongoDB | `mongo:8.0.38` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | WeKan | 8080 | Port WeKan listens on; the Railway domain points here. Leave it at 8080. |
| `MAIL_URL` | WeKan | - | Optional: SMTP server for invitations, password resets and notifications, for example smtps://user:password@smtp.example.com:465. Railway allows outbound SMTP on the Pro plan only. |
| `ROOT_URL` | WeKan | - | Address people open WeKan at, used in links and emails. Set it to your custom domain when you add one. |
| `MAIL_FROM` | WeKan | - | Optional: sender of WeKan's emails, for example WeKan <wekan@example.com>. |
| `MONGO_URL` | WeKan | - | MongoDB over the private network; leave as is. |
| `ADMIN_EMAIL` | WeKan | admin@example.com | Email of the administrator, set on the first boot. Change it to yours before deploying. |
| `ALLOW_SIGNUP` | WeKan | false | true lets anyone with the address register. Leave it false and invite people from the Admin Panel (people) or add them there. |
| `ADMIN_PASSWORD` | WeKan | (secret) | Password of the administrator, set on the first boot (at least 12 characters). Generated; read it here to sign in, then change it in your profile. |
| `ADMIN_USERNAME` | WeKan | (secret) | Username of the administrator, created on the first boot. You sign in with it. |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | Generated MongoDB root password, set on first boot |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | MongoDB root user, created on first boot |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `docker-entrypoint.sh mongod --bind_ip_all --ipv6 --wiredTigerCacheSizeGB 0.25`
- **Volume:** `/data/db`

**Category:** Other · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/wekan-server)
