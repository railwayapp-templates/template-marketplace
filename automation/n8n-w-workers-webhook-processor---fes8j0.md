# Deploy n8n (w/ workers + webhook processor) on Railway

n8n with workers and a webhook processor. Test webhooks work, DB private.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fes8j0)

## About

n8n is a self-hosted workflow automation platform. This template gives webhooks their own service, so webhook traffic and heavy workflows don't slow down your editor, and the editor's test webhooks still work.

![n8n in queue mode on Railway](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@97f1a9a9aff615a39ad26a0afa0a3c8226bd820f/n8n-queue-mode/banner.png)

Five services come wired together with shared secrets; Postgres and Redis stay private. It idles at about 1.2 GB of memory. Deploy with your email and a password; a one-time Setup service makes them your owner login. Then sign in at the Primary URL.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Worker | `n8nio/n8n:2.50.9` | Worker |
| Webhook processor | `n8nio/n8n:2.50.9` | Web service |
| Redis | `redis:8.10.3` | Database |
| Primary | `n8nio/n8n:2.50.9` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Setup | `ghcr.io/railwayapp/function-bun:1.3.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Worker | 5678 | - |
| `DB_TYPE` | Worker | postgresdb | - |
| `EXECUTIONS_MODE` | Worker | queue | - |
| `DB_POSTGRESDB_USER` | Worker | (secret) | - |
| `DB_POSTGRESDB_PASSWORD` | Worker | (secret) | - |
| `N8N_RUNNERS_TASK_TIMEOUT` | Worker | 300 | - |
| `QUEUE_BULL_REDIS_PASSWORD` | Worker | (secret) | - |
| `QUEUE_BULL_REDIS_USERNAME` | Worker | (secret) | - |
| `QUEUE_HEALTH_CHECK_ACTIVE` | Worker | true | - |
| `QUEUE_BULL_REDIS_DUALSTACK` | Worker | true | - |
| `N8N_REINSTALL_MISSING_PACKAGES` | Worker | true | - |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | Worker | true | - |
| `N8N_COMPRESSION_NODE_MAX_ZIP_ENTRIES` | Worker | 5000 | - |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Worker | true | - |
| `N8N_COMPRESSION_NODE_MAX_DECOMPRESSED_SIZE_BYTES` | Worker | 2147483648 | - |
| `PORT` | Webhook processor | 5678 | - |
| `DB_TYPE` | Webhook processor | postgresdb | - |
| `N8N_PROXY_HOPS` | Webhook processor | 1 | - |
| `EXECUTIONS_MODE` | Webhook processor | queue | - |
| `DB_POSTGRESDB_USER` | Webhook processor | (secret) | - |
| `DB_POSTGRESDB_PASSWORD` | Webhook processor | (secret) | - |
| `N8N_RUNNERS_TASK_TIMEOUT` | Webhook processor | 300 | - |
| `QUEUE_BULL_REDIS_PASSWORD` | Webhook processor | (secret) | - |
| `QUEUE_BULL_REDIS_USERNAME` | Webhook processor | (secret) | - |
| `QUEUE_BULL_REDIS_DUALSTACK` | Webhook processor | true | - |
| `N8N_REINSTALL_MISSING_PACKAGES` | Webhook processor | true | - |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | Webhook processor | true | - |
| `N8N_COMPRESSION_NODE_MAX_ZIP_ENTRIES` | Webhook processor | 5000 | - |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Webhook processor | true | - |
| `N8N_COMPRESSION_NODE_MAX_DECOMPRESSED_SIZE_BYTES` | Webhook processor | 2147483648 | - |
| `REDISPORT` | Redis | 6379 | - |
| `REDISUSER` | Redis | default | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `REDISPORT_PRIVATE` | Redis | 6379 | - |
| `PORT` | Primary | 5678 | - |
| `DB_TYPE` | Primary | postgresdb | - |
| `N8N_PROXY_HOPS` | Primary | 1 | - |
| `EXECUTIONS_MODE` | Primary | queue | - |
| `DB_POSTGRESDB_USER` | Primary | (secret) | - |
| `DB_POSTGRESDB_PASSWORD` | Primary | (secret) | - |
| `N8N_RUNNERS_TASK_TIMEOUT` | Primary | 300 | - |
| `QUEUE_BULL_REDIS_PASSWORD` | Primary | (secret) | - |
| `QUEUE_BULL_REDIS_USERNAME` | Primary | (secret) | - |
| `QUEUE_BULL_REDIS_DUALSTACK` | Primary | true | - |
| `N8N_REINSTALL_MISSING_PACKAGES` | Primary | true | - |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | Primary | true | - |
| `N8N_DISABLE_PRODUCTION_MAIN_PROCESS` | Primary | true | - |
| `N8N_COMPRESSION_NODE_MAX_ZIP_ENTRIES` | Primary | 5000 | - |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | Primary | true | - |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Primary | true | - |
| `N8N_COMPRESSION_NODE_MAX_DECOMPRESSED_SIZE_BYTES` | Primary | 2147483648 | - |
| `POSTGRES_DB` | Postgres | n8n | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `PGPORT_PRIVATE` | Postgres | 5432 | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `ADMIN_EMAIL` | Setup | - | Your email address. It becomes your n8n owner login. |
| `ADMIN_PASSWORD` | Setup | (secret) | Choose your n8n owner password: 8 to 64 characters, with at least one number and one uppercase letter. |

## Configuration

- **Start command:** `n8n worker`
- **Healthcheck:** `/healthz/readiness`
- **Start command:** `n8n webhook`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `n8n start`
- **Start command:** `/bin/sh -c "unset PGPORT; docker-entrypoint.sh postgres --port=5432"`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `./run.sh Ly8gT25lLXRpbWUgc2V0dXAgZm9yIEF2Z1NvZnQncyBuOG4gdGVtcGxhdGVzLCBydW4gYXMgYSBSYWlsd2F5IEZ1bmN0aW9uIChnaGNyLmlvL3JhaWx3YXlhcHAvZnVuY3Rpb24tYnVuKS4KLy8gbjhuIGdpdmVzIGl0cyBvd25lciBhY2NvdW50IHRvIHdob2V2ZXIgb3BlbnMgaXQgZmlyc3QsIHNvIHRoaXMgY3JlYXRlcyB0aGUgb3duZXIgZnJvbSBBRE1JTl9FTUFJTCBhbmQgQURNSU5fUEFTU1dPUkQKLy8gKHRoZSBkZXBsb3kgZm9ybSkgYXMgc29vbiBhcyBuOG4gaXMgcmVhZHkuIFNhZmUgdG8gcnVuIGFnYWluOiBvbmNlIGFuIG93bmVyIGV4aXN0cywgaXQgb25seSBjaGVja3MgdGhhdCB0aGUgbG9naW4gd29ya3MuCi8vIFRoZSBzYW1lIGZpbGUgaXMgaW4gdGVtcGxhdGVzL244bi1xdWV1ZS1tb2RlL3NldHVwIGFuZCB0ZW1wbGF0ZXMvbjhuLXdvcmtlcnMvc2V0dXA7IGtlZXAgdGhlbSBpZGVudGljYWwuCi8vIEJ1aWxkIHRoZSB0ZW1wbGF0ZSdzIHN0YXJ0IGNvbW1hbmQgZnJvbSB0aGlzIGZpbGU6ICIuL3J1bi5zaCAiICsgYmFzZTY0KGZpbGUpLgovLwovLyBWYXJpYWJsZXM6IE44Tl9VUkwsIEFETUlOX0VNQUlMLCBBRE1JTl9QQVNTV09SRC4KCmNvbnN0IE44TiA9IChwcm9jZXNzLmVudi5OOE5fVVJMID8/ICcnKS5yZXBsYWNlKC9cLyQvLCAnJyk7Ci8vIG44biBzYXZlcyB0aGUgb3duZXIncyBlbWFpbCBpbiBsb3dlcmNhc2UsIGFuZCBzaWduLWluIG1hdGNoZXMgaXQgZXhhY3RseS4KY29uc3QgRU1BSUwgPSAocHJvY2Vzcy5lbnYuQURNSU5fRU1BSUwgPz8gJycpLnRyaW0oKS50b0xvd2VyQ2FzZSgpOwpjb25zdCBQQVNTV09SRCA9IHByb2Nlc3MuZW52LkFETUlOX1BBU1NXT1JEID8/ICcnOwoKY29uc3QgbG9nID0gKG1zZzogc3RyaW5nKSA9PiBjb25zb2xlLmxvZyhgW3NldHVwXSAke21zZ31gKTsKY29uc3Qgc2xlZXAgPSAobXM6IG51bWJlcikgPT4gbmV3IFByb21pc2UoKHIpID0+IHNldFRpbWVvdXQociwgbXMpKTsKY29uc3QgRklYID0gJ0NoYW5nZSBpdCBpbiB0aGUgU2V0dXAgc2VydmljZVwncyBWYXJpYWJsZXMgYW5kIHJlZGVwbG95IFNldHVwLic7CmNvbnN0IE1BTlVBTCA9IGBUbyBmaW5pc2ggYnkgaGFuZCwgb3BlbiAke044TiB8fCAndGhlIFByaW1hcnkgc2VydmljZVwncyBVUkwnfSBub3cgYW5kIGNyZWF0ZSB0aGUgb3duZXIgYWNjb3VudCBvbiBuOG4ncyBzZXR1cCBwYWdlOiB1bnRpbCBhbiBvd25lciBleGlzdHMsIHdob2V2ZXIgb3BlbnMgbjhuIGZpcnN0IGNhbiBjcmVhdGUgaXQuYDsKLy8gRXhpdCAwIG9uIGZhaWx1cmUgdG9vLCBzbyBhIHNldHVwIHByb2JsZW0gbmV2ZXIgbWFya3MgdGhlIGRlcGxveSBhcyBmYWlsZWQ7IHRoZSBsb2cgc2F5cyB3aGF0IHRvIGRvIGluc3RlYWQuCmNvbnN0IHN0b3AgPSAobXNnOiBzdHJpbmcsIG1hbnVhbCA9IHRydWUpOiBuZXZlciA9PiB7IGxvZyhtc2cpOyBpZiAobWFudWFsKSBsb2coTUFOVUFMKTsgcHJvY2Vzcy5leGl0KDApOyB9OwovLyBuOG4gdGllcyBpdHMgc2Vzc2lvbiBjb29raWUgdG8gYSBicm93c2VyIGlkIHNlbnQgd2l0aCBldmVyeSByZXF1ZXN0Lgpjb25zdCBCUk9XU0VSID0gY3J5cHRvLnJhbmRvbVVVSUQoKTsKY29uc3QgbjhuID0gKHBhdGg6IHN0cmluZywgYm9keT86IHVua25vd24pID0+IGZldGNoKGAke044Tn0vcmVzdCR7cGF0aH1gLCB7CiAgbWV0aG9kOiBib2R5ID09PSB1bmRlZmluZWQgPyAnR0VUJyA6ICdQT1NUJywKICBoZWFkZXJzOiB7ICdjb250ZW50LXR5cGUnOiAnYXBwbGljYXRpb24vanNvbicsICdicm93c2VyLWlkJzogQlJPV1NFUiB9LAogIGJvZHk6IGJvZHkgPT09IHVuZGVmaW5lZCA/IHVuZGVmaW5lZCA6IEpTT04uc3RyaW5naWZ5KGJvZHkpLAp9KTsKY29uc3QgcmVhc29uID0gYXN5bmMgKHJlczogUmVzcG9uc2UpID0+IHsKICBjb25zdCB0ZXh0ID0gYXdhaXQgcmVzLnRleHQoKTsKICB0cnkgeyByZXR1cm4gSlNPTi5wYXJzZSh0ZXh0KS5tZXNzYWdlID8/IHRleHQ7IH0gY2F0Y2ggeyByZXR1cm4gdGV4dC5zbGljZSgwLCAyMDApOyB9Cn07CgppZiAoIU44TiB8fCAhRU1BSUwgfHwgIVBBU1NXT1JEKSBzdG9wKCdtaXNzaW5nIE44Tl9VUkwsIEFETUlOX0VNQUlMIG9yIEFETUlOX1BBU1NXT1JEJyk7Ci8vIG44biAyLjQ0J3Mgb3duIHJ1bGVzIChAbjhuL2FwaS10eXBlczogT3duZXJTZXR1cFJlcXVlc3REdG8sIHNjaGVtYXMvcGFzc3dvcmQuc2NoZW1hLnRzKS4KaWYgKCEvXlteXHNAXStAW15cc0BdK1wuW15cc0BdKyQvLnRlc3QoRU1BSUwpKSBzdG9wKGBBRE1JTl9FTUFJTCAiJHtFTUFJTH0iIGlzIG5vdCBhIHZhbGlkIGVtYWlsIGFkZHJlc3MuICR7RklYfWApOwpjb25zdCBSVUxFUyA9ICc4IHRvIDY0IGNoYXJhY3RlcnMsIHdpdGggYXQgbGVhc3Qgb25lIG51bWJlciBhbmQgb25lIHVwcGVyY2FzZSBsZXR0ZXInOwppZiAoUEFTU1dPUkQubGVuZ3RoIDwgOCB8fCBQQVNTV09SRC5sZW5ndGggPiA2NCB8fCAhL1xkLy50ZXN0KFBBU1NXT1JEKSB8fCAhL1tBLVpdLy50ZXN0KFBBU1NXT1JEKSkgewogIHN0b3AoYEFETUlOX1BBU1NXT1JEIGRvZXNuJ3QgbWVldCBuOG4ncyBydWxlczogaXQgbmVlZHMgJHtSVUxFU30uICR7RklYfWApOwp9CgovLyBXYWl0IGZvciBuOG4uIC9oZWFsdGh6IGFuc3dlcnMgd2hpbGUgbjhuIGlzIHN0aWxsIG1pZ3JhdGluZywgYmVmb3JlIC9yZXN0IGV4aXN0czsgL2hlYWx0aHovcmVhZGluZXNzIG9ubHkgb25jZSB0aGUKLy8gZGF0YWJhc2UgaXMgbWlncmF0ZWQgYW5kIG44biBoYXMgc3RhcnRlZC4gUG9sbCBvZnRlbjogdW50aWwgdGhlIG93bmVyIGV4aXN0cywgd2hvZXZlciBvcGVucyBuOG4gZmlyc3QgY2FuIGNsYWltIGl0Lgpmb3IgKGxldCBpID0gMDsgOyBpKyspIHsKICB0cnkgeyBpZiAoKGF3YWl0IGZldGNoKGAke044Tn0vaGVhbHRoei9yZWFkaW5lc3NgKSkub2spIGJyZWFrOyB9IGNhdGNoIHt9CiAgaWYgKGkgPj0gNDUwKSBzdG9wKGBuOG4gd2FzIG5vdCByZWFkeSB3aXRoaW4gMTUgbWludXRlcyAoJHtOOE59L2hlYWx0aHovcmVhZGluZXNzKS4gUmVkZXBsb3kgU2V0dXAgb25jZSBQcmltYXJ5IGlzIG9ubGluZS5gKTsKICBhd2FpdCBzbGVlcCgyXzAwMCk7Cn0KbG9nKCduOG4gaXMgcmVhZHknKTsKCi8vIERvZXMgbjhuIHN0aWxsIG5lZWQgYW4gb3duZXI/IFJldHJ5IGJyaWVmbHk6IHRoZSBBUEkgY2FuIGxhZyBiZWhpbmQgcmVhZGluZXNzLgpsZXQgb3BlbjogYm9vbGVhbiB8IHVuZGVmaW5lZDsKZm9yIChsZXQgaSA9IDA7IGkgPCAyNCAmJiBvcGVuID09PSB1bmRlZmluZWQ7IGkrKykgewogIHRyeSB7IG9wZW4gPSAoYXdhaXQgKGF3YWl0IG44bignL3NldHRpbmdzJykpLmpzb24oKSk/LmRhdGE/LnVzZXJNYW5hZ2VtZW50Py5zaG93U2V0dXBPbkZpcnN0TG9hZDsgfSBjYXRjaCB7fQogIGlmIChvcGVuID09PSB1bmRlZmluZWQpIGF3YWl0IHNsZWVwKDVfMDAwKTsKfQppZiAob3BlbiA9PT0gdW5kZWZpbmVkKSBzdG9wKCduOG4gaXMgcmVhZHksIGJ1dCBpdHMgQVBJIGRpZCBub3QgYW5zd2VyIHdpdGhpbiAyIG1pbnV0ZXMuIFJlZGVwbG95IFNldHVwLicpOwoKLy8gMS4gVGhlIG93bmVyLiBuOG4gcmVmdXNlcyBhIHNlY29uZCBvbmUgKCJJbnN0YW5jZSBvd25lciBhbHJlYWR5IHNldHVwIikuCmxldCBjcmVhdGVkID0gZmFsc2U7CmlmIChvcGVuKSB7CiAgbGV0IHJlcyA9IGF3YWl0IG44bignL293bmVyL3NldHVwJywgeyBlbWFpbDogRU1BSUwsIGZpcnN0TmFtZTogJ0FkbWluJywgbGFzdE5hbWU6ICdVc2VyJywgcGFzc3dvcmQ6IFBBU1NXT1JEIH0pOwogIGZvciAobGV0IGkgPSAwOyBpIDwgMTIgJiYgKHJlcy5zdGF0dXMgPT09IDQwNCB8fCByZXMuc3RhdHVzID09PSA1MDMpOyBpKyspIHsKICAgIGF3YWl0IHNsZWVwKDVfMDAwKTsKICAgIHJlcyA9IGF3YWl0IG44bignL293bmVyL3NldHVwJywgeyBlbWFpbDogRU1BSUwsIGZpcnN0TmFtZTogJ0FkbWluJywgbGFzdE5hbWU6ICdVc2VyJywgcGFzc3dvcmQ6IFBBU1NXT1JEIH0pOwogIH0KICBpZiAocmVzLm9rKSB7CiAgICBjcmVhdGVkID0gdHJ1ZTsKICAgIGxvZyhgY3JlYXRlZCB0aGUgbjhuIG93bmVyICR7RU1BSUx9YCk7CiAgfSBlbHNlIHsKICAgIGNvbnN0IHdoeSA9IGF3YWl0IHJlYXNvbihyZXMpOwogICAgaWYgKCEvYWxyZWFkeSBzZXR1cC9pLnRlc3Qod2h5KSkgc3RvcChgY3JlYXRpbmcgdGhlIG44biBvd25lciBmYWlsZWQgKEhUVFAgJHtyZXMuc3RhdHVzfTogJHt3aHl9KWApOwogIH0KfQppZiAoIWNyZWF0ZWQpIGxvZygnbjhuIGFscmVhZHkgaGFzIGFuIG93bmVyJyk7CgovLyAyLiBDaGVjayB0aGF0IHRoZSBvd25lciBjYW4gc2lnbiBpbiB3aXRoIHRoZSBkZXBsb3kgZm9ybSdzIGxvZ2luLgpjb25zdCByZXMgPSBhd2FpdCBuOG4oJy9sb2dpbicsIHsgZW1haWxPckxkYXBMb2dpbklkOiBFTUFJTCwgcGFzc3dvcmQ6IFBBU1NXT1JEIH0pOwppZiAoIXJlcy5vayAmJiBjcmVhdGVkKSBzdG9wKGB0aGUgb3duZXIgd2FzIGNyZWF0ZWQsIGJ1dCBzaWduaW5nIGluIGZhaWxlZCAoSFRUUCAke3Jlcy5zdGF0dXN9OiAke2F3YWl0IHJlYXNvbihyZXMpfSlgLCBmYWxzZSk7CmlmICghcmVzLm9rKSB7CiAgc3RvcChgY2Fubm90IHNpZ24gaW4gdG8gbjhuIGFzICR7RU1BSUx9OiBlaXRoZXIgdGhlIHBhc3N3b3JkIHdhcyBjaGFuZ2VkIGluIG44biAodGhlbiBub3RoaW5nIGlzIHdyb25nKSwgb3Igc29tZW9uZSBlbHNlIGNyZWF0ZWQgdGhlIG93bmVyIGZpcnN0ICh0aGVuIGRlbGV0ZSB0aGlzIHByb2plY3QgYW5kIGRlcGxveSB0aGUgdGVtcGxhdGUgYWdhaW4pLmAsIGZhbHNlKTsKfQpsb2coYERvbmUuIFNpZ24gaW4gYXQgJHtOOE59IGFzICR7RU1BSUx9IHdpdGggdGhlIHBhc3N3b3JkIGZyb20gdGhlIGRlcGxveSBmb3JtLmApOwpwcm9jZXNzLmV4aXQoMCk7Cg==`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/fes8j0)
