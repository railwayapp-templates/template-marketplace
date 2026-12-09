# Deploy Rakazo on Railway

AI bots with memory and their own computers. Current release, your login.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rakazo-1)

## About

Rakazo runs AI bots that remember, keep routines and work while you're away, each with a computer. This template runs the current official release, with your login and sign-up closed.

![Rakazo: AI bots with memory and their own computers](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@8b13d3d/rakazo/banner.png)

You get Rakazo 0.21.0 with a private Postgres for bots, chats and memory. Type your email and a 16+ character password on the deploy form, open the URL, sign in and connect a model. A Railway account token on the form gives your bots computers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Rakazo | `ghcr.io/elie222/rakazo/app:v0.21.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Rakazo | 5173 | - |
| `API_HOST` | Rakazo | 127.0.0.1 | - |
| `DATA_DIR` | Rakazo | /data | - |
| `NODE_ENV` | Rakazo | production | - |
| `OWNER_EMAIL` | Rakazo | - | Your email. You sign in to Rakazo with it; sign-up stays closed to everyone else. |
| `AGENT_RUNTIME` | Rakazo | pi | - |
| `WAKEUP_DRIVER` | Rakazo | graphile | - |
| `ENCRYPTION_KEY` | Rakazo | - | Encrypts stored credentials and content. Keep it: a new key makes saved data unreadable. |
| `OWNER_PASSWORD` | Rakazo | (secret) | Your password, at least 16 characters. Used once to create your account; change it later in Rakazo's account settings. |
| `SANDBOX_IDLE_MS` | Rakazo | 600000 | - |
| `SIGNUPS_ENABLED` | Rakazo | false | - |
| `API_PROXY_TARGET` | Rakazo | http://127.0.0.1:3100 | - |
| `SANDBOX_PROVIDER` | Rakazo | railway | - |
| `BETTER_AUTH_SECRET` | Rakazo | (secret) | Signs sign-in sessions. |
| `SCREEN_PROXY_SECRET` | Rakazo | (secret) | Signs the links to a computer's screen. |
| `RAKAZO_ALLOWED_HOSTS` | Rakazo | healthcheck.railway.app | - |
| `SANDBOX_MAX_COMPUTERS_PER_USER` | Rakazo | (secret) | - |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |

## Configuration

- **Start command:** `bash -c "echo IyEvdXNyL2Jpbi9lbnYgYmFzaAojIFJha2F6byBvbiBSYWlsd2F5IChBdmdTb2Z0IHRlbXBsYXRlKS4gRm9sbG93cyB1cHN0cmVhbSdzIGluZnJhL3JhaWx3YXkvc3RhcnQuc2ggKHYwLjguMCksCiMgYWRhcHRlZCB0byB0aGUgb2ZmaWNpYWwgaW1hZ2UgKG5vIGdvc3Ugb3IgdGluaSksIGFuZCBrZWVwcyB0aGUgZGVwbG95IHVwIHdoZW4gdGhlIFJhaWx3YXkKIyB0b2tlbiBvciB0aGUgb3duZXIgcGFzc3dvcmQgY2FuJ3QgYmUgdXNlZCwgd2l0aCBhIGxvZyBsaW5lIHNheWluZyBob3cgdG8gZml4IGl0LgpzZXQgLWV1byBwaXBlZmFpbApjZCAvYXBwCgppZiBbWyAkKGlkIC11KSA9PSAwIF1dOyB0aGVuCiAgIyBSYWlsd2F5IG1vdW50cyB2b2x1bWVzIGFzIHJvb3Q7IHRoZSBhcHAgcnVucyBhcyB0aGUgaW1hZ2UncyBub2RlIHVzZXIuCiAgcm0gLXJmIC9kYXRhL2xvc3QrZm91bmQKICBpbnN0YWxsIC1kIC1tIDc1MCAtbyBub2RlIC1nIG5vZGUgL2RhdGEKICBjaG93biBub2RlOm5vZGUgL2RhdGEKICBleGVjIHNldHByaXYgLS1yZXVpZD1ub2RlIC0tcmVnaWQ9bm9kZSAtLWluaXQtZ3JvdXBzIGVudiBIT01FPS9ob21lL25vZGUgYmFzaCAiJDAiICIkQCIKZmkKdW1hc2sgMDc3CgppZiBbWyAiJHsxOi19IiAhPSBzZXJ2ZSBdXTsgdGhlbgogIHBucG0gLS1maWx0ZXIgQHJha2F6by9hcGkgZGI6ZGVwbG95CiAgZXhlYyBlbnYgLXUgREFUQUJBU0VfTUlHUkFUSU9OX1VSTCBiYXNoICIkMCIgc2VydmUKZmkKCmlmIFtbIC16ICIke1JBSUxXQVlfQVBJX1RPS0VOOi19IiBdXTsgdGhlbgogIGVjaG8gIkNvbXB1dGVycyBhcmUgb2ZmOiBSQUlMV0FZX0FQSV9UT0tFTiBpcyBlbXB0eS4gVG8gZ2l2ZSBib3RzIHRoZWlyIG93biBjb21wdXRlcnMsIGFkZCBhIFJhaWx3YXkgYWNjb3VudCB0b2tlbiBpbiB0aGUgUmFrYXpvIHNlcnZpY2UncyBWYXJpYWJsZXMgYW5kIHJlZGVwbG95LiIKICBleHBvcnQgU0FOREJPWF9QUk9WSURFUj1ub25lCmVsaWYgc2FuZGJveF9lbnZpcm9ubWVudD0kKG5vZGUgaW5mcmEvcmFpbHdheS9zYW5kYm94LWVudmlyb25tZW50Lm1qcyk7IHRoZW4KICBleHBvcnQgUkFJTFdBWV9FTlZJUk9OTUVOVF9JRD0iJHNhbmRib3hfZW52aXJvbm1lbnQiCiAgZXhwb3J0IFNBTkRCT1hfUFJPVklERVI9cmFpbHdheQogIGVjaG8gIkNvbXB1dGVycyBydW4gYXMgUmFpbHdheSBzYW5kYm94ZXMgaW4gdGhpcyBwcm9qZWN0J3MgZW52aXJvbm1lbnQgJHNhbmRib3hfZW52aXJvbm1lbnQuIgplbHNlCiAgZWNobyAiQ29tcHV0ZXJzIGFyZSBvZmY6IFJBSUxXQVlfQVBJX1RPS0VOIGNvdWxkIG5vdCBjcmVhdGUgdGhlIHNhbmRib3ggZW52aXJvbm1lbnQgKGVycm9yIGFib3ZlKS4gVXNlIGFuIGFjY291bnQgdG9rZW4sIG9yIGEgd29ya3NwYWNlIHRva2VuIGZvciB0aGlzIHByb2plY3QncyB3b3Jrc3BhY2UsIHRoZW4gcmVkZXBsb3kuIgogIGV4cG9ydCBTQU5EQk9YX1BST1ZJREVSPW5vbmUKICB1bnNldCBSQUlMV0FZX0FQSV9UT0tFTgpmaQoKaWYgISBwbnBtIC0tc2lsZW50IC0tZmlsdGVyIEByYWthem8vYXBpIGV4ZWMgbm9kZSBkaXN0L2NsaS9ib290c3RyYXAtb3duZXIuanM7IHRoZW4KICBlY2hvICJUaGUgb3duZXIgYWNjb3VudCB3YXMgbm90IHNldCB1cCAoZXJyb3IgYWJvdmUpLiBPV05FUl9QQVNTV09SRCBuZWVkcyBhdCBsZWFzdCAxNiBjaGFyYWN0ZXJzOiBjaGFuZ2UgaXQgaW4gdGhlIFJha2F6byBzZXJ2aWNlJ3MgVmFyaWFibGVzIGFuZCByZWRlcGxveS4gUmFrYXpvIGtlZXBzIHJ1bm5pbmcgbWVhbndoaWxlLCB3aXRoIHNpZ24tdXAgY2xvc2VkLiIKZmkKdW5zZXQgT1dORVJfUEFTU1dPUkQKIyBQZXJzb25hbCB0ZW1wbGF0ZTogcmVnaXN0cmF0aW9uIGlzIG9wZXJhdG9yIGNvbmZpZ3VyYXRpb24sIG5ldmVyIGFuIGFwcC1hY2NvdW50IHBlcm1pc3Npb24uCmV4cG9ydCBTSUdOVVBTX0VOQUJMRUQ9ZmFsc2UKCiMgQWxsIHByb2Nlc3NlcyBzaGFyZSBvbmUgdm9sdW1lOyBhIGZhaWxlZCBwcm9jZXNzIHJlc3RhcnRzIHRoZSB3aG9sZSBzZXJ2aWNlLgp0cmFwICdraWxsICQoam9icyAtcHIpIDI+L2Rldi9udWxsIHx8IHRydWU7IHdhaXQgfHwgdHJ1ZScgRVhJVAp0cmFwICdleGl0IDE0MycgVEVSTQp0cmFwICdleGl0IDEzMCcgSU5UCiMgVGhlIEFQSSBpcyByZWFjaGVkIG9ubHkgdGhyb3VnaCB0aGUgd2ViIHByZXZpZXcgcHJveHkgb24gbG9vcGJhY2suIFJhaWx3YXkncyBlZGdlIG5hbWVzIHRoZQojIGNsaWVudCBpbiBYLVJlYWwtSVAsIHdoaWNoIHRoYXQgcHJveHkgcGFzc2VzIG9uIHVuY2hhbmdlZC4KZXhwb3J0IENPTlRFTlRfRU5DUllQVElPTj0iJHtDT05URU5UX0VOQ1JZUFRJT046LW9ufSIKZXhwb3J0IFRSVVNURURfUFJPWElFUz0iJHtUUlVTVEVEX1BST1hJRVM6LTEyNy4wLjAuMX0iCmV4cG9ydCBDTElFTlRfSVBfSEVBREVSPSIke0NMSUVOVF9JUF9IRUFERVI6LXgtcmVhbC1pcH0iCnBucG0gLS1maWx0ZXIgQHJha2F6by9hcGkgc3RhcnQgJgpwbnBtIC0tZmlsdGVyIEByYWthem8vd29ya2VyIHN0YXJ0ICYKKAogIG5vZGUgLS1pbnB1dC10eXBlPW1vZHVsZSAtZSAnCiAgZm9yIChsZXQgYXR0ZW1wdCA9IDA7IGF0dGVtcHQgPCAxMjA7IGF0dGVtcHQrKykgewogICAgY29uc3QgcmVhZHkgPSBhd2FpdCBmZXRjaCgiaHR0cDovLzEyNy4wLjAuMTozMTAwL3JlYWR5IiwgeyBzaWduYWw6IEFib3J0U2lnbmFsLnRpbWVvdXQoMjAwMCkgfSkudGhlbihyID0+IHIub2spLmNhdGNoKCgpID0+IGZhbHNlKTsKICAgIGlmIChyZWFkeSkgcHJvY2Vzcy5leGl0KDApOwogICAgYXdhaXQgbmV3IFByb21pc2UocmVzb2x2ZSA9PiBzZXRUaW1lb3V0KHJlc29sdmUsIDEwMDApKTsKICB9CiAgdGhyb3cgbmV3IEVycm9yKCJBUEkgZGlkIG5vdCBiZWNvbWUgcmVhZHkiKTsKJwogIGV4ZWMgZW52IC11IFJBSUxXQVlfQVBJX1RPS0VOIC11IERBVEFCQVNFX1VSTCAtdSBFTkNSWVBUSU9OX0tFWSAtdSBFTkNSWVBUSU9OX01BU1RFUl9LRVlTIC11IE9CSkVDVF9TVE9SQUdFX1NFQ1JFVF9BQ0NFU1NfS0VZIC11IEJFVFRFUl9BVVRIX1NFQ1JFVCBcCiAgICBwbnBtIC0tZmlsdGVyIEByYWthem8vd2ViIHByZXZpZXcgLS1ob3N0IDAuMC4wLjAgLS1wb3J0IDUxNzMKKSAmCndhaXQgLW4KZXhpdCAxCg== | base64 -d > /tmp/railway-start.sh && exec bash /tmp/railway-start.sh"`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/rakazo-1)
