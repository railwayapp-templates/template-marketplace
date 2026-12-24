# Deploy Mastodon - self-hosted Twitter and X alternative on Railway

Your own Mastodon 5 server, media and push ready

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mastodon-1)

## About

[Mastodon](https://joinmastodon.org) is the open source social network behind the fediverse. Your own server, your own rules, and you still follow and talk to people on mastodon.social, Pixelfed and thousands of other servers.

This template runs the **latest Mastodon release** on your own [Railway](https://railway.com) project, with everything a real instance needs already wired up: web app, background jobs, live streaming, database, cache, media storage and a media proxy. You get a working server with an owner account on the first deploy.

**Railway plan:** you need the Hobby plan or higher. The Free plan gives each service 0.5 GB of RAM, and the Mastodon web app needs about 0.8 GB.

A self-hosted Mastodon is not one container. It is a Rails web app, a Sidekiq worker for federation and email, a Node streaming server for live timelines, PostgreSQL, Redis and somewhere to keep every image and video people upload. Most guides then leave you to fix the parts that break on a PaaS: client IP errors behind the proxy, Web Push keys that change on every redeploy, workers that crash before the database exists, and media that needs its own public host.

This template handles all of that. Uploads go to a Railway Storage bucket, a small rclone proxy serves them on their own domain, secrets are generated for each deploy, Redis has a password, and the first boot creates your owner account and prints its password in the logs.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8-alpine` | Database |
| Sidekiq | `ghcr.io/mastodon/mastodon:latest` | Worker |
| Media | `rclone/rclone:latest` | Web service |
| Streaming | `ghcr.io/mastodon/mastodon-streaming:latest` | Web service |
| Postgres | `postgres:18-alpine` | Database |
| Mastodon | `ghcr.io/mastodon/mastodon:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. Generated for each deploy. |
| `DB_HOST` | Sidekiq | - | Same as on the Mastodon service. |
| `DB_NAME` | Sidekiq | - | Same as on the Mastodon service. |
| `DB_PASS` | Sidekiq | - | Same as on the Mastodon service. |
| `DB_POOL` | Sidekiq | 10 | Database connections. Keep equal to SIDEKIQ_CONCURRENCY. |
| `DB_PORT` | Sidekiq | - | Same as on the Mastodon service. |
| `DB_USER` | Sidekiq | (secret) | Same as on the Mastodon service. |
| `NODE_ENV` | Sidekiq | - | Same as on the Mastodon service. |
| `RAILS_ENV` | Sidekiq | - | Same as on the Mastodon service. |
| `REDIS_URL` | Sidekiq | - | Same as on the Mastodon service. |
| `S3_BUCKET` | Sidekiq | - | Same as on the Mastodon service. |
| `S3_REGION` | Sidekiq | - | Same as on the Mastodon service. |
| `SMTP_PORT` | Sidekiq | - | Same as on the Mastodon service. |
| `OTP_SECRET` | Sidekiq | (secret) | Same as on the Mastodon service. |
| `S3_ENABLED` | Sidekiq | - | Same as on the Mastodon service. |
| `SMTP_LOGIN` | Sidekiq | (secret) | Same as on the Mastodon service. |
| `VAPID_SEED` | Sidekiq | - | Same as on the Mastodon service. |
| `WEB_DOMAIN` | Sidekiq | - | Same as on the Mastodon service. |
| `S3_ENDPOINT` | Sidekiq | - | Same as on the Mastodon service. |
| `SMTP_SERVER` | Sidekiq | - | Same as on the Mastodon service. |
| `LOCAL_DOMAIN` | Sidekiq | - | Same as on the Mastodon service. |
| `S3_ALIAS_HOST` | Sidekiq | - | Same as on the Mastodon service. |
| `S3_PERMISSION` | Sidekiq | - | Same as on the Mastodon service. |
| `SMTP_PASSWORD` | Sidekiq | (secret) | Same as on the Mastodon service. |
| `SECRET_KEY_BASE` | Sidekiq | (secret) | Same as on the Mastodon service. |
| `AWS_ACCESS_KEY_ID` | Sidekiq | - | Same as on the Mastodon service. |
| `SMTP_FROM_ADDRESS` | Sidekiq | - | Same as on the Mastodon service. |
| `RAILS_LOG_TO_STDOUT` | Sidekiq | - | Same as on the Mastodon service. |
| `SIDEKIQ_CONCURRENCY` | Sidekiq | 10 | Background jobs that run at the same time. More needs more RAM. |
| `AWS_SECRET_ACCESS_KEY` | Sidekiq | (secret) | Same as on the Mastodon service. |
| `STREAMING_API_BASE_URL` | Sidekiq | - | Same as on the Mastodon service. |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Sidekiq | - | Same as on the Mastodon service. |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Sidekiq | - | Same as on the Mastodon service. |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Sidekiq | - | Same as on the Mastodon service. |
| `PORT` | Media | 8080 | Port of the media proxy. |
| `BUCKET` | Media | - | Bucket to serve files from. |
| `RCLONE_S3_REGION` | Media | - | Bucket region. |
| `RCLONE_S3_ENDPOINT` | Media | - | Bucket endpoint. |
| `RCLONE_S3_PROVIDER` | Media | Other | S3 provider type for rclone. |
| `RCLONE_S3_ACCESS_KEY_ID` | Media | - | Bucket access key. |
| `RCLONE_S3_SECRET_ACCESS_KEY` | Media | (secret) | Bucket secret key. |
| `BIND` | Streaming | 0.0.0.0 | Address the streaming server listens on. |
| `PORT` | Streaming | 4000 | Port of the streaming server. |
| `DB_HOST` | Streaming | - | Same as on the Mastodon service. |
| `DB_NAME` | Streaming | - | Same as on the Mastodon service. |
| `DB_PASS` | Streaming | - | Same as on the Mastodon service. |
| `DB_PORT` | Streaming | - | Same as on the Mastodon service. |
| `DB_USER` | Streaming | (secret) | Same as on the Mastodon service. |
| `NODE_ENV` | Streaming | production | Node environment. Keep production. |
| `REDIS_URL` | Streaming | - | Same as on the Mastodon service. |
| `LOCAL_DOMAIN` | Streaming | - | Same as on the Mastodon service. |
| `POSTGRES_DB` | Postgres | mastodon | Postgres database name. |
| `POSTGRES_USER` | Postgres | (secret) | Postgres user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password. Generated for each deploy. |
| `BIND` | Mastodon | 0.0.0.0 | Address the web server listens on. |
| `PORT` | Mastodon | 3000 | Port of the Mastodon web server. |
| `DB_HOST` | Mastodon | - | Postgres host on the private network. |
| `DB_NAME` | Mastodon | - | Postgres database name. |
| `DB_PASS` | Mastodon | - | Postgres password. |
| `DB_PORT` | Mastodon | 5432 | Postgres port. |
| `DB_USER` | Mastodon | (secret) | Postgres user. |
| `NODE_ENV` | Mastodon | production | Node environment. Keep production. |
| `RAILS_ENV` | Mastodon | production | Rails environment. Keep production. |
| `REDIS_URL` | Mastodon | - | Redis connection, with password, on the private network. |
| `S3_BUCKET` | Mastodon | - | Bucket for uploads. |
| `S3_REGION` | Mastodon | - | Bucket region. |
| `SMTP_PORT` | Mastodon | 587 | Optional. SMTP port. |
| `OTP_SECRET` | Mastodon | (secret) | Secret for two-factor login codes. Generated for each deploy. |
| `S3_ENABLED` | Mastodon | true | Store uploads in the Railway Storage bucket. |
| `SMTP_LOGIN` | Mastodon | (secret) | Optional. SMTP user name. |
| `VAPID_SEED` | Mastodon | - | Seed for the Web Push key pair. The start command makes the keys from it, so push works on every redeploy. |
| `WEB_DOMAIN` | Mastodon | - | Domain that serves the web app. Keep it the same as LOCAL_DOMAIN unless you know why not. |
| `ADMIN_EMAIL` | Mastodon | - | Your email for the owner account. Use a real address. The first password shows in the Mastodon deploy logs. |
| `S3_ENDPOINT` | Mastodon | - | Bucket endpoint. |
| `SMTP_SERVER` | Mastodon | - | Optional. SMTP host for emails (sign-up confirmations, password resets). Example: smtp.resend.com. |
| `LOCAL_DOMAIN` | Mastodon | - | Domain in your users' handles (@you@this-domain). Set your own domain here before the first deploy. You cannot change it later. |
| `S3_ALIAS_HOST` | Mastodon | - | Public host for images and video (the Media service). |
| `S3_PERMISSION` | Mastodon | private | Files stay private in the bucket. The Media service serves them. |
| `SMTP_PASSWORD` | Mastodon | (secret) | Optional. SMTP password. |
| `ADMIN_USERNAME` | Mastodon | (secret) | Username of the owner account made on the first deploy. |
| `SECRET_KEY_BASE` | Mastodon | (secret) | Signs sessions and cookies. Generated for each deploy. Do not change it after launch. |
| `TRUSTED_PROXY_IP` | Mastodon | 0.0.0.0/0,::/0 | Trust the client IP header. Railway's edge always writes it, so client IPs in logs and rate limits are real. |
| `AWS_ACCESS_KEY_ID` | Mastodon | - | Bucket access key. |
| `SMTP_FROM_ADDRESS` | Mastodon | - | Sender address for Mastodon emails. |
| `RAILS_LOG_TO_STDOUT` | Mastodon | enabled | Send logs to Railway's log view. |
| `AWS_SECRET_ACCESS_KEY` | Mastodon | (secret) | Bucket secret key. |
| `STREAMING_API_BASE_URL` | Mastodon | - | Public URL of the Streaming service for live timelines. |
| `RAILS_SERVE_STATIC_FILES` | Mastodon | true | Serve CSS, JS and images from the web service. |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Mastodon | - | Database encryption key. Generated for each deploy. Do not change it after launch. |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Mastodon | - | Database encryption key. Generated for each deploy. Do not change it after launch. |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Mastodon | - | Database encryption salt. Generated for each deploy. Do not change it after launch. |

## Configuration

- **Start command:** `/bin/sh -c "exec redis-server --bind '*' '-::*' --requirepass $REDIS_PASSWORD --appendonly yes --dir /data"`
- **Volume:** `/data`
- **Start command:** `/bin/bash -c 'if [ -z "$SMTP_SERVER" ]; then echo "SMTP_SERVER is empty, so Mastodon will not send emails. Add SMTP variables to turn emails on."; export SMTP_DELIVERY_METHOD=test; fi; until bundle exec ruby -e "require %q(pg); c=PG.connect(host: ENV[%q(DB_HOST)], port: ENV[%q(DB_PORT)], dbname: ENV[%q(DB_NAME)], user: ENV[%q(DB_USER)], password: ENV[%q(DB_PASS)]); exit(c.exec_params(%q(select to_regclass(\$1)::text), [%q(public.users)]).getvalue(0,0) ? 0 : 1)" 2>/dev/null; do echo "Waiting for the Mastodon service to set up the database..."; sleep 5; done && eval "$(ruby -ropenssl -rbase64 -e "g=OpenSSL::PKey::EC::Group.new(%q(prime256v1));d=ENV.fetch(%q(VAPID_SEED)).to_i(16)%(g.order.to_i-1)+1;p=g.generator.mul(OpenSSL::BN.new(d.to_s(16),16)).to_octet_string(:uncompressed);puts %q(export VAPID_PRIVATE_KEY=)+Base64.urlsafe_encode64([d.to_s(16).rjust(64,%q(0))].pack(%q(H*)));puts %q(export VAPID_PUBLIC_KEY=)+Base64.urlsafe_encode64(p)")" && exec bundle exec sidekiq -c "${SIDEKIQ_CONCURRENCY:-10}"'`
- **Start command:** `/bin/sh -c 'printf ok > /tmp/listing.html && exec rclone serve http ":s3:$BUCKET" --addr ":$PORT" --read-only --no-modtime --allow-origin "*" --template /tmp/listing.html'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/v1/streaming/health`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/bash -c 'if [ -z "$SMTP_SERVER" ]; then echo "SMTP_SERVER is empty, so Mastodon will not send emails. Add SMTP variables to turn emails on."; export SMTP_DELIVERY_METHOD=test; fi; eval "$(ruby -ropenssl -rbase64 -e "g=OpenSSL::PKey::EC::Group.new(%q(prime256v1));d=ENV.fetch(%q(VAPID_SEED)).to_i(16)%(g.order.to_i-1)+1;p=g.generator.mul(OpenSSL::BN.new(d.to_s(16),16)).to_octet_string(:uncompressed);puts %q(export VAPID_PRIVATE_KEY=)+Base64.urlsafe_encode64([d.to_s(16).rjust(64,%q(0))].pack(%q(H*)));puts %q(export VAPID_PUBLIC_KEY=)+Base64.urlsafe_encode64(p)")" && bundle exec rails db:prepare && (bin/tootctl accounts modify "$ADMIN_USERNAME" --approve >/dev/null 2>&1 || bin/tootctl accounts create "$ADMIN_USERNAME" --email "$ADMIN_EMAIL" --confirmed --approve --role Owner || true) && exec bundle exec puma -C config/puma.rb'`
- **Healthcheck:** `/health`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mastodon-1)
