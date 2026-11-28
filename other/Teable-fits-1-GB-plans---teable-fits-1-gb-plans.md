# Deploy Teable (fits 1 GB plans) on Railway

Teable community edition that runs in 1 GB, with your admin set on deploy.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/teable-fits-1-gb-plans)

## About

Teable is an open-source, Airtable-like database built on Postgres. This template runs it in 1 GB of memory, where the most-deployed Teable template crashes, and makes you the only admin.

![Teable on Railway](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@b2b036f2c867c7709b2c1f8109483c73d90e7707/teable/banner.png)

You get Teable's community edition, Postgres and Redis, with every key generated per deploy. Deploy with your email and a password: a Setup service makes that your admin account and turns off public sign-up. Log in at your Teable URL, then invite teammates by email from a space.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Setup | `ghcr.io/railwayapp/function-bun:1.3.0` | Worker |
| Teable | `ghcr.io/teableio/teable-community:release.2026-11-26T03-09-42Z.1729` | Web service |
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `ADMIN_EMAIL` | Setup | - | Your email address. It becomes your Teable admin login. |
| `ADMIN_PASSWORD` | Setup | (secret) | Choose your Teable admin password: at least 8 characters, with a letter and a number. |
| `PORT` | Teable | 3000 | - |
| `SECRET_KEY` | Teable | (secret) | - |
| `BACKEND_CACHE_PROVIDER` | Teable | redis | - |
| `BACKEND_ACCESS_TOKEN_ENCRYPTION_IV` | Teable | (secret) | - |
| `pnpm_config_verify_deps_before_run` | Teable | false | - |
| `BACKEND_ACCESS_TOKEN_ENCRYPTION_KEY` | Teable | (secret) | - |
| `REDISPORT` | Redis | 6379 | - |
| `REDISUSER` | Redis | default | - |
| `REDISPASSWORD` | Redis | (secret) | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |

## Configuration

- **Start command:** `./run.sh Ly8gT25lLXRpbWUgc2V0dXAgZm9yIHRoZSAiVGVhYmxlIChmaXRzIDEgR0IgcGxhbnMpIiB0ZW1wbGF0ZSwgcnVuIGFzIGEgUmFpbHdheSBGdW5jdGlvbiAoZ2hjci5pby9yYWlsd2F5YXBwL2Z1bmN0aW9uLWJ1bikuCi8vIFRlYWJsZSBtYWtlcyB0aGUgZmlyc3QgYWNjb3VudCB0aGF0IHNpZ25zIHVwIHRoZSBpbnN0YW5jZSBhZG1pbiwgc28gU2V0dXAgY3JlYXRlcyB0aGF0IGFjY291bnQgZnJvbSB0aGUgZGVwbG95IGZvcm0KLy8gYXMgc29vbiBhcyBUZWFibGUgYW5zd2VycywgdGhlbiB0dXJucyBvZmYgcHVibGljIHNpZ24tdXAuIFRlYW1tYXRlcyBqb2luIGJ5IGludml0YXRpb24uCi8vIFNhZmUgdG8gcnVuIGFnYWluOiB3aGVuIHRoZSBhZG1pbiBhbHJlYWR5IGV4aXN0cyBpdCBvbmx5IGNoZWNrcyB0aGUgc2lnbi1pbiBhbmQgY2hhbmdlcyBub3RoaW5nLgovLyBCdWlsZCB0aGUgdGVtcGxhdGUncyBzdGFydCBjb21tYW5kIGZyb20gdGhpcyBmaWxlOiAiLi9ydW4uc2ggIiArIGJhc2U2NChmaWxlKS4KLy8KLy8gVmFyaWFibGVzOiBURUFCTEVfVVJMLCBBRE1JTl9FTUFJTCwgQURNSU5fUEFTU1dPUkQuCgpjb25zdCBURUFCTEUgPSAocHJvY2Vzcy5lbnYuVEVBQkxFX1VSTCA/PyAnJykucmVwbGFjZSgvXC8kLywgJycpOwpjb25zdCBFTUFJTCA9IChwcm9jZXNzLmVudi5BRE1JTl9FTUFJTCA/PyAnJykudHJpbSgpOwpjb25zdCBQQVNTV09SRCA9IHByb2Nlc3MuZW52LkFETUlOX1BBU1NXT1JEID8/ICcnOwoKY29uc3QgbG9nID0gKG1zZzogc3RyaW5nKSA9PiBjb25zb2xlLmxvZyhgW3NldHVwXSAke21zZ31gKTsKY29uc3Qgc2xlZXAgPSAobXM6IG51bWJlcikgPT4gbmV3IFByb21pc2UoKHIpID0+IHNldFRpbWVvdXQociwgbXMpKTsKLy8gRXhpdCAwIG9uIGZhaWx1cmUgdG9vLCBzbyBhIHNldHVwIHByb2JsZW0gbmV2ZXIgbWFya3MgdGhlIGRlcGxveSBhcyBmYWlsZWQ7IHRoZSBsb2cgc2F5cyBob3cgdG8gZmluaXNoIGJ5IGhhbmQuCmNvbnN0IHN0b3AgPSAobXNnOiBzdHJpbmcpOiBuZXZlciA9PiB7IGxvZyhtc2cpOyBwcm9jZXNzLmV4aXQoMCk7IH07CmNvbnN0IGFwaSA9IChwYXRoOiBzdHJpbmcsIGluaXQ6IFJlcXVlc3RJbml0ID0ge30pID0+CiAgZmV0Y2goYCR7VEVBQkxFfS9hcGkke3BhdGh9YCwgeyAuLi5pbml0LCBoZWFkZXJzOiB7ICdjb250ZW50LXR5cGUnOiAnYXBwbGljYXRpb24vanNvbicsIC4uLihpbml0LmhlYWRlcnMgPz8ge30pIH0gfSk7CmNvbnN0IGNvb2tpZU9mID0gKHJlczogUmVzcG9uc2UpID0+IHsKICBjb25zdCByYXc6IHN0cmluZ1tdID0gKHJlcy5oZWFkZXJzIGFzIGFueSkuZ2V0U2V0Q29va2llPy4oKSA/PyAocmVzLmhlYWRlcnMuZ2V0KCdzZXQtY29va2llJykgPz8gJycpLnNwbGl0KC8sKD89W147XSs9KS8pOwogIHJldHVybiByYXcubWFwKChjKSA9PiBjLnNwbGl0KCc7JylbMF0udHJpbSgpKS5maWx0ZXIoQm9vbGVhbikuam9pbignOyAnKTsKfTsKY29uc3QgcmVhc29uID0gYXN5bmMgKHJlczogUmVzcG9uc2UpID0+IHsKICBjb25zdCB0ZXh0ID0gYXdhaXQgcmVzLnRleHQoKTsKICB0cnkgeyByZXR1cm4gSlNPTi5wYXJzZSh0ZXh0KS5tZXNzYWdlID8/IHRleHQ7IH0gY2F0Y2ggeyByZXR1cm4gdGV4dC5zbGljZSgwLCAyMDApOyB9Cn07CgppZiAoIVRFQUJMRSB8fCAhRU1BSUwgfHwgIVBBU1NXT1JEKSBzdG9wKCdtaXNzaW5nIFRFQUJMRV9VUkwsIEFETUlOX0VNQUlMIG9yIEFETUlOX1BBU1NXT1JEJyk7Ci8vIFRlYWJsZSdzIHNpZ24tdXAgcnVsZSAoc2lnbnVwUGFzc3dvcmRTY2hlbWEpOiBhdCBsZWFzdCA4IGNoYXJhY3RlcnMsIHdpdGggYSBsZXR0ZXIgYW5kIGEgbnVtYmVyLgpjb25zdCBGSVggPSAnQ2hhbmdlIEFETUlOX1BBU1NXT1JEIGluIHRoZSBTZXR1cCBzZXJ2aWNlXCdzIFZhcmlhYmxlcyBhbmQgcmVkZXBsb3kgU2V0dXAuJzsKaWYgKFBBU1NXT1JELmxlbmd0aCA8IDggfHwgIS9bYS16XS9pLnRlc3QoUEFTU1dPUkQpIHx8ICEvXGQvLnRlc3QoUEFTU1dPUkQpKSB7CiAgc3RvcChgQURNSU5fUEFTU1dPUkQgaXMgdG9vIHdlYWsgZm9yIFRlYWJsZTogaXQgbmVlZHMgYXQgbGVhc3QgOCBjaGFyYWN0ZXJzLCB3aXRoIGEgbGV0dGVyIGFuZCBhIG51bWJlci4gJHtGSVh9YCk7Cn0KCi8vIENoZWNrIG9mdGVuOiB1bnRpbCB0aGUgYWRtaW4gZXhpc3RzLCB0aGUgZmlyc3QgcGVyc29uIHRvIHNpZ24gdXAgb24gVGVhYmxlJ3MgcGFnZSB3b3VsZCBiZWNvbWUgdGhlIGFkbWluLgpsZXQgdXAgPSBmYWxzZTsKZm9yIChsZXQgaSA9IDA7IGkgPCA0NTAgJiYgIXVwOyBpKyspIHsKICB0cnkgeyB1cCA9IChhd2FpdCBmZXRjaChgJHtURUFCTEV9L2hlYWx0aGApKS5vazsgfSBjYXRjaCB7fQogIGlmICghdXApIGF3YWl0IHNsZWVwKDJfMDAwKTsKfQppZiAoIXVwKSBzdG9wKGBUZWFibGUgZGlkIG5vdCBjb21lIHVwIHdpdGhpbiAxNSBtaW51dGVzICgke1RFQUJMRX0vaGVhbHRoKS4gUmVkZXBsb3kgU2V0dXAgb25jZSBUZWFibGUgaXMgb25saW5lLmApOwpsb2coJ1RlYWJsZSBpcyB1cCcpOwoKLy8gMS4gVGhlIGFkbWluOiB0aGUgZmlyc3QgYWNjb3VudCBUZWFibGUgY3JlYXRlcy4KbGV0IHJlcyA9IGF3YWl0IGFwaSgnL2F1dGgvc2lnbnVwJywgeyBtZXRob2Q6ICdQT1NUJywgYm9keTogSlNPTi5zdHJpbmdpZnkoeyBlbWFpbDogRU1BSUwsIHBhc3N3b3JkOiBQQVNTV09SRCB9KSB9KTsKaWYgKHJlcy5vaykgewogIGNvbnN0IHVzZXI6IGFueSA9IGF3YWl0IHJlcy5qc29uKCk7CiAgaWYgKCF1c2VyLmlzQWRtaW4pIHsKICAgIHN0b3AoYGNyZWF0ZWQgJHtFTUFJTH0sIGJ1dCBzb21lb25lIGVsc2Ugc2lnbmVkIHVwIGZpcnN0IGFuZCBpcyB0aGUgYWRtaW4uIFRvIHN0YXJ0IG92ZXIsIGRlbGV0ZSB0aGlzIHByb2plY3QgYW5kIGRlcGxveSB0aGUgdGVtcGxhdGUgYWdhaW4uYCk7CiAgfQogIGxvZyhgY3JlYXRlZCB0aGUgVGVhYmxlIGFkbWluICR7RU1BSUx9YCk7CiAgLy8gMi4gUHVibGljIHNpZ24tdXAgb2ZmLCBzbyBub2JvZHkgZWxzZSBjYW4gY3JlYXRlIGFuIGFjY291bnQuIEludml0ZWQgdGVhbW1hdGVzIGNhbiBzdGlsbCBjcmVhdGUgdGhlaXJzLgogIHJlcyA9IGF3YWl0IGFwaSgnL2FkbWluL3NldHRpbmcnLCB7IG1ldGhvZDogJ1BBVENIJywgaGVhZGVyczogeyBjb29raWU6IGNvb2tpZU9mKHJlcykgfSwgYm9keTogSlNPTi5zdHJpbmdpZnkoeyBkaXNhbGxvd1NpZ25VcDogdHJ1ZSB9KSB9KTsKICBpZiAoIXJlcy5vaykgc3RvcChgY291bGQgbm90IHR1cm4gb2ZmIHB1YmxpYyBzaWduLXVwIChIVFRQICR7cmVzLnN0YXR1c306ICR7YXdhaXQgcmVhc29uKHJlcyl9KS4gVHVybiBpdCBvZmYgaW4gVGVhYmxlOiBTeXN0ZW0gQWRtaW4sIFNldHRpbmdzLCAiQWxsb3cgY3JlYXRpbmcgbmV3IGFjY291bnRzIi5gKTsKICBsb2coJ3R1cm5lZCBvZmYgcHVibGljIHNpZ24tdXA7IGludml0ZSB0ZWFtbWF0ZXMgZnJvbSBhIHNwYWNlXCdzIEludml0ZSBidXR0b24nKTsKfSBlbHNlIHsKICBjb25zdCBzaWdudXBFcnJvciA9IGF3YWl0IHJlYXNvbihyZXMpOwogIC8vIEFscmVhZHkgc2V0IHVwPyBUaGVuIHRoZSBhZG1pbiBjYW4gc2lnbiBpbiwgYW5kIHRoZXJlJ3Mgbm90aGluZyB0byBjaGFuZ2UuCiAgcmVzID0gYXdhaXQgYXBpKCcvYXV0aC9zaWduaW4nLCB7IG1ldGhvZDogJ1BPU1QnLCBib2R5OiBKU09OLnN0cmluZ2lmeSh7IGVtYWlsOiBFTUFJTCwgcGFzc3dvcmQ6IFBBU1NXT1JEIH0pIH0pOwogIGlmICghcmVzLm9rKSB7CiAgICBzdG9wKC9hbHJlYWR5IHJlZ2lzdGVyZWQvaS50ZXN0KHNpZ251cEVycm9yKQogICAgICA/IGAke0VNQUlMfSBhbHJlYWR5IGhhcyBhIFRlYWJsZSBhY2NvdW50IHdpdGggYSBkaWZmZXJlbnQgcGFzc3dvcmQgKGNoYW5nZWQgaW4gVGVhYmxlIHNpbmNlPyk7IG5vdGhpbmcgdG8gZG9gCiAgICAgIDogYGNvdWxkIG5vdCBjcmVhdGUgdGhlIGFkbWluOiAke3NpZ251cEVycm9yfWApOwogIH0KICBjb25zdCB1c2VyOiBhbnkgPSBhd2FpdCByZXMuanNvbigpOwogIGlmICghdXNlci5pc0FkbWluKSBzdG9wKGAke0VNQUlMfSBleGlzdHMgYnV0IGlzIG5vdCB0aGUgYWRtaW47IHNvbWVvbmUgZWxzZSBzaWduZWQgdXAgZmlyc3QuIFRvIHN0YXJ0IG92ZXIsIGRlbGV0ZSB0aGlzIHByb2plY3QgYW5kIGRlcGxveSB0aGUgdGVtcGxhdGUgYWdhaW4uYCk7CiAgbG9nKGAke0VNQUlMfSBpcyBhbHJlYWR5IHRoZSBhZG1pbjsgbm90aGluZyB0byBkb2ApOwp9CmxvZyhgRG9uZS4gTG9nIGluIGF0ICR7VEVBQkxFfSBhcyAke0VNQUlMfS5gKTsKcHJvY2Vzcy5leGl0KDApOwo=`
- **Start command:** `/bin/sh -c "L=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); if [ -n \"$L\" ] && [ \"$L\" != max ] && [ \"$L\" -lt 2147483648 ]; then export NODE_OPTIONS=\"--max-old-space-size=$((L / 1048576 * 5 / 8)) $NODE_OPTIONS\"; fi; echo \"NODE_OPTIONS=$NODE_OPTIONS\"; exec scripts/start.sh"`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/.assets`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/teable-fits-1-gb-plans)
