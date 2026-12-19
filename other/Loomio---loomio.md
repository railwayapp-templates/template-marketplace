# Deploy Loomio on Railway

Group discussions, proposals and votes, with a Postgres database

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/loomio)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/loomio?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=loomio)

[Loomio](https://github.com/loomio/loomio) is a place for a group to discuss something and decide it: threads with files, proposals, polls and several kinds of vote, and a record of what was decided and why. This template runs the official Loomio 3.19.1 image with its own Postgres and Redis, creates your administrator account on the first boot, and closes sign-up to strangers.

**Sign in.** Wait for the first deploy (about two minutes), open the Loomio service's domain and sign in with `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD` from the service's **Variables** tab. Set `ADMIN_EMAIL` to your own address when you deploy: both are used once, on the first boot, and Loomio locks an account for some hours after ten wrong passwords, so an address nobody can guess is better than the default `admin@example.com`. Change the password later in Loomio under your settings.

**Who can join.** Only invited people can make an account, and only an administrator can start a new organization. Set `FEATURES_DISABLE_CREATE_USER` or `FEATURES_DISABLE_CREATE_GROUP` to `false` to open either one. Leave sign-up closed until e-mail works, because new people confirm their address by e-mail.

**Letting people in without e-mail.** Loomio normally sends invitations and sign-in codes by e-mail. Without an SMTP server, an administrator does it by hand:

1. Invite the person's address from the group's members page.
2. Open **Admin > Users**, choose the person and press **Sign in as**. Loomio shows a one-time sign-in link.
3. Send them the link yourself. It works once and expires after 24 hours. They type their name and land in the group.
4. They set a password in their settings, and use it from then on.

Nobody but an administrator can do this. Whoever opens the link is signed in as that person, so send it privately. The same steps help someone who forgot their password, so make a second person an administrator (**Admin > Users > Edit > System admin**) in case you forget yours. The template never writes sign-in codes or links to the deploy log.

**E-mail.** For invitations, notifications and password resets set `SMTP_SERVER`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_AUTH` (for example `plain`) and `NOTIFICATIONS_EMAIL_ADDRESS` (the sender); add `SMTP_USE_SSL=1` for port 465. Railway opens outbound SMTP on the Pro plan and above only. Loomio can also receive replies by e-mail through a separate mail server on port 25; Railway doesn't offer that port, so it is left out. People answer on the website.

**What visitors can see.** Groups you make in the app are Secret unless you choose otherwise: strangers can't see that they exist. (Groups made through the API without a privacy setting are Closed.) Anyone with its address can read a Closed group's name and description, and everything public in an Open group. Visitors can't list the groups on your server unless you set `LOOMIO_RESTRICT_EXPLORE_TO_SIGNED_IN_USERS` to `false`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Loomio | [two-workspaces/loomio](https://github.com/two-workspaces/loomio) | Web service |
| Redis | `redis:8.12.2-alpine` | Database |
| Postgres | `postgres:17.12-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Loomio | 8080 | Port Loomio's web server listens on; leave it at 8080. |
| `REDIS_URL` | Loomio | - | The bundled Redis (cache and live updates) on the private network; leave as is. |
| `SITE_NAME` | Loomio | Loomio | Name shown in the app and in e-mails. |
| `ADMIN_EMAIL` | Loomio | admin@example.com | E-mail address the administrator signs in with, used on the first boot only. |
| `DATABASE_URL` | Loomio | - | The bundled Postgres on the private network; leave as is. |
| `ADMIN_PASSWORD` | Loomio | (secret) | The administrator's password, generated at deploy and set on the first boot only. Change it later in Loomio. |
| `CANONICAL_HOST` | Loomio | - | Host name people open, without https://. On a custom domain set your own host name here. |
| `SECRET_KEY_BASE` | Loomio | (secret) | Signs sessions and file links, generated at deploy. Changing it signs everyone out and breaks file links. |
| `FILE_UPLOAD_MAX_MB` | Loomio | 100 | Largest file people can upload, in megabytes. Files are kept on this service's volume. |
| `FEATURES_DISABLE_CREATE_USER` | Loomio | (secret) | true: only invited people can make an account. Set false to let anyone with the address sign up. |
| `FEATURES_DISABLE_CREATE_GROUP` | Loomio | true | true: only administrators can start a new organization. Set false to let every member do it. |
| `LOOMIO_RESTRICT_EXPLORE_TO_SIGNED_IN_USERS` | Loomio | true | true: visitors can't list this server's groups. Set false to let them see the open and closed ones. |
| `REDIS_URL` | Redis | - | Connection URL on the private network. |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated. |
| `POSTGRES_DB` | Postgres | loomio | Database created on the first boot. |
| `DATABASE_URL` | Postgres | - | Connection string on the private network. |
| `POSTGRES_USER` | Postgres | (secret) | Private database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --save "" --appendonly no --maxmemory 128mb --maxmemory-policy allkeys-lru'`
- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c max_wal_size=256MB'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Ruby, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/loomio)
