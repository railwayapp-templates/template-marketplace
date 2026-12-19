# Deploy Label Studio on Railway

Open-source data labeling for images, text, audio, video and time series

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/label-studio-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/label-studio-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=label-studio-server)

[Label Studio](https://github.com/HumanSignal/label-studio) is an open-source data labeling tool: people draw boxes on images, tag text, transcribe audio, mark up video and time series or compare model answers in the browser, and you export the result to train or check a model. This template runs the Community edition from its official image, pinned to a release, on its own Postgres database, with the owner's account created before the address opens.

- **Closed from the first second.** Upstream lets anyone who finds a new Label Studio sign up. Here the owner's account is created before the app answers its first request, with a password generated at deploy, and sign-up works only through the invitation link you share from the Organization page.
- **Your data stays yours.** Uploaded files are served only to people who are signed in. Usage analytics and error reports to HumanSignal are on by default upstream; both are off here (`COLLECT_ANALYTICS=true` turns the analytics back on).
- **No way into your private network.** Imports from a URL, webhooks and S3 endpoints that point at a private address are refused, so a member can't use Label Studio to read other services in your Railway project. Serving files from the container's own disk is off.
- **Two services.** Label Studio (nginx in front of uWSGI, as in upstream's production setup) and Postgres, which is reachable only over Railway's private network. Uploads are on one volume, the database on another.
- **A clear page instead of a crash loop.** If a variable can't be used, the volume is missing, the database doesn't answer or the service has too little memory, the domain shows a page that says what to fix. A first install that is interrupted starts again by itself.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Label Studio | [two-workspaces/label-studio-server](https://github.com/two-workspaces/label-studio-server) | Web service |
| Postgres | `postgres:17.12-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Label Studio | 8080 | Web port. Keep it in sync with the public domain. |
| `SECRET_KEY` | Label Studio | (secret) | Signs sign-in cookies and API tokens. A new value signs everybody out. |
| `POSTGRE_HOST` | Label Studio | - | Database host on the private network. |
| `POSTGRE_NAME` | Label Studio | - | Database name. |
| `POSTGRE_PORT` | Label Studio | 5432 | Database port. |
| `POSTGRE_USER` | Label Studio | (secret) | Database user. |
| `POSTGRE_PASSWORD` | Label Studio | (secret) | Database password. |
| `COLLECT_ANALYTICS` | Label Studio | false | Usage analytics sent to HumanSignal. Upstream's default is on; off here. |
| `LABEL_STUDIO_HOST` | Label Studio | - | The address people open, without a path. Change it when you add your own domain. |
| `LABEL_STUDIO_PASSWORD` | Label Studio | (secret) | Owner's password (12 characters or more). Change it here and redeploy to set a new one. |
| `LABEL_STUDIO_USERNAME` | Label Studio | (secret) | Owner's email, used to sign in. Read once, on the first start: set your own before deploying. |
| `LABEL_STUDIO_DISABLE_SIGNUP_WITHOUT_LINK` | Label Studio | true | Only people with the invitation link can create an account. false opens sign-up to anyone. |
| `POSTGRES_DB` | Postgres | labelstudio | Database created on the first start. |
| `DATABASE_URL` | Postgres | - | Connection string on the private network, for your own tools. |
| `POSTGRES_USER` | Postgres | (secret) | Private database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/label-studio/data`
- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c tcp_keepalives_idle=60 -c tcp_keepalives_interval=10 -c tcp_keepalives_count=3'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/label-studio-server)
