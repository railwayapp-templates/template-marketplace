# Deploy Flowise (w/ vector store) on Railway

Flowise with your admin login set on deploy and data kept in Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/flowise-w-vector-store)

## About

Flowise is an open-source visual builder for AI agents, chatbots and RAG. This template runs the official release with your admin account created on deploy, and a private Postgres that keeps your work and doubles as Flowise's vector store.

![Flowise with a built-in vector store](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@ba04713942d7782e33bc06e4d76f9e782a9f7605/flowise/banner.png)

Deploy with your email and a password: a Setup service creates your Flowise admin with them, so nobody else can claim the sign-up page. Flows, credentials and uploaded files survive redeploys. Sign in at your Flowise URL; the Postgres vector store works without a host or password to fill in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Flowise | `flowiseai/flowise:3.1.4` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Setup | `ghcr.io/railwayapp/function-bun:1.3.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Flowise | 3000 | - |
| `JWT_ISSUER` | Flowise | Flowise | - |
| `JWT_AUDIENCE` | Flowise | Flowise | - |
| `DATABASE_TYPE` | Flowise | postgres | - |
| `DATABASE_USER` | Flowise | (secret) | - |
| `DATABASE_PASSWORD` | Flowise | (secret) | - |
| `TOKEN_HASH_SECRET` | Flowise | (secret) | - |
| `JWT_AUTH_TOKEN_SECRET` | Flowise | (secret) | - |
| `EXPRESS_SESSION_SECRET` | Flowise | (secret) | - |
| `JWT_REFRESH_TOKEN_SECRET` | Flowise | (secret) | - |
| `POSTGRES_VECTORSTORE_USER` | Flowise | (secret) | - |
| `FLOWISE_SECRETKEY_OVERWRITE` | Flowise | (secret) | Encrypts the credentials (API keys) you save in Flowise. Keep a copy: if it changes, saved credentials can no longer be read. |
| `POSTGRES_RECORDMANAGER_USER` | Flowise | (secret) | - |
| `POSTGRES_VECTORSTORE_PASSWORD` | Flowise | (secret) | - |
| `POSTGRES_RECORDMANAGER_PASSWORD` | Flowise | (secret) | - |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `ADMIN_NAME` | Setup | Admin | Your name in Flowise. |
| `ADMIN_EMAIL` | Setup | - | Your email address. It becomes your Flowise admin login. |
| `ADMIN_PASSWORD` | Setup | (secret) | Choose your Flowise admin password: 8 to 128 characters, with an uppercase letter, a lowercase letter, a number and a symbol such as ! @ # $ %. |

## Configuration

- **Start command:** `/bin/sh -c "until nc -z $DATABASE_HOST $DATABASE_PORT; do echo Waiting for Postgres; sleep 2; done; exec flowise start"`
- **Healthcheck:** `/api/v1/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.flowise`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `./run.sh Ly8gT25lLXRpbWUgc2V0dXAgZm9yIHRoZSBGbG93aXNlIHRlbXBsYXRlLCBydW4gYXMgYSBSYWlsd2F5IEZ1bmN0aW9uIChnaGNyLmlvL3JhaWx3YXlhcHAvZnVuY3Rpb24tYnVuKS4KLy8gRmxvd2lzZSAzIGdpdmVzIGl0cyBvd25lciBhY2NvdW50IHRvIHdob2V2ZXIgc2lnbnMgdXAgZmlyc3QsIHNvIHRoaXMgY3JlYXRlcyBpdCBmcm9tIEFETUlOX0VNQUlMIGFuZCBBRE1JTl9QQVNTV09SRAovLyBhcyBzb29uIGFzIEZsb3dpc2UgaXMgdXAuIFNhZmUgdG8gcnVuIGFnYWluOiB3aGVuIGFuIGFjY291bnQgZXhpc3RzLCBpdCBvbmx5IGNoZWNrcyB0aGF0IHRoZSBhZG1pbiBjYW4gc2lnbiBpbi4KLy8gQnVpbGQgdGhlIHRlbXBsYXRlJ3Mgc3RhcnQgY29tbWFuZCBmcm9tIHRoaXMgZmlsZTogIi4vcnVuLnNoICIgKyBiYXNlNjQoZmlsZSkuCi8vCi8vIFZhcmlhYmxlczogRkxPV0lTRV9VUkwsIEFETUlOX0VNQUlMLCBBRE1JTl9QQVNTV09SRCwgQURNSU5fTkFNRS4KCmNvbnN0IFVSTCA9IChwcm9jZXNzLmVudi5GTE9XSVNFX1VSTCA/PyAnJykucmVwbGFjZSgvXC8kLywgJycpOwpjb25zdCBFTUFJTCA9IChwcm9jZXNzLmVudi5BRE1JTl9FTUFJTCA/PyAnJykudHJpbSgpOwpjb25zdCBQQVNTV09SRCA9IHByb2Nlc3MuZW52LkFETUlOX1BBU1NXT1JEID8/ICcnOwpjb25zdCBOQU1FID0gcHJvY2Vzcy5lbnYuQURNSU5fTkFNRSB8fCAnQWRtaW4nOwoKY29uc3QgbG9nID0gKG1zZzogc3RyaW5nKSA9PiBjb25zb2xlLmxvZyhgW3NldHVwXSAke21zZ31gKTsKY29uc3Qgc2xlZXAgPSAobXM6IG51bWJlcikgPT4gbmV3IFByb21pc2UoKHIpID0+IHNldFRpbWVvdXQociwgbXMpKTsKLy8gRXhpdCAwIG9uIGZhaWx1cmUgdG9vLCBzbyBhIHNldHVwIHByb2JsZW0gbmV2ZXIgbWFya3MgdGhlIGRlcGxveSBhcyBmYWlsZWQ7IHRoZSBsb2cgc2F5cyB3aGF0IHRvIGRvLgpjb25zdCBzdG9wID0gKG1zZzogc3RyaW5nKTogbmV2ZXIgPT4geyBsb2cobXNnKTsgcHJvY2Vzcy5leGl0KDApOyB9Owpjb25zdCBwb3N0ID0gKHBhdGg6IHN0cmluZywgYm9keTogdW5rbm93bikgPT4KICBmZXRjaChgJHtVUkx9JHtwYXRofWAsIHsgbWV0aG9kOiAnUE9TVCcsIGhlYWRlcnM6IHsgJ2NvbnRlbnQtdHlwZSc6ICdhcHBsaWNhdGlvbi9qc29uJyB9LCBib2R5OiBKU09OLnN0cmluZ2lmeShib2R5KSB9KTsKY29uc3QgcmVhc29uID0gYXN5bmMgKHJlczogUmVzcG9uc2UpID0+IHsKICBjb25zdCB0ZXh0ID0gYXdhaXQgcmVzLnRleHQoKTsKICB0cnkgeyByZXR1cm4gSlNPTi5wYXJzZSh0ZXh0KS5tZXNzYWdlID8/IHRleHQ7IH0gY2F0Y2ggeyByZXR1cm4gdGV4dC5zbGljZSgwLCAyMDApOyB9Cn07Cgpjb25zdCBGSVggPSAnQ2hhbmdlIGl0IGluIHRoZSBTZXR1cCBzZXJ2aWNlXCdzIFZhcmlhYmxlcyBhbmQgcmVkZXBsb3kgU2V0dXAuJzsKaWYgKCFVUkwgfHwgIUVNQUlMIHx8ICFQQVNTV09SRCkgc3RvcCgnbWlzc2luZyBGTE9XSVNFX1VSTCwgQURNSU5fRU1BSUwgb3IgQURNSU5fUEFTU1dPUkQnKTsKLy8gRmxvd2lzZSdzIG93biBydWxlcyAocGFja2FnZXMvc2VydmVyL3NyYy9lbnRlcnByaXNlL3V0aWxzL3ZhbGlkYXRpb24udXRpbC50cykuCmlmICghL15bYS16QS1aMC05Ll8lKy1dK0BbYS16QS1aMC05Li1dK1wuW2EtekEtWl17Mix9JC8udGVzdChFTUFJTCkgfHwgRU1BSUwubGVuZ3RoID4gMjU1KSBzdG9wKGBBRE1JTl9FTUFJTCAiJHtFTUFJTH0iIGlzIG5vdCBhIHZhbGlkIGVtYWlsIGFkZHJlc3MuICR7RklYfWApOwpjb25zdCBSVUxFUyA9ICc4IHRvIDEyOCBjaGFyYWN0ZXJzLCB3aXRoIGFuIHVwcGVyY2FzZSBsZXR0ZXIsIGEgbG93ZXJjYXNlIGxldHRlciwgYSBudW1iZXIgYW5kIGEgc3ltYm9sIHN1Y2ggYXMgISBAICMgJCAlJzsKaWYgKFBBU1NXT1JELmxlbmd0aCA+IDEyOCB8fCAhL14oPz0uKlthLXpdKSg/PS4qW0EtWl0pKD89LipcZCkoPz0uKlteYS16QS1aMC05XSkuezgsfSQvLnRlc3QoUEFTU1dPUkQpKSB7CiAgc3RvcChgQURNSU5fUEFTU1dPUkQgaXMgdG9vIHdlYWsgZm9yIEZsb3dpc2U6IGl0IG5lZWRzICR7UlVMRVN9LiBVbnRpbCBpdCBpcyBmaXhlZCwgYW55b25lIHdobyBvcGVucyBGbG93aXNlIGZpcnN0IGNhbiBjcmVhdGUgdGhlIGFjY291bnQuICR7RklYfWApOwp9CgovLyBXYWl0IGZvciBGbG93aXNlLiBQb2xsIG9mdGVuOiB1bnRpbCB0aGUgYWNjb3VudCBleGlzdHMsIGFueW9uZSB3aG8gb3BlbnMgdGhlIHNpZ24tdXAgcGFnZSBjb3VsZCBjbGFpbSBpdC4KZm9yIChsZXQgaSA9IDA7IDsgaSsrKSB7CiAgdHJ5IHsgaWYgKChhd2FpdCBmZXRjaChgJHtVUkx9L2FwaS92MS9waW5nYCkpLm9rKSBicmVhazsgfSBjYXRjaCB7fQogIGlmIChpID49IDMwMCkgc3RvcChgRmxvd2lzZSBkaWQgbm90IGNvbWUgdXAgd2l0aGluIDE1IG1pbnV0ZXMgKCR7VVJMfSlgKTsKICBhd2FpdCBzbGVlcCgzXzAwMCk7Cn0KbG9nKCdGbG93aXNlIGlzIHVwJyk7CgovLyAxLiBUaGUgb3duZXIgYWNjb3VudC4gRmxvd2lzZSdzIG9wZW4tc291cmNlIGVkaXRpb24gYWxsb3dzIG9uZSBvcmdhbml6YXRpb24sIHNvIGEgc2Vjb25kIHJlZ2lzdHJhdGlvbiBpcyByZWZ1c2VkLgpsZXQgcmVzID0gYXdhaXQgcG9zdCgnL2FwaS92MS9hY2NvdW50L3JlZ2lzdGVyJywgeyB1c2VyOiB7IG5hbWU6IE5BTUUsIGVtYWlsOiBFTUFJTCwgY3JlZGVudGlhbDogUEFTU1dPUkQgfSB9KTsKbGV0IGNyZWF0ZWQgPSBmYWxzZTsKaWYgKHJlcy5vaykgewogIGNyZWF0ZWQgPSB0cnVlOwogIGxvZyhgY3JlYXRlZCB0aGUgRmxvd2lzZSBhZG1pbiAke0VNQUlMfWApOwp9IGVsc2UgewogIGNvbnN0IHdoeSA9IGF3YWl0IHJlYXNvbihyZXMpOwogIGlmICghL29ubHkgaGF2ZSBvbmUgb3JnYW5pemF0aW9uL2kudGVzdCh3aHkpKSBzdG9wKGBjcmVhdGluZyB0aGUgRmxvd2lzZSBhZG1pbiBmYWlsZWQgKEhUVFAgJHtyZXMuc3RhdHVzfTogJHt3aHl9KWApOwogIGxvZygnRmxvd2lzZSBhbHJlYWR5IGhhcyBhbiBhY2NvdW50Jyk7Cn0KCi8vIDIuIENoZWNrIHRoYXQgdGhlIGFkbWluIGNhbiBzaWduIGluLgpyZXMgPSBhd2FpdCBwb3N0KCcvYXBpL3YxL2F1dGgvbG9naW4nLCB7IGVtYWlsOiBFTUFJTCwgcGFzc3dvcmQ6IFBBU1NXT1JEIH0pOwppZiAoIXJlcy5vayAmJiBjcmVhdGVkKSBzdG9wKGB0aGUgYWRtaW4gd2FzIGNyZWF0ZWQgYnV0IHNpZ25pbmcgaW4gZmFpbGVkIChIVFRQICR7cmVzLnN0YXR1c306ICR7YXdhaXQgcmVhc29uKHJlcyl9KWApOwppZiAoIXJlcy5vaykgc3RvcChgY2Fubm90IHNpZ24gaW4gdG8gRmxvd2lzZSBhcyAke0VNQUlMfTogZWl0aGVyIHRoZSBwYXNzd29yZCB3YXMgY2hhbmdlZCBpbiBGbG93aXNlICh0aGVuIG5vdGhpbmcgaXMgd3JvbmcpLCBvciBzb21lb25lIGVsc2UgY3JlYXRlZCB0aGUgYWNjb3VudCBmaXJzdCAodGhlbiBkZWxldGUgdGhpcyBwcm9qZWN0IGFuZCBkZXBsb3kgdGhlIHRlbXBsYXRlIGFnYWluKS5gKTsKbG9nKGBEb25lLiBTaWduIGluIGF0ICR7VVJMfSBhcyAke0VNQUlMfS5gKTsKcHJvY2Vzcy5leGl0KDApOwo=`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/flowise-w-vector-store)
