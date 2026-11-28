# Deploy Zulip team chat on Railway

Complete Zulip team chat with durable messaging, search, and uploads.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/zulip-team-chat)

## About

Run a private Zulip workspace with durable message history, threaded conversations, file uploads, background queues, and outbound email. Railway terminates TLS for the public Zulip service while PostgreSQL, RabbitMQ, Redis, and Memcached stay on private networking.

Zulip is an open-source team chat product organized around topics, which keeps long-running technical and operational conversations easier to follow than one continuous channel. This template deploys the official Zulip 12.5 container with its supported service dependencies and persistent storage paths.

The deployment is sized and documented for one application server serving a small team. It is not a high-availability topology, and the Zulip service should have access to at least 2 GB of memory.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RabbitMQ | `rabbitmq:4.2.9-alpine@sha256:cd4f5c5bb4ffe530dba84770a8d139b8518470cdd385fec9cf014ebfff6bb009` | Database |
| PostgreSQL | `zulip/zulip-postgresql:14@sha256:e71ba8616fa42cdc1b248f51263d9290c29681cb8c1992eb9b498af0bb656b29` | Database |
| Redis | `redis:8.2.11-alpine@sha256:da23c2478319ceb4903857d77a2fd7aa5137d9e9d4c8165dafbacedac6403e95` | Database |
| Memcached | `memcached:1.6.45-alpine@sha256:084fb554292d1447bc2c68b80c2331b98834514f56c866bc21a61be3c2ee376d` | Database |
| Zulip | `ghcr.io/zulip/zulip-server:12.5-0@sha256:9d9913108822c72b8ea2687a3bdb24e2e944e1f0fc4a145f1096936949c8689e` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `RABBITMQ_NODENAME` | RabbitMQ | rabbit@localhost | Stable Erlang node identity that keeps RabbitMQ attached to its persisted queue database across redeploys. |
| `RABBITMQ_DEFAULT_USER` | RabbitMQ | (secret) | - |
| `POSTGRES_DB` | PostgreSQL | zulip | - |
| `POSTGRES_USER` | PostgreSQL | (secret) | - |
| `POSTGRES_PASSWORD` | PostgreSQL | (secret) | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `SASL_CONF_PATH` | Memcached | /home/memcache/memcached.conf | - |
| `MEMCACHED_PASSWORD` | Memcached | (secret) | - |
| `MEMCACHED_SASL_PWDB` | Memcached | /home/memcache/memcached-sasl-db | - |
| `CERTIFICATES` | Zulip | - | Leave empty because Railway terminates public TLS before forwarding traffic to Zulip. |
| `LOADBALANCER_IPS` | Zulip | 100.64.0.0/10 | Railway's edge and private network reach Zulip from 100.64.0.0/10, so Zulip trusts forwarding headers from that range (plus the container's default gateway while TRUST_GATEWAY_IP is True). |
| `TRUST_GATEWAY_IP` | Zulip | True | - |
| `SECRETS_secret_key` | Zulip | (secret) | - |
| `SETTING_EMAIL_HOST` | Zulip | - | Hostname of the transactional SMTP server. |
| `SETTING_EMAIL_PORT` | Zulip | 587 | - |
| `AUTO_BACKUP_ENABLED` | Zulip | True | - |
| `SETTING_EMAIL_USE_TLS` | Zulip | True | - |
| `SECRETS_email_password` | Zulip | (secret) | Password or API token for the transactional SMTP account. |
| `SECRETS_redis_password` | Zulip | (secret) | - |
| `SETTING_EMAIL_HOST_USER` | Zulip | (secret) | Username for the transactional SMTP account. |
| `SECRETS_postgres_password` | Zulip | (secret) | - |
| `SECRETS_rabbitmq_password` | Zulip | (secret) | - |
| `SECRETS_memcached_password` | Zulip | (secret) | - |
| `SETTING_ZULIP_ADMINISTRATOR` | Zulip | - | Email address for the Zulip administrator and operational notifications. |
| `SETTING_REMOTE_POSTGRES_SSLMODE` | Zulip | disable | - |
| `CONFIG_loadbalancer__true_client_header` | Zulip | X-Real-IP | Zulip takes the client address from X-Real-IP, which Railway's edge sets, so per-IP rate limits apply to each visitor. |
| `CONFIG_application_server__queue_workers_multiprocess` | Zulip | False | - |

## Configuration

- **Volume:** `/var/lib/rabbitmq`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -euc 'exec redis-server --requirepass "$REDIS_PASSWORD"'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -euc 'printf "mech_list: plain\n" > "$SASL_CONF_PATH"; printf "zulip@%s:%s\nzulip@localhost:%s\n" "$HOSTNAME" "$MEMCACHED_PASSWORD" "$MEMCACHED_PASSWORD" > "$MEMCACHED_SASL_PWDB"; exec memcached -S'`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/zulip-team-chat)
