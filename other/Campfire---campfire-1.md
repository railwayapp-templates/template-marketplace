# Deploy Campfire on Railway

Super simple group chat, without a subscription.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/campfire-1)

## About

&gt; **Note:** Campfire requires Web Push credentials for notifications. Before deployment, generate a `VAPID_PUBLIC_KEY` and `VAPID_PRIVATE_KEY`, and configure them as environment variables in Railway. These keys are used to authenticate push notifications to browsers and PWAs. Generate a pair with `docker run --rm ruby:3.3-slim bash -lc "gem install web-push -v 3.0.1 >/dev/null && web-push generate-vapid-keys --json"` and paste both values into the Railway variables.
&gt;
&gt; This template builds upstream `basecamp/once-campfire` at the pinned `v1.8.0` commit, so every deployment runs a fixed, reviewed release.

This template sets `WEB_CONCURRENCY=2` and `JOB_CONCURRENCY=1` to limit memory use and startup log volume. Back up the entire `/rails/storage` volume before upgrading. Version 1.8.0 removes webhooks with missing or blank URLs and converts blank user email addresses to null. It also backfills room message counts. Restore the saved volume and previous version together if rollback is necessary.


![campfire](https://once.com/assets/images/campfire-01.webp)

**Campfire** is a self-hosted, open-source group chat system by 37signals. It provides the core collaboration primitives—rooms, DMs, mentions, search, and mobile support—without subscriptions or vendor lock-in. You own the code, the infrastructure, and the data, making it a durable alternative to Slack or Microsoft Teams.

Hosting Campfire involves running a single Dockerized application on infrastructure you control. The service includes the web UI, real-time messaging, and background jobs in one cohesive deployment. Once running, users access Campfire through the browser or as a mobile PWA. Updates can be applied automatically or manually, and SSL can be configured at the platform level. On Railway, Campfire can be deployed with minimal setup while retaining full control over scaling, networking, and environment configuration.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Campfire | [basecamp/once-campfire](https://github.com/basecamp/once-campfire) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Default application port. |
| `DISABLE_SSL` | true | Disable's SSL in favor of Railway's termination. |
| `JOB_CONCURRENCY` | 1 | Background job concurrency |
| `RAILS_LOG_LEVEL` | info | Log level tracing for debugging. |
| `SECRET_KEY_BASE` | (secret) | Base secret key. |
| `WEB_CONCURRENCY` | 2 | Number of web processes |
| `VAPID_PUBLIC_KEY` | - | Public key for Voluntary Application Server Identification web push notifications. |
| `VAPID_PRIVATE_KEY` | - | Private key for Voluntary Application Server Identification web push notifications. |

## Configuration

- **Start command:** `ruby -e 'def pace(io); r,w=IO.pipe; fork do; w.close; io.sync=true; r.each_line.with_index do |line,i|; sleep 0.25 if i>0 && i%40==0; io.write(line); end; end; r.close; w; end; out=pace(STDOUT); err=pace(STDERR); exec("bin/boot",out:out,err:err)'`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/rails/storage`

**Category:** Other · **Languages:** Ruby, HTML, JavaScript, CSS, Dockerfile, Shell, Procfile

[View on Railway →](https://railway.com/deploy/campfire-1)
