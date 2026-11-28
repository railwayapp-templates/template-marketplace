# Deploy Zulip | (Just Updated) Slack Alternative Team Chat, Owner Login Pre-Created, No Link Step on Railway

Zulip team chat server with topic threads, Slack alternative, login set

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/zulip-or-just-updated-slack-alternative-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the first organization and its owner login are created at first boot, the secrets and the database, cache and queue credentials are generated, and nobody else can register. Zulip is an open-source team chat server where every conversation is a topic inside a channel, with a full REST API, bots, integrations and mobile apps, a self-hosted alternative to Slack.

This template runs five services: **zulip**, the official `zulip/zulip-server` image (docker-zulip release 13.3-0) pinned by digest through a thin wrapper, with a volume at `/data` for uploads and configuration; **database**, `zulip/zulip-postgresql:14` with a volume at `/var/lib/postgresql`; **memcached**, with a SASL account; **rabbitmq**, with a volume at `/var/lib/rabbitmq`; and **redis**, with a volume at `/data`. One public domain serves Zulip on port 8080, with an HTTP healthcheck at `/health` that turns green only after the database migrations ran and the first organization exists.

**What the wrapper fixes.** A stock Zulip container has no account: someone has to run `manage.py generate_realm_creation_link` inside it and open the link before anybody can sign in, and its settings and secrets are not variables a template can fill. The wrapper maps the template's variables onto Zulip's settings, lets Zulip's own entrypoint run the migrations, creates the first organization and its owner with `manage.py create_realm` from `ADMIN_EMAIL` and `ADMIN_PASSWORD`, and only then opens the public port, a small forwarder to Zulip's nginx that also rewrites Railway's probe host. The organization is invite-only: a stranger who asks to sign up is told to request an invitation, and the registration endpoint refuses them. Redeploys keep the organization, the messages and the uploads.

**Using it.** Open your domain and log in with the owner e-mail and password from the `zulip` service variables. An agent calls `POST /api/v1/fetch_api_key` with the same login to get an API key and sends it with HTTP basic auth on every `/api/v1` call. E-mail (invitations by mail, password reset, notifications) and mobile push are not configured; set Zulip's `SETTING_EMAIL_HOST` family of variables on the `zulip` service if you need them, or invite people with an invite link from the organization settings.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `zulip` service)
- Private URL: `http://zulip.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `zulip` service (plain text); the API key is fetched after login
- Auth: `POST /api/v1/fetch_api_key` with `username` and `password` returns `api_key`; send it as HTTP basic auth (`ADMIN_EMAIL:api_key`) on every `/api/v1` call, which answers 401 without it
- Health: `GET /api/v1/server_settings` returns 200 without credentials (Zulip's own `/health` is refused to anything but localhost; Railway's probe carries no client address and gets 200)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |
| database | `zulip/zulip-postgresql:14@sha256:e71ba8616fa42cdc1b248f51263d9290c29681cb8c1992eb9b498af0bb656b29` | Database |
| zulip | `ghcr.io/bon5co/zulip-railway:13.3-0@sha256:a21ff4d3583c0e3dd4b196c040182f6e81ac97ffb1ee4646caeac4cb711e8575` | Web service |
| rabbitmq | `rabbitmq:4.2@sha256:62a0b82a6575e86bb66e1bc72b36d63bc543add98c9281ed2183437b2ad69759` | Database |
| memcached | `memcached:alpine@sha256:084fb554292d1447bc2c68b80c2331b98834514f56c866bc21a61be3c2ee376d` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | redis | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `SECRET_KEY` | zulip | (secret) |
| `ADMIN_PASSWORD` | zulip | (secret) |
| `MEMCACHED_PASSWORD` | memcached | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'export POSTGRES_USER=zulip POSTGRES_DB=zulip; exec docker-entrypoint.sh postgres'`
- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'set -e; export RABBITMQ_DEFAULT_USER=zulip; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); case "$M" in ""|max) L=2GB;; *) L=$((M*6/10));; esac; printf '\''vm_memory_high_watermark.absolute = %s\n'\'' "$L" > /etc/rabbitmq/conf.d/90-railway.conf; grep -q " rabbitmq$" /etc/hosts || echo "127.0.0.1 rabbitmq" >> /etc/hosts; echo NODENAME=rabbit@rabbitmq > /etc/rabbitmq/rabbitmq-env.conf; exec docker-entrypoint.sh rabbitmq-server'`
- **Volume:** `/var/lib/rabbitmq`
- **Start command:** `/bin/sh -c 'echo "mech_list: plain" > /home/memcache/memcached.conf; echo "zulip@localhost:$MEMCACHED_PASSWORD" > /home/memcache/memcached-sasl-db; export SASL_CONF_PATH=/home/memcache/memcached.conf MEMCACHED_SASL_PWDB=/home/memcache/memcached-sasl-db; exec docker-entrypoint.sh memcached -S -l 0.0.0.0,::'`

**Category:** Other

[View on Railway →](https://railway.com/deploy/zulip-or-just-updated-slack-alternative-)
