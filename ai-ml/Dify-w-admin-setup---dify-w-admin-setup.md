# Deploy Dify (w/ admin setup) on Railway

Dify AI app builder, admin created from the deploy form, one public URL.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dify-w-admin-setup)

## About

Dify is an open-source builder for AI apps, agents and workflows. This template creates your admin from the deploy form and serves Dify on one URL, so you sign in as soon as it's up.

![Dify AI app builder on Railway](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@56db5a52196bf5c32e9b4cca84b5d81015729315/dify/banner.png)

You get Dify 1.19, Postgres with pgvector, Redis and a Railway Bucket for files. Enter your email and a password when you deploy, open the Dify service's URL, sign in and add a model provider in Settings. It needs about 2.2 GB of memory: Trial, Hobby or Pro plan.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Setup | `ghcr.io/railwayapp/function-bun:1.3.0` | Worker |
| Dify | `nginx:1.31-alpine` | Web service |
| Web | `langgenius/dify-web:1.20.0` | Worker |
| Worker | `langgenius/dify-api:1.20.0` | Worker |
| Redis | `redis:8.2` | Database |
| Postgres | `pgvector/pgvector:pg17` | Database |
| Sandbox | `langgenius/dify-sandbox:0.2.15` | Worker |
| API | `langgenius/dify-api:1.20.0` | Worker |
| Plugin daemon | `langgenius/dify-plugin-daemon:0.6.15-local` | Database |
| Scheduler | `langgenius/dify-api:1.20.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `ADMIN_NAME` | Setup | - | Your display name in Dify. Defaults to Admin. |
| `ADMIN_EMAIL` | Setup | - | Your email address. You sign in to Dify with it; Setup creates this admin on the first deploy. |
| `INIT_PASSWORD` | Setup | (secret) | - |
| `ADMIN_PASSWORD` | Setup | (secret) | Your Dify password: at least 8 characters, with a letter and a number. |
| `PORT` | Dify | 8080 | - |
| `NGINX_ENTRYPOINT_LOCAL_RESOLVERS` | Dify | 1 | - |
| `PORT` | Web | 3000 | - |
| `HOSTNAME` | Web | :: | - |
| `MAX_TOOLS_NUM` | Web | 10 | - |
| `MAX_TREE_DEPTH` | Web | 50 | - |
| `MARKETPLACE_URL` | Web | https://marketplace.dify.ai | - |
| `TOP_K_MAX_VALUE` | Web | 10 | - |
| `MAX_ITERATIONS_NUM` | Web | 99 | - |
| `MAX_PARALLEL_LIMIT` | Web | 10 | - |
| `LOOP_NODE_MAX_COUNT` | Web | 100 | - |
| `MARKETPLACE_API_URL` | Web | https://marketplace.dify.ai | - |
| `NEXT_TELEMETRY_DISABLED` | Web | 1 | - |
| `TEXT_GENERATION_TIMEOUT_MS` | Web | 60000 | - |
| `NEXT_PUBLIC_ENABLE_AGENT_V2` | Web | false | - |
| `INDEXING_MAX_SEGMENTATION_TOKENS_LENGTH` | Web | (secret) | - |
| `MODE` | Worker | worker | - |
| `SECRET_KEY` | Worker | (secret) | - |
| `DB_PASSWORD` | Worker | (secret) | - |
| `DB_USERNAME` | Worker | (secret) | - |
| `PGVECTOR_USER` | Worker | (secret) | - |
| `S3_SECRET_KEY` | Worker | (secret) | - |
| `SMTP_PASSWORD` | Worker | (secret) | - |
| `SMTP_USERNAME` | Worker | (secret) | - |
| `REDIS_PASSWORD` | Worker | (secret) | - |
| `MIGRATION_ENABLED` | Worker | false | - |
| `PGVECTOR_PASSWORD` | Worker | (secret) | - |
| `CELERY_WORKER_AMOUNT` | Worker | 4 | - |
| `CODE_EXECUTION_API_KEY` | Worker | (secret) | - |
| `INNER_API_KEY_FOR_PLUGIN` | Worker | (secret) | - |
| `REDISPORT` | Redis | 6379 | - |
| `REDISUSER` | Redis | default | - |
| `REDISPASSWORD` | Redis | (secret) | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `POSTGRES_DB` | Postgres | dify | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `PORT` | Sandbox | 8194 | - |
| `API_KEY` | Sandbox | (secret) | - |
| `GIN_MODE` | Sandbox | release | - |
| `SANDBOX_PORT` | Sandbox | 8194 | - |
| `ENABLE_NETWORK` | Sandbox | true | - |
| `WORKER_TIMEOUT` | Sandbox | 15 | - |
| `LANG` | API | C.UTF-8 | - |
| `MODE` | API | api | - |
| `PORT` | API | 5001 | - |
| `LC_ALL` | API | C.UTF-8 | - |
| `DB_TYPE` | API | postgresql | - |
| `REDIS_DB` | API | 0 | - |
| `SMTP_PORT` | API | 587 | Email: 587 (STARTTLS) works with most providers. For 465, set SMTP_OPPORTUNISTIC_TLS to false. |
| `SECRET_KEY` | API | (secret) | - |
| `DB_PASSWORD` | API | (secret) | - |
| `DB_USERNAME` | API | (secret) | - |
| `SMTP_SERVER` | API | - | Email: your SMTP server, e.g. smtp.gmail.com, smtp-relay.brevo.com, smtp.sendgrid.net or smtp.resend.com. Email over SMTP needs a Railway Pro plan; Free, Trial and Hobby block it. Leave empty to skip email: invitations then give you a link to copy, and password resets aren't sent. |
| `SMTP_USE_TLS` | API | true | Email: keep true. |
| `STORAGE_TYPE` | API | s3 | - |
| `VECTOR_STORE` | API | pgvector | - |
| `INIT_PASSWORD` | API | (secret) | Locks Dify's first-run page until Setup has created your admin. Generated per deploy; you never need it. |
| `PGVECTOR_USER` | API | (secret) | - |
| `S3_SECRET_KEY` | API | (secret) | - |
| `SMTP_PASSWORD` | API | (secret) | Email: SMTP password. Gmail: turn on 2-Step Verification, create an app password at myaccount.google.com/apppasswords and paste its 16 characters without spaces. SendGrid, Brevo, Resend: your SMTP or API key. |
| `SMTP_USERNAME` | API | (secret) | Email: SMTP username. Gmail: your full Gmail address. SendGrid: apikey. Resend: resend. Brevo: the login shown on its SMTP page. |
| `REDIS_PASSWORD` | API | (secret) | - |
| `GUNICORN_TIMEOUT` | API | 360 | - |
| `S3_ADDRESS_STYLE` | API | virtual | - |
| `DIFY_BIND_ADDRESS` | API | [::] | - |
| `MIGRATION_ENABLED` | API | true | - |
| `PGVECTOR_PASSWORD` | API | (secret) | - |
| `CODE_EXECUTION_API_KEY` | API | (secret) | - |
| `MAIL_DEFAULT_SEND_FROM` | API | - | Email: the "from" address, e.g. Dify <you@gmail.com>. With Gmail, use your own Gmail address; with other providers, an address or domain they have verified. |
| `S3_USE_AWS_MANAGED_IAM` | API | false | - |
| `SMTP_OPPORTUNISTIC_TLS` | API | true | Email: true for port 587 (STARTTLS), false for port 465 (TLS from the start). |
| `INNER_API_KEY_FOR_PLUGIN` | API | (secret) | - |
| `SERVER_WORKER_CONNECTIONS` | API | 1000 | - |
| `RESPECT_XFORWARD_HEADERS_ENABLED` | API | true | - |
| `PORT` | Plugin daemon | 5002 | - |
| `DB_TYPE` | Plugin daemon | postgresql | - |
| `DB_DATABASE` | Plugin daemon | dify_plugin | - |
| `DB_PASSWORD` | Plugin daemon | (secret) | - |
| `DB_SSL_MODE` | Plugin daemon | disable | - |
| `DB_USERNAME` | Plugin daemon | (secret) | - |
| `SERVER_PORT` | Plugin daemon | 5002 | - |
| `PPROF_ENABLED` | Plugin daemon | false | - |
| `REDIS_PASSWORD` | Plugin daemon | (secret) | - |
| `DIFY_INNER_API_KEY` | Plugin daemon | (secret) | - |
| `PLUGIN_STORAGE_TYPE` | Plugin daemon | local | - |
| `PLUGIN_WORKING_PATH` | Plugin daemon | /app/storage/cwd | - |
| `PLUGIN_INSTALLED_PATH` | Plugin daemon | plugin | - |
| `MAX_PLUGIN_PACKAGE_SIZE` | Plugin daemon | 52428800 | - |
| `PLUGIN_MEDIA_CACHE_PATH` | Plugin daemon | assets | - |
| `PYTHON_ENV_INIT_TIMEOUT` | Plugin daemon | 120 | - |
| `FORCE_VERIFYING_SIGNATURE` | Plugin daemon | true | - |
| `PLUGIN_PACKAGE_CACHE_PATH` | Plugin daemon | plugin_packages | - |
| `PLUGIN_STORAGE_LOCAL_ROOT` | Plugin daemon | /app/storage | - |
| `PLUGIN_MAX_EXECUTION_TIMEOUT` | Plugin daemon | 600 | - |
| `PLUGIN_REMOTE_INSTALLING_HOST` | Plugin daemon | 0.0.0.0 | - |
| `PLUGIN_REMOTE_INSTALLING_PORT` | Plugin daemon | 5003 | - |
| `MODE` | Scheduler | beat | - |
| `SECRET_KEY` | Scheduler | (secret) | - |
| `DB_PASSWORD` | Scheduler | (secret) | - |
| `DB_USERNAME` | Scheduler | (secret) | - |
| `PGVECTOR_USER` | Scheduler | (secret) | - |
| `S3_SECRET_KEY` | Scheduler | (secret) | - |
| `SMTP_PASSWORD` | Scheduler | (secret) | - |
| `SMTP_USERNAME` | Scheduler | (secret) | - |
| `REDIS_PASSWORD` | Scheduler | (secret) | - |
| `MIGRATION_ENABLED` | Scheduler | false | - |
| `PGVECTOR_PASSWORD` | Scheduler | (secret) | - |
| `CODE_EXECUTION_API_KEY` | Scheduler | (secret) | - |
| `INNER_API_KEY_FOR_PLUGIN` | Scheduler | (secret) | - |

## Configuration

- **Start command:** `./run.sh Ly8gT25lLXRpbWUgc2V0dXAgZm9yIHRoZSAiRGlmeSIgdGVtcGxhdGUsIHJ1biBhcyBhIFJhaWx3YXkgRnVuY3Rpb24gKGdoY3IuaW8vcmFpbHdheWFwcC9mdW5jdGlvbi1idW4pLgovLyBDcmVhdGVzIERpZnkncyBmaXJzdCBhZG1pbiBmcm9tIHRoZSBkZXBsb3kgZm9ybSwgc28gbm9ib2R5IGVsc2UgY2FuIGNsYWltIHRoZSAvaW5zdGFsbCBwYWdlIGZpcnN0LgovLyBTYWZlIHRvIHJ1biBhZ2FpbjogaWYgRGlmeSBhbHJlYWR5IGhhcyBhbiBhZG1pbiwgaXQgZG9lcyBub3RoaW5nLgovLyBCdWlsZCB0aGUgdGVtcGxhdGUncyBzdGFydCBjb21tYW5kIGZyb20gdGhpcyBmaWxlOiAiLi9ydW4uc2ggIiArIGJhc2U2NChmaWxlKS4KLy8KLy8gVmFyaWFibGVzOiBESUZZX0FQSV9VUkwgKHByaXZhdGUgQVBJIFVSTCksIERJRllfVVJMIChwdWJsaWMgVVJMLCBmb3IgdGhlIGxvZyksIElOSVRfUEFTU1dPUkQgKHRoZSBBUEkncyksCi8vIEFETUlOX0VNQUlMLCBBRE1JTl9QQVNTV09SRCwgQURNSU5fTkFNRS4KCmNvbnN0IEFQSSA9IChwcm9jZXNzLmVudi5ESUZZX0FQSV9VUkwgPz8gJycpLnJlcGxhY2UoL1wvJC8sICcnKTsKY29uc3QgVVJMXyA9IChwcm9jZXNzLmVudi5ESUZZX1VSTCA/PyAnJykucmVwbGFjZSgvXC8kLywgJycpOwpjb25zdCBJTklUID0gcHJvY2Vzcy5lbnYuSU5JVF9QQVNTV09SRCA/PyAnJzsKY29uc3QgRU1BSUwgPSAocHJvY2Vzcy5lbnYuQURNSU5fRU1BSUwgPz8gJycpLnRyaW0oKTsKY29uc3QgUEFTU1dPUkQgPSBwcm9jZXNzLmVudi5BRE1JTl9QQVNTV09SRCA/PyAnJzsKY29uc3QgTkFNRSA9IChwcm9jZXNzLmVudi5BRE1JTl9OQU1FID8/ICcnKS50cmltKCkgfHwgJ0FkbWluJzsKCmNvbnN0IGxvZyA9IChtc2c6IHN0cmluZykgPT4gY29uc29sZS5sb2coYFtzZXR1cF0gJHttc2d9YCk7CmNvbnN0IHNsZWVwID0gKG1zOiBudW1iZXIpID0+IG5ldyBQcm9taXNlKChyKSA9PiBzZXRUaW1lb3V0KHIsIG1zKSk7CmNvbnN0IEZJWCA9ICdDaGFuZ2UgaXQgaW4gdGhlIFNldHVwIHNlcnZpY2VcJ3MgVmFyaWFibGVzIGFuZCByZWRlcGxveSBTZXR1cC4nOwovLyBFeGl0IDAgb24gZmFpbHVyZSB0b28sIHNvIGEgc2V0dXAgcHJvYmxlbSBuZXZlciBtYXJrcyB0aGUgZGVwbG95IGFzIGZhaWxlZDsgdGhlIGxvZyBzYXlzIGhvdyB0byBmaW5pc2guCmNvbnN0IHN0b3AgPSAobXNnOiBzdHJpbmcpOiBuZXZlciA9PiB7IGxvZyhtc2cpOyBwcm9jZXNzLmV4aXQoMCk7IH07CgppZiAoIUFQSSB8fCAhRU1BSUwgfHwgIVBBU1NXT1JEKSBzdG9wKCdtaXNzaW5nIERJRllfQVBJX1VSTCwgQURNSU5fRU1BSUwgb3IgQURNSU5fUEFTU1dPUkQnKTsKaWYgKCEvXlteQFxzXStAW15AXHNdK1wuW15AXHNdKyQvLnRlc3QoRU1BSUwpKSBzdG9wKGBBRE1JTl9FTUFJTCAiJHtFTUFJTH0iIGlzIG5vdCBhbiBlbWFpbCBhZGRyZXNzLiAke0ZJWH1gKTsKLy8gRGlmeSdzIHBhc3N3b3JkIHJ1bGUgKGFwaS9saWJzL3Bhc3N3b3JkLnB5KTogOCsgY2hhcmFjdGVycyB3aXRoIGF0IGxlYXN0IG9uZSBsZXR0ZXIgYW5kIG9uZSBudW1iZXIuCmlmICghL14oPz0uKlthLXpBLVpdKSg/PS4qXGQpLns4LH0kLy50ZXN0KFBBU1NXT1JEKSkgewogIHN0b3AoYEFETUlOX1BBU1NXT1JEIGlzIHRvbyB3ZWFrIGZvciBEaWZ5OiBpdCBuZWVkcyBhdCBsZWFzdCA4IGNoYXJhY3RlcnMsIHdpdGggYSBsZXR0ZXIgYW5kIGEgbnVtYmVyLiAke0ZJWH1gKTsKfQoKLy8gVGhlIEFQSSBydW5zIGl0cyBkYXRhYmFzZSBtaWdyYXRpb25zIGJlZm9yZSBpdCBhbnN3ZXJzLCB3aGljaCB0YWtlcyBhIG1pbnV0ZSBvciB0d28gb24gdGhlIGZpcnN0IGRlcGxveS4KbGV0IHVwID0gZmFsc2U7CmZvciAobGV0IGkgPSAwOyBpIDwgOTAgJiYgIXVwOyBpKyspIHsKICB0cnkgeyB1cCA9IChhd2FpdCBmZXRjaChgJHtBUEl9L2hlYWx0aGApKS5vazsgfSBjYXRjaCB7fQogIGlmICghdXApIGF3YWl0IHNsZWVwKDEwXzAwMCk7Cn0KaWYgKCF1cCkgc3RvcChgdGhlIERpZnkgQVBJIGRpZCBub3QgY29tZSB1cCB3aXRoaW4gMTUgbWludXRlcyAoJHtBUEl9L2hlYWx0aClgKTsKbG9nKCdEaWZ5IEFQSSBpcyB1cCcpOwoKY29uc3Qgc3RhdGU6IGFueSA9IGF3YWl0IChhd2FpdCBmZXRjaChgJHtBUEl9L2NvbnNvbGUvYXBpL3NldHVwYCkpLmpzb24oKTsKaWYgKHN0YXRlLnN0ZXAgPT09ICdmaW5pc2hlZCcpIHN0b3AoJ0RpZnkgYWxyZWFkeSBoYXMgYW4gYWRtaW47IG5vdGhpbmcgdG8gZG8nKTsKCi8vIElOSVRfUEFTU1dPUkQgbG9ja3MgRGlmeSdzIC9pbnN0YWxsIHBhZ2UgdW50aWwgaXQgaXMgZW50ZXJlZDsgU2V0dXAgZW50ZXJzIGl0LCB0aGVuIGNyZWF0ZXMgdGhlIGFkbWluLgpsZXQgY29va2llID0gJyc7CmlmIChJTklUKSB7CiAgY29uc3QgcmVzID0gYXdhaXQgZmV0Y2goYCR7QVBJfS9jb25zb2xlL2FwaS9pbml0YCwgeyBtZXRob2Q6ICdQT1NUJywgaGVhZGVyczogeyAnY29udGVudC10eXBlJzogJ2FwcGxpY2F0aW9uL2pzb24nIH0sIGJvZHk6IEpTT04uc3RyaW5naWZ5KHsgcGFzc3dvcmQ6IElOSVQgfSkgfSk7CiAgaWYgKCFyZXMub2spIHN0b3AoYERpZnkgcmVmdXNlZCBJTklUX1BBU1NXT1JEIChIVFRQICR7cmVzLnN0YXR1c30pOyBpdCBtdXN0IG1hdGNoIHRoZSBBUEkgc2VydmljZSdzIElOSVRfUEFTU1dPUkRgKTsKICBjb29raWUgPSAocmVzLmhlYWRlcnMuZ2V0U2V0Q29va2llPy4oKSA/PyBbXSkubWFwKChjKSA9PiBjLnNwbGl0KCc7JylbMF0pLmpvaW4oJzsgJyk7Cn0KY29uc3QgcmVzID0gYXdhaXQgZmV0Y2goYCR7QVBJfS9jb25zb2xlL2FwaS9zZXR1cGAsIHsKICBtZXRob2Q6ICdQT1NUJywKICBoZWFkZXJzOiB7ICdjb250ZW50LXR5cGUnOiAnYXBwbGljYXRpb24vanNvbicsIGNvb2tpZSB9LAogIGJvZHk6IEpTT04uc3RyaW5naWZ5KHsgZW1haWw6IEVNQUlMLCBuYW1lOiBOQU1FLCBwYXNzd29yZDogUEFTU1dPUkQsIGxhbmd1YWdlOiAnZW4tVVMnIH0pLAp9KTsKaWYgKCFyZXMub2spIHN0b3AoYGNyZWF0aW5nIHRoZSBEaWZ5IGFkbWluIGZhaWxlZCAoSFRUUCAke3Jlcy5zdGF0dXN9OiAkeyhhd2FpdCByZXMudGV4dCgpKS5zbGljZSgwLCAyMDApfSlgKTsKbG9nKGBjcmVhdGVkIHRoZSBEaWZ5IGFkbWluICR7RU1BSUx9YCk7CmxvZyhgRGlmeSBpcyByZWFkeTogb3BlbiAke1VSTF8gfHwgJ3RoZSBEaWZ5IHNlcnZpY2UgVVJMJ30gYW5kIHNpZ24gaW4gd2l0aCBBRE1JTl9FTUFJTCBhbmQgQURNSU5fUEFTU1dPUkQuYCk7Cg==`
- **Start command:** `/bin/sh -c "mkdir -p /etc/nginx/templates && printenv NGINX_CONF > /etc/nginx/templates/default.conf.template && exec /docker-entrypoint.sh nginx -g 'daemon off;'"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/signin`
- **Start command:** `/bin/bash -c "case x$SMTP_SERVER in x) ;; *) export MAIL_TYPE=smtp ;; esac; exec /bin/bash /entrypoint.sh"`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/bash -c "if test -f $NODE_TAR_XZ; then tar -xf $NODE_TAR_XZ -C /opt; rm -f $NODE_TAR_XZ; fi; mkdir -p /usr/local/bin; ln -sf $NODE_DIR/bin/node /usr/local/bin/node; exec /main"`
- **Healthcheck:** `/health`
- **Healthcheck:** `/health/check`
- **Volume:** `/app/storage`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/dify-w-admin-setup)
