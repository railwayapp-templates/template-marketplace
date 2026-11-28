# Deploy Chatwoot (w/ email setup) on Railway

Chatwoot with admin login and SMTP email (Pro plan) set on the deploy form.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chatwoot-w-email-setup)

## About

Chatwoot is an open-source support inbox for website chat, email and messaging apps. This template takes your admin login and email settings on the deploy form, each field explained; email over SMTP needs a Railway Pro plan.

![Chatwoot customer support on Railway](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@4c4aeb457ee3420b33039aa7b9a97d11d18403d2/chatwoot/banner.png)

You get Chatwoot 4.20.1 with private Postgres (pgvector), Redis and per-deploy secrets. Sign in at your Chatwoot URL with the email and password you typed. Sign-up is invite-only.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Setup | `ghcr.io/railwayapp/function-bun:1.3.0` | Worker |
| Chatwoot | `chatwoot/chatwoot:v4.20.1-ce` | Web service |
| Postgres | `pgvector/pgvector:pg16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISPORT` | Redis | 6379 | - |
| `REDISUSER` | Redis | default | - |
| `REDISPASSWORD` | Redis | (secret) | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `ADMIN_NAME` | Setup | Admin | Your name in Chatwoot. |
| `ADMIN_EMAIL` | Setup | - | Your email address. It becomes your Chatwoot admin login. |
| `ACCOUNT_NAME` | Setup | Support | Name of your Chatwoot account, e.g. your company or team. |
| `ADMIN_PASSWORD` | Setup | (secret) | Choose your Chatwoot admin password: at least 6 characters, with an uppercase letter, a lowercase letter, a number and a symbol such as ! @ # $ %. |
| `PORT` | Chatwoot | 3000 | - |
| `NODE_ENV` | Chatwoot | production | - |
| `RAILS_ENV` | Chatwoot | production | - |
| `SMTP_PORT` | Chatwoot | 587 | Email: SMTP port. 587 (STARTTLS) works with most providers. |
| `SMTP_DOMAIN` | Chatwoot | - | Email: optional. Your domain, e.g. yourdomain.com. |
| `FRONTEND_URL` | Chatwoot | - | The URL people open Chatwoot at. If you add a custom domain, change this to https://your-domain. |
| `SMTP_ADDRESS` | Chatwoot | - | Email: your SMTP server, e.g. smtp.gmail.com, smtp-relay.brevo.com, smtp.sendgrid.net or smtp.resend.com. Email over SMTP needs a Railway Pro plan; Free, Trial and Hobby block it. Leave empty to skip email; invites, password resets and notifications won't be sent. |
| `SMTP_PASSWORD` | Chatwoot | (secret) | Email: SMTP password. Gmail: turn on 2-Step Verification, create an app password at myaccount.google.com/apppasswords and paste its 16 characters without spaces (not your normal Gmail password). SendGrid, Brevo, Resend: your SMTP or API key. |
| `SMTP_USERNAME` | Chatwoot | (secret) | Email: SMTP username. Gmail: your full Gmail address. SendGrid: apikey. Resend: resend. Brevo: the login shown on its SMTP page. |
| `DEFAULT_LOCALE` | Chatwoot | en | Default interface language, e.g. en, fr, es, de, pt_BR. |
| `SECRET_KEY_BASE` | Chatwoot | (secret) | - |
| `INSTALLATION_ENV` | Chatwoot | docker | - |
| `MAILER_SENDER_EMAIL` | Chatwoot | - | Email: the "from" address, e.g. Support <you@gmail.com>. With Gmail, use your own Gmail address or a verified alias; with other providers, an address or domain they have verified. |
| `SMTP_AUTHENTICATION` | Chatwoot | login | Email: login for most providers, plain for some. |
| `ENABLE_ACCOUNT_SIGNUP` | Chatwoot | false | false: only people you invite get accounts. Set true to let anyone sign up from the login page. |
| `ACTIVE_STORAGE_SERVICE` | Chatwoot | local | - |
| `GOOGLE_OAUTH_CLIENT_ID` | Chatwoot | - | Optional, for "Sign in with Google": the OAuth client ID from Google Cloud (web application). Add https://<your Chatwoot domain>/omniauth/google_oauth2/callback as an authorized redirect URI. |
| `SMTP_ENABLE_STARTTLS_AUTO` | Chatwoot | true | Email: keep true for port 587. |
| `GOOGLE_OAUTH_CLIENT_SECRET` | Chatwoot | (secret) | Optional, for "Sign in with Google": the matching client secret. |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `./run.sh Ly8gT25lLXRpbWUgc2V0dXAgZm9yIHRoZSAiQ2hhdHdvb3QgKHcvIGVtYWlsIHNldHVwKSIgdGVtcGxhdGUsIHJ1biBhcyBhIFJhaWx3YXkgRnVuY3Rpb24gKGdoY3IuaW8vcmFpbHdheWFwcC9mdW5jdGlvbi1idW4pLgovLyBDcmVhdGVzIHRoZSBDaGF0d29vdCBhZG1pbiBmcm9tIHRoZSBkZXBsb3kgZm9ybSwgc28gbm9ib2R5IHdobyBvcGVucyB0aGUgVVJMIGZpcnN0IGNhbiBjbGFpbSB0aGUgaW5zdGFuY2UuCi8vIFNhZmUgdG8gcnVuIGFnYWluOiBpZiBhbiBhZG1pbiBleGlzdHMgaXQgb25seSBjaGVja3MgdGhlIGxvZ2luLiBPbiBhbnkgZmFpbHVyZSBpdCBsb2dzIHRoZSBtYW51YWwgcm91dGUgYW5kIGV4aXRzIDAsCi8vIHNvIGEgc2V0dXAgcHJvYmxlbSBuZXZlciBmYWlscyB0aGUgZGVwbG95LgovLyBBZG1pbiBwYXJ0IG9mIHRlbXBsYXRlcy9jaGF0d29vdC13aGF0c2FwcC9zZXR1cC9pbmRleC50cywgd2l0aG91dCBXQUhBLgovLyBCdWlsZCB0aGUgdGVtcGxhdGUncyBzdGFydCBjb21tYW5kIGZyb20gdGhpcyBmaWxlOiAiLi9ydW4uc2ggIiArIGJhc2U2NChmaWxlKS4KLy8KLy8gVmFyaWFibGVzOiBDSEFUV09PVF9VUkwsIEFETUlOX0VNQUlMLCBBRE1JTl9QQVNTV09SRCwgQURNSU5fTkFNRSwgQUNDT1VOVF9OQU1FLgoKY29uc3QgQ1cgPSAocHJvY2Vzcy5lbnYuQ0hBVFdPT1RfVVJMID8/ICcnKS5yZXBsYWNlKC9cLyQvLCAnJyk7CmNvbnN0IEVNQUlMID0gKHByb2Nlc3MuZW52LkFETUlOX0VNQUlMID8/ICcnKS50cmltKCk7CmNvbnN0IFBBU1NXT1JEID0gcHJvY2Vzcy5lbnYuQURNSU5fUEFTU1dPUkQgPz8gJyc7CmNvbnN0IE5BTUUgPSBwcm9jZXNzLmVudi5BRE1JTl9OQU1FIHx8ICdBZG1pbic7CmNvbnN0IEFDQ09VTlQgPSBwcm9jZXNzLmVudi5BQ0NPVU5UX05BTUUgfHwgJ1N1cHBvcnQnOwoKY29uc3QgbG9nID0gKG1zZzogc3RyaW5nKSA9PiBjb25zb2xlLmxvZyhgW3NldHVwXSAke21zZ31gKTsKY29uc3Qgc2xlZXAgPSAobXM6IG51bWJlcikgPT4gbmV3IFByb21pc2UoKHIpID0+IHNldFRpbWVvdXQociwgbXMpKTsKLy8gRXhpdCAwIG9uIGZhaWx1cmUgdG9vLCBzbyBhIHNldHVwIHByb2JsZW0gbmV2ZXIgbWFya3MgdGhlIGRlcGxveSBhcyBmYWlsZWQ7IHRoZSBsb2cgc2F5cyBob3cgdG8gZmluaXNoIGJ5IGhhbmQuCmNvbnN0IHN0b3AgPSAobXNnOiBzdHJpbmcsIG1hbnVhbCA9IHRydWUpOiBuZXZlciA9PiB7CiAgbG9nKG1zZyk7CiAgaWYgKG1hbnVhbCkgbG9nKGBUbyBmaW5pc2ggYnkgaGFuZCwgb3BlbiAke0NXIHx8ICd5b3VyIENoYXR3b290IFVSTCd9IHJpZ2h0IGF3YXkgYW5kIGNyZWF0ZSB0aGUgYWRtaW4gYWNjb3VudCBvbiBDaGF0d29vdCdzIHNldHVwIHBhZ2U6IHVudGlsIGFuIGFkbWluIGV4aXN0cywgd2hvZXZlciBvcGVucyB0aGUgVVJMIGZpcnN0IGNhbiBjcmVhdGUgaXQuYCk7CiAgcHJvY2Vzcy5leGl0KDApOwp9OwoKYXN5bmMgZnVuY3Rpb24gd2FpdEZvcih1cmw6IHN0cmluZywgbmFtZTogc3RyaW5nKSB7CiAgZm9yIChsZXQgaSA9IDA7IGkgPCA5MDsgaSsrKSB7CiAgICB0cnkgeyBpZiAoKGF3YWl0IGZldGNoKHVybCkpLm9rKSByZXR1cm4gbG9nKGAke25hbWV9IGlzIHVwYCk7IH0gY2F0Y2gge30KICAgIGF3YWl0IHNsZWVwKDEwXzAwMCk7CiAgfQogIHN0b3AoYCR7bmFtZX0gZGlkIG5vdCBjb21lIHVwIHdpdGhpbiAxNSBtaW51dGVzICgke3VybH0pYCk7Cn0KCmlmICghQ1cgfHwgIUVNQUlMIHx8ICFQQVNTV09SRCkgc3RvcCgnbWlzc2luZyBDSEFUV09PVF9VUkwsIEFETUlOX0VNQUlMIG9yIEFETUlOX1BBU1NXT1JEJyk7Ci8vIENoYXR3b290J3MgcGFzc3dvcmQgcnVsZXMgKGRldmlzZS1zZWN1cmVfcGFzc3dvcmQpOiA2KyBjaGFyYWN0ZXJzLCBhbiB1cHBlcmNhc2UgbGV0dGVyLCBhIGxvd2VyY2FzZSBsZXR0ZXIsIGEgbnVtYmVyLCBhIHN5bWJvbC4KY29uc3QgUlVMRVMgPSAnYXQgbGVhc3QgNiBjaGFyYWN0ZXJzLCB3aXRoIGFuIHVwcGVyY2FzZSBsZXR0ZXIsIGEgbG93ZXJjYXNlIGxldHRlciwgYSBudW1iZXIgYW5kIGEgc3ltYm9sIHN1Y2ggYXMgISBAICMgJCAlJzsKY29uc3QgRklYID0gJ0NoYW5nZSBBRE1JTl9QQVNTV09SRCBpbiB0aGUgU2V0dXAgc2VydmljZVwncyBWYXJpYWJsZXMgYW5kIHJlZGVwbG95IFNldHVwLic7CmlmIChQQVNTV09SRC5sZW5ndGggPCA2IHx8ICEvW0EtWl0vLnRlc3QoUEFTU1dPUkQpIHx8ICEvW2Etel0vLnRlc3QoUEFTU1dPUkQpIHx8ICEvXGQvLnRlc3QoUEFTU1dPUkQpIHx8ICEvW15BLVphLXowLTldLy50ZXN0KFBBU1NXT1JEKSkgewogIHN0b3AoYEFETUlOX1BBU1NXT1JEIGlzIHRvbyB3ZWFrIGZvciBDaGF0d29vdDogaXQgbmVlZHMgJHtSVUxFU30uICR7RklYfWApOwp9CmF3YWl0IHdhaXRGb3IoYCR7Q1d9L2FwaWAsICdDaGF0d29vdCcpOwoKLy8gMS4gQ2hhdHdvb3QgYWRtaW46IENoYXR3b290J3MgZmlyc3QtcnVuIHBhZ2UgY3JlYXRlcyBpdCwgY29uZmlybWVkLCB3aXRoIG5vIGVtYWlsIG5lZWRlZC4gSXQgYW5zd2VycyAyMDAgb25seQovLyAgICB3aGlsZSBubyBhZG1pbiBleGlzdHM7IGFmdGVyd2FyZHMgaXQgcmVkaXJlY3RzLCBhbmQgQ2hhdHdvb3QgcmVmdXNlcyB0byBjcmVhdGUgYW5vdGhlciBvbmUgdGhlcmUuCmxldCBjcmVhdGVkQWRtaW4gPSBmYWxzZTsKbGV0IHJlcyA9IGF3YWl0IGZldGNoKGAke0NXfS9pbnN0YWxsYXRpb24vb25ib2FyZGluZ2AsIHsgcmVkaXJlY3Q6ICdtYW51YWwnIH0pOwppZiAocmVzLnN0YXR1cyA9PT0gMjAwKSB7CiAgY29uc3QgcmF3OiBzdHJpbmdbXSA9IChyZXMuaGVhZGVycyBhcyBhbnkpLmdldFNldENvb2tpZT8uKCkgPz8gKHJlcy5oZWFkZXJzLmdldCgnc2V0LWNvb2tpZScpID8/ICcnKS5zcGxpdCgvLCg/PVteO10rPSkvKTsKICBjb25zdCBjb29raWUgPSByYXcubWFwKChjKSA9PiBjLnNwbGl0KCc7JylbMF0udHJpbSgpKS5maWx0ZXIoQm9vbGVhbikuam9pbignOyAnKTsKICBjb25zdCB0b2tlbiA9IChhd2FpdCByZXMudGV4dCgpKS5tYXRjaCgvbmFtZT0iYXV0aGVudGljaXR5X3Rva2VuIiB2YWx1ZT0iKFteIl0rKSIvKT8uWzFdOwogIGlmICghdG9rZW4pIHN0b3AoJ2NvdWxkIG5vdCByZWFkIHRoZSBDaGF0d29vdCBzZXR1cCBmb3JtJyk7CiAgcmVzID0gYXdhaXQgZmV0Y2goYCR7Q1d9L2luc3RhbGxhdGlvbi9vbmJvYXJkaW5nYCwgewogICAgbWV0aG9kOiAnUE9TVCcsIHJlZGlyZWN0OiAnbWFudWFsJywKICAgIGhlYWRlcnM6IHsgY29va2llLCAnY29udGVudC10eXBlJzogJ2FwcGxpY2F0aW9uL3gtd3d3LWZvcm0tdXJsZW5jb2RlZCcgfSwKICAgIGJvZHk6IG5ldyBVUkxTZWFyY2hQYXJhbXMoeyBhdXRoZW50aWNpdHlfdG9rZW46IHRva2VuISwgJ3VzZXJbbmFtZV0nOiBOQU1FLCAndXNlcltjb21wYW55XSc6IEFDQ09VTlQsICd1c2VyW2VtYWlsXSc6IEVNQUlMLCAndXNlcltwYXNzd29yZF0nOiBQQVNTV09SRCB9KSwKICB9KTsKICBpZiAocmVzLnN0YXR1cyAhPT0gMzAyIHx8IChyZXMuaGVhZGVycy5nZXQoJ2xvY2F0aW9uJykgPz8gJycpLmluY2x1ZGVzKCdvbmJvYXJkaW5nJykpIHN0b3AoYGNyZWF0aW5nIHRoZSBDaGF0d29vdCBhZG1pbiBmYWlsZWQgKEhUVFAgJHtyZXMuc3RhdHVzfSlgKTsKICBjcmVhdGVkQWRtaW4gPSB0cnVlOwogIGxvZyhgY3JlYXRlZCB0aGUgQ2hhdHdvb3QgYWRtaW4gJHtFTUFJTH1gKTsKfSBlbHNlIHsKICBsb2coJ0NoYXR3b290IGFscmVhZHkgaGFzIGFuIGFkbWluJyk7Cn0KCi8vIDIuIENoZWNrIHRoZSBsb2dpbiB3b3Jrcy4KcmVzID0gYXdhaXQgZmV0Y2goYCR7Q1d9L2F1dGgvc2lnbl9pbmAsIHsgbWV0aG9kOiAnUE9TVCcsIGhlYWRlcnM6IHsgJ2NvbnRlbnQtdHlwZSc6ICdhcHBsaWNhdGlvbi9qc29uJyB9LCBib2R5OiBKU09OLnN0cmluZ2lmeSh7IGVtYWlsOiBFTUFJTCwgcGFzc3dvcmQ6IFBBU1NXT1JEIH0pIH0pOwovLyBDaGF0d29vdCdzIHNldHVwIHBhZ2UgYW5zd2VycyBhIHJlZnVzZWQgcGFzc3dvcmQgd2l0aCBhIHJlZGlyZWN0IHRvbywgc28gYSBmYWlsZWQgc2lnbi1pbiByaWdodCBhZnRlciBpdCBtZWFucyBDaGF0d29vdCByZWZ1c2VkIGl0LgppZiAoIXJlcy5vayAmJiBjcmVhdGVkQWRtaW4pIHN0b3AoYENoYXR3b290IGRpZCBub3QgYWNjZXB0IEFETUlOX1BBU1NXT1JEOyBpdCBuZWVkcyAke1JVTEVTfS4gJHtGSVh9YCk7CmlmICghcmVzLm9rKSBzdG9wKGBjYW5ub3Qgc2lnbiBpbiB0byBDaGF0d29vdCBhcyAke0VNQUlMfSAocGFzc3dvcmQgY2hhbmdlZCwgb3IgYSBkaWZmZXJlbnQgYWRtaW4gZXhpc3RzKTsgbm90aGluZyBlbHNlIHRvIGRvYCwgZmFsc2UpOwpsb2coYERvbmUuIExvZyBpbiBhdCAke0NXfSBhcyAke0VNQUlMfSB3aXRoIHRoZSBwYXNzd29yZCBmcm9tIHRoZSBkZXBsb3kgZm9ybS5gKTsKcHJvY2Vzcy5leGl0KDApOwo=`
- **Start command:** `/bin/sh -c "rm -f /app/tmp/pids/server.pid; until pg_isready -q -h $PGHOST -p $PGPORT; do sleep 2; done; bundle exec rails db:chatwoot_prepare || exit 1; bundle exec sidekiq -C config/sidekiq.yml & S=$!; bundle exec rails s -b 0.0.0.0 -p $PORT & R=$!; trap 'kill -TERM $S $R; wait; exit 0' TERM INT; while kill -0 $S && kill -0 $R; do sleep 5; done; kill -TERM $S $R; wait; exit 1"`
- **Healthcheck:** `/api`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/chatwoot-w-email-setup)
