# Deploy big-AGI Auth Gateway + Postgres on Railway

big-AGI AI workspace behind a password gateway, with chat link sharing

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/big-agi-auth-gateway-postgres)

## About

big-AGI is an open source AI workspace for people who use several models at once. It talks to OpenAI, Anthropic, Gemini, OpenRouter, Ollama and more than a dozen other providers, and adds Beam (ask many models, merge the best answer), personas, voice, image generation, code rendering and file attachments.

The official big-AGI image has no login. Upstream's optional HTTP Basic Auth only exists if you rebuild the image yourself, and the server will happily relay requests to any model host a caller names. So this template never gives big-AGI a public domain. A small Caddy gateway holds the only public domain and asks for a username and a generated password before anything reaches the app, including every API route.

Chats, settings and any API keys you type into the UI stay in your browser. The only data big-AGI keeps on the server is Chat Link Sharing, which needs a database, so the template includes Postgres and creates the schema on first boot.

What is included:

- **big-AGI** `ghcr.io/enricoros/big-agi:v2.1.3` (private, port 3000)
- **big-agi-gateway** `caddy:2.11-alpine` (public, basic auth in front of big-AGI)
- **Postgres 17** with a volume (stores shared chat links only)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| big-agi-gateway | `caddy:2.11-alpine` | Web service |
| big-AGI | `ghcr.io/enricoros/big-agi:v2.1.3` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | bigagi | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `DATABASE_PRIVATE_URL` | Postgres | - | Private-network connection string referenced by the big-AGI service. |
| `PORT` | big-agi-gateway | 8080 | Port the gateway listens on. Railway probes $PORT for the healthcheck and the public domain targets it. |
| `UPSTREAM` | big-agi-gateway | - | Private address of the big-AGI service (host and port). big-AGI has no public domain, so this gateway is the only way in. |
| `BASIC_AUTH_PASSWORD` | big-agi-gateway | (secret) | Password for the browser login prompt. Generated on deploy. Change it here at any time, the gateway rehashes it on the next deploy. |
| `BASIC_AUTH_USERNAME` | big-agi-gateway | (secret) | Username for the browser login prompt in front of big-AGI. No spaces. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | big-agi-gateway | true | The Caddy image is Alpine based. Lets it resolve big-AGI on the Railway private network. |
| `PORT` | big-AGI | 3000 | Port next start listens on (it reads PORT). Railway probes $PORT for the healthcheck and the gateway proxies to it, so keep it 3000. |
| `GEMINI_API_KEY` | big-AGI | (secret) | Optional. Server side Google Gemini key, shared with everyone who can log in through the gateway. |
| `OPENAI_API_KEY` | big-AGI | (secret) | Optional. Server side OpenAI key. When set, everyone who can log in through the gateway uses this key without entering their own. Users can always add their own keys in the UI instead. |
| `OLLAMA_API_HOST` | big-AGI | - | Optional. URL of an Ollama server, for example http://ollama.railway.internal:11434 for an Ollama service in this project. |
| `ANTHROPIC_API_KEY` | big-AGI | (secret) | Optional. Server side Anthropic key, shared with everyone who can log in through the gateway. |
| `OPENROUTER_API_KEY` | big-AGI | (secret) | Optional. Server side OpenRouter key, shared with everyone who can log in through the gateway. |
| `POSTGRES_PRISMA_URL` | big-AGI | - | Postgres connection string over the private network. Enables Chat Link Sharing (the only server side state big-AGI has). The start command creates the LinkStorage schema on boot. |
| `POSTGRES_URL_NON_POOLING` | big-AGI | - | Direct Postgres connection used by Prisma. big-AGI only reports the database as available when this AND POSTGRES_PRISMA_URL are both set. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | big-AGI | true | The image is Alpine based. Lets it resolve Postgres on the Railway private network. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'echo IyBCYXNpYyBhdXRoIGdhdGV3YXkuIFNoaXBwZWQgYmFzZTY0IGVuY29kZWQgaW4gdGhlIGJpZy1hZ2ktZ2F0ZXdheSBzdGFydENvbW1hbmQuCiMgRXZlcnl0aGluZyBleGNlcHQgL2dhdGV3YXktaGVhbHRoIHJlcXVpcmVzIHRoZSBjcmVkZW50aWFscy4gVGhlIHBhc3N3b3JkIGlzIGhhc2hlZAojIGF0IGJvb3QsIHNvIG9ubHkgdGhlIGJjcnlwdCBoYXNoIGlzIHdyaXR0ZW4gdG8gdGhlIENhZGR5ZmlsZS4Kc2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7QkFTSUNfQVVUSF9VU0VSTkFNRTo/QkFTSUNfQVVUSF9VU0VSTkFNRSBpcyByZXF1aXJlZH0iCjogIiR7QkFTSUNfQVVUSF9QQVNTV09SRDo/QkFTSUNfQVVUSF9QQVNTV09SRCBpcyByZXF1aXJlZH0iCjogIiR7VVBTVFJFQU06P1VQU1RSRUFNIGlzIHJlcXVpcmVkfSIKIyBDb3N0IDEwIGtlZXBzIHRoZSBwZXIgcmVxdWVzdCBjaGVjayBmYXN0IChDYWRkeSBkZWZhdWx0IGlzIDE0KTsgb2xkZXIgQ2FkZHkgYnVpbGRzCiMgd2l0aG91dCB0aGUgZmxhZyBmYWxsIGJhY2sgdG8gdGhlIGRlZmF1bHQgY29zdC4KSEFTSD0iJChjYWRkeSBoYXNoLXBhc3N3b3JkIC0tYmNyeXB0LWNvc3QgMTAgLS1wbGFpbnRleHQgIiRCQVNJQ19BVVRIX1BBU1NXT1JEIiAyPi9kZXYvbnVsbCB8fCBjYWRkeSBoYXNoLXBhc3N3b3JkIC0tcGxhaW50ZXh0ICIkQkFTSUNfQVVUSF9QQVNTV09SRCIpIgpwcmludGYgJyVzXG4nIFwKICAneycgXAogICcgIGF1dG9faHR0cHMgb2ZmJyBcCiAgJyAgYWRtaW4gb2ZmJyBcCiAgJyAgc2VydmVycyB7JyBcCiAgJyAgICBwcm90b2NvbHMgaDEgaDJjJyBcCiAgJyAgfScgXAogICd9JyBcCiAgIjokUE9SVCB7IiBcCiAgJyAgaGFuZGxlIC9nYXRld2F5LWhlYWx0aCB7JyBcCiAgJyAgICByZXNwb25kICJvayIgMjAwJyBcCiAgJyAgfScgXAogICcgIGhhbmRsZSB7JyBcCiAgJyAgICBiYXNpY19hdXRoIHsnIFwKICAiICAgICAgJEJBU0lDX0FVVEhfVVNFUk5BTUUgJEhBU0giIFwKICAnICAgIH0nIFwKICAiICAgIHJldmVyc2VfcHJveHkgJFVQU1RSRUFNIHsiIFwKICAnICAgICAgZmx1c2hfaW50ZXJ2YWwgLTEnIFwKICAnICAgIH0nIFwKICAnICB9JyBcCiAgJ30nID4gL2V0Yy9jYWRkeS9DYWRkeWZpbGUKZXhlYyBjYWRkeSBydW4gLS1jb25maWcgL2V0Yy9jYWRkeS9DYWRkeWZpbGUgLS1hZGFwdGVyIGNhZGR5ZmlsZQo= | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'echo IyBiaWctQUdJIHN0YXJ0IHNjcmlwdC4gU2hpcHBlZCBiYXNlNjQgZW5jb2RlZCBpbiB0aGUgYmlnLUFHSSBzZXJ2aWNlIHN0YXJ0Q29tbWFuZC4KIyAxLiBJZiBQb3N0Z3JlcyBpcyBjb25maWd1cmVkLCBjcmVhdGUgdGhlIENoYXQgTGluayBTaGFyaW5nIHNjaGVtYSAoaWRlbXBvdGVudCkuCiMgICAgRmlyc3QgY2hvaWNlIGlzIHVwc3RyZWFtJ3MgZG9jdW1lbnRlZCAicHJpc21hIGRiIHB1c2giOyBpZiB0aGUgQ0xJIGlzIG1pc3Npbmcgb3IKIyAgICBmYWlscywgdGhlIHNhbWUgRERMIChnZW5lcmF0ZWQgYnkgcHJpc21hIDUuMjIgZnJvbSBzY2hlbWEucHJpc21hKSBpcyBhcHBsaWVkCiMgICAgdGhyb3VnaCB0aGUgQHByaXNtYS9jbGllbnQgdGhlIGFwcCBpdHNlbGYgdXNlcy4KIyAyLiBTdGFydCBOZXh0LmpzIGV4YWN0bHkgbGlrZSB0aGUgaW1hZ2UgQ01ELgpzZXQgLXUKY2QgL2FwcApQUklTTUFfQ0xJPS9hcHAvbm9kZV9tb2R1bGVzL3ByaXNtYS9idWlsZC9pbmRleC5qcwpTQ0hFTUE9L2FwcC9zcmMvc2VydmVyL3ByaXNtYS9zY2hlbWEucHJpc21hCmlmIFsgLW4gIiR7UE9TVEdSRVNfUFJJU01BX1VSTDotfSIgXTsgdGhlbgogIHB1c2hlZD0wCiAgaWYgWyAtZiAiJFBSSVNNQV9DTEkiIF0gJiYgWyAtZiAiJFNDSEVNQSIgXTsgdGhlbgogICAgaT0wCiAgICB3aGlsZSBbICIkaSIgLWx0IDQgXTsgZG8KICAgICAgaWYgQ0hFQ0tQT0lOVF9ESVNBQkxFPTEgbm9kZSAiJFBSSVNNQV9DTEkiIGRiIHB1c2ggLS1za2lwLWdlbmVyYXRlIC0tc2NoZW1hICIkU0NIRU1BIjsgdGhlbgogICAgICAgIHB1c2hlZD0xCiAgICAgICAgZWNobyAiW3JhaWx3YXldIGxpbmsgc2hhcmluZyBzY2hlbWEgcmVhZHkgKHByaXNtYSBkYiBwdXNoKSIKICAgICAgICBicmVhawogICAgICBmaQogICAgICBpPSQoKGkgKyAxKSkKICAgICAgc2xlZXAgNQogICAgZG9uZQogIGZpCiAgaWYgWyAiJHB1c2hlZCIgIT0gMSBdOyB0aGVuCiAgICBjYXQgPiAvdG1wL2xpbmstc2NoZW1hLmpzIDw8J0VPRicKY29uc3QgeyBQcmlzbWFDbGllbnQgfSA9IHJlcXVpcmUoJy9hcHAvbm9kZV9tb2R1bGVzL0BwcmlzbWEvY2xpZW50Jyk7CmNvbnN0IERETCA9IFsKICBgQ1JFQVRFIFRZUEUgIkxpbmtTdG9yYWdlVmlzaWJpbGl0eSIgQVMgRU5VTSAoJ1BVQkxJQycsICdVTkxJU1RFRCcsICdQUklWQVRFJylgLAogIGBDUkVBVEUgVFlQRSAiTGlua1N0b3JhZ2VEYXRhVHlwZSIgQVMgRU5VTSAoJ0NIQVRfVjEnKWAsCiAgYENSRUFURSBUQUJMRSAiTGlua1N0b3JhZ2UiICgKICAgICJpZCIgVEVYVCBOT1QgTlVMTCwKICAgICJvd25lcklkIiBURVhUIE5PVCBOVUxMLAogICAgInZpc2liaWxpdHkiICJMaW5rU3RvcmFnZVZpc2liaWxpdHkiIE5PVCBOVUxMLAogICAgImRhdGFUeXBlIiAiTGlua1N0b3JhZ2VEYXRhVHlwZSIgTk9UIE5VTEwsCiAgICAiZGF0YVRpdGxlIiBURVhULAogICAgImRhdGFTaXplIiBJTlRFR0VSIE5PVCBOVUxMLAogICAgImRhdGEiIEpTT05CIE5PVCBOVUxMLAogICAgInVwVm90ZXMiIElOVEVHRVIgTk9UIE5VTEwgREVGQVVMVCAwLAogICAgImRvd25Wb3RlcyIgSU5URUdFUiBOT1QgTlVMTCBERUZBVUxUIDAsCiAgICAiZmxhZ3NDb3VudCIgSU5URUdFUiBOT1QgTlVMTCBERUZBVUxUIDAsCiAgICAicmVhZENvdW50IiBJTlRFR0VSIE5PVCBOVUxMIERFRkFVTFQgMCwKICAgICJ3cml0ZUNvdW50IiBJTlRFR0VSIE5PVCBOVUxMIERFRkFVTFQgMSwKICAgICJleHBpcmVzQXQiIFRJTUVTVEFNUCgzKSwKICAgICJkZWxldGlvbktleSIgVEVYVCBOT1QgTlVMTCwKICAgICJpc0RlbGV0ZWQiIEJPT0xFQU4gTk9UIE5VTEwgREVGQVVMVCBmYWxzZSwKICAgICJkZWxldGVkQXQiIFRJTUVTVEFNUCgzKSwKICAgICJjcmVhdGVkQXQiIFRJTUVTVEFNUCgzKSBOT1QgTlVMTCBERUZBVUxUIENVUlJFTlRfVElNRVNUQU1QLAogICAgInVwZGF0ZWRBdCIgVElNRVNUQU1QKDMpIE5PVCBOVUxMLAogICAgQ09OU1RSQUlOVCAiTGlua1N0b3JhZ2VfcGtleSIgUFJJTUFSWSBLRVkgKCJpZCIpCiAgKWAsCl07Cihhc3luYyAoKSA9PiB7CiAgY29uc3QgZGIgPSBuZXcgUHJpc21hQ2xpZW50KCk7CiAgZm9yIChsZXQgYXR0ZW1wdCA9IDE7IGF0dGVtcHQgPD0gMTI7IGF0dGVtcHQrKykgewogICAgdHJ5IHsKICAgICAgY29uc3Qgcm93cyA9IGF3YWl0IGRiLiRxdWVyeVJhd1Vuc2FmZShgU0VMRUNUIHRvX3JlZ2NsYXNzKCdwdWJsaWMuIkxpbmtTdG9yYWdlIicpOjp0ZXh0IEFTIHRgKTsKICAgICAgaWYgKHJvd3NbMF0gJiYgcm93c1swXS50KSB7CiAgICAgICAgY29uc29sZS5sb2coJ1tyYWlsd2F5XSBsaW5rIHNoYXJpbmcgc2NoZW1hIGFscmVhZHkgcHJlc2VudCcpOwogICAgICB9IGVsc2UgewogICAgICAgIGF3YWl0IGRiLiR0cmFuc2FjdGlvbihEREwubWFwKChzcWwpID0+IGRiLiRleGVjdXRlUmF3VW5zYWZlKHNxbCkpKTsKICAgICAgICBjb25zb2xlLmxvZygnW3JhaWx3YXldIGxpbmsgc2hhcmluZyBzY2hlbWEgcmVhZHkgKFNRTCBmYWxsYmFjayknKTsKICAgICAgfQogICAgICBhd2FpdCBkYi4kZGlzY29ubmVjdCgpOwogICAgICByZXR1cm47CiAgICB9IGNhdGNoIChlKSB7CiAgICAgIGNvbnNvbGUuZXJyb3IoJ1tyYWlsd2F5XSBzY2hlbWEgYXR0ZW1wdCAnICsgYXR0ZW1wdCArICcgZmFpbGVkOiAnICsgU3RyaW5nKGUgJiYgZS5tZXNzYWdlKS5zbGljZSgwLCAzMDApKTsKICAgICAgYXdhaXQgbmV3IFByb21pc2UoKHIpID0+IHNldFRpbWVvdXQociwgNTAwMCkpOwogICAgfQogIH0KICBjb25zb2xlLmVycm9yKCdbcmFpbHdheV0gV0FSTklORzogbGluayBzaGFyaW5nIHNjaGVtYSBub3QgY3JlYXRlZCwgc2hhcmluZyB3aWxsIGZhaWwgdW50aWwgUG9zdGdyZXMgaXMgcmVhY2hhYmxlJyk7CiAgYXdhaXQgZGIuJGRpc2Nvbm5lY3QoKS5jYXRjaCgoKSA9PiBudWxsKTsKfSkoKTsKRU9GCiAgICBub2RlIC90bXAvbGluay1zY2hlbWEuanMgfHwgZWNobyAiW3JhaWx3YXldIFdBUk5JTkc6IHNjaGVtYSBmYWxsYmFjayBleGl0ZWQgd2l0aCBhbiBlcnJvciIKICBmaQpmaQpleGVjIC9hcHAvbm9kZV9tb2R1bGVzLy5iaW4vbmV4dCBzdGFydAo= | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/api/edge/backend.listCapabilities`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/big-agi-auth-gateway-postgres)
