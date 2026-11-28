# Deploy Wakapi coding statistics on Railway

Private coding statistics with durable PostgreSQL storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wakapi-coding-statistics)

## About

Wakapi is a self-hosted WakaTime-compatible backend for collecting coding activity. This template runs Wakapi 2.18.2 with durable PostgreSQL storage, automated schema migrations, a generated administrator, closed public registration, per-visitor login rate limits, and dependency-aware health reporting.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Wakapi App | `ghcr.io/muety/wakapi:2.18.2@sha256:7a14217db1b6a47816c8d8d0590cc40fa12fd409dfed6c194bbb4cd50f43d913` | Worker |
| Wakapi | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |
| Postgres | `postgres:16.16-alpine@sha256:f2f98726820d0342055351c6e9d36e705f5bfffb3dd53ff556325114b08afb6d` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Wakapi App | 3000 | - |
| `WAKAPI_PORT` | Wakapi App | 3000 | - |
| `WAKAPI_DB_PORT` | Wakapi App | 5432 | - |
| `WAKAPI_DB_TYPE` | Wakapi App | postgres | - |
| `WAKAPI_DB_USER` | Wakapi App | (secret) | - |
| `WAKAPI_COOKIE_KEY` | Wakapi App | - | Stable generated session-signing key. |
| `WAKAPI_PUBLIC_URL` | Wakapi App | - | Canonical HTTPS URL through the public gateway. |
| `WAKAPI_DB_PASSWORD` | Wakapi App | (secret) | - |
| `WAKAPI_LISTEN_IPV4` | Wakapi App | 0.0.0.0 | - |
| `WAKAPI_LISTEN_IPV6` | Wakapi App | - | - |
| `WAKAPI_ALLOW_SIGNUP` | Wakapi App | true | Allows private bootstrap; the public gateway permanently blocks signup. |
| `WAKAPI_INVITE_CODES` | Wakapi App | false | - |
| `WAKAPI_MAIL_ENABLED` | Wakapi App | false | - |
| `WAKAPI_PASSWORD_SALT` | Wakapi App | (secret) | Stable generated password salt; never rotate casually. |
| `WAKAPI_IMPORT_ENABLED` | Wakapi App | false | Disables server-side imports by default to limit outbound requests. |
| `WAKAPI_INSECURE_COOKIES` | Wakapi App | false | - |
| `WAKAPI_OIDC_ALLOW_SIGNUP` | Wakapi App | false | - |
| `WAKAPI_DB_MAX_CONNECTIONS` | Wakapi App | 10 | - |
| `WAKAPI_LEADERBOARD_ENABLED` | Wakapi App | false | - |
| `WAKAPI_TRUST_REVERSE_PROXY_IPS` | Wakapi App | 100.64.0.0/10,fc00::/7 | Private ranges whose X-Forwarded-For Wakapi uses for per-visitor rate limits. |
| `PORT` | Wakapi | 8080 | - |
| `ADMIN_EMAIL` | Wakapi | admin@example.com | Administrator email; SMTP is disabled by default. |
| `ADMIN_PASSWORD` | Wakapi | (secret) | Generated administrator password used idempotently at startup. |
| `ADMIN_USERNAME` | Wakapi | (secret) | Generated administrator login username. |
| `GATEWAY_CONFIG` | Wakapi | {
  admin off
  servers {
    trusted_proxies static 100.64.0.0/10
    client_ip_headers X-Real-IP
  }
}
:8080 {
  handle /healthz {
    root * /tmp
    rewrite * /wakapi-health
    file_server
  }
  @signup path /signup*
  respond @signup "Registration is disabled; use the generated administrator account." 403
  reverse_proxy {$WAKAPI_UPSTREAM} {
    header_up X-Forwarded-For {client_ip}
    header_up X-Real-IP {client_ip}
    header_up -Forwarded
    header_up -Remote-User
  }
} | Public reverse proxy: blocks registration and passes each visitor address from Railway. |
| `PORT` | Postgres | 5432 | - |
| `POSTGRES_DB` | Postgres | wakapi | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated PostgreSQL password. |

## Configuration

- **Start command:** `/bin/sh -ec "printf %s 'IyEvYmluL3NoCiMgU3RhcnQgY29udHJhY3Qgb2YgdGhlIHB1YmxpYyBgV2FrYXBpYCBnYXRld2F5IChjYWRkeTphbHBpbmUpLCBpZGVudGljYWwgb24KIyBSYWlsd2F5IChlbWJlZGRlZCBpbiB0aGUgc3RhcnQgY29tbWFuZCBieSAucmFpbHdheS9yYWlsd2F5LnRzKSBhbmQgaW4KIyBjb21wb3NlLnlhbWwgKG1vdW50ZWQgcmVhZC1vbmx5KToKIyAgIDEuIHdhaXQgdW50aWwgV2FrYXBpIHJlcG9ydHMgZGF0YWJhc2UgY29ubmVjdGl2aXR5IG9uIGl0cyBwcml2YXRlIGFkZHJlc3M7CiMgICAyLiBtYWtlIHN1cmUgdGhlIGdlbmVyYXRlZCBhZG1pbmlzdHJhdG9yIGV4aXN0czogc2lnbiBpbiBmaXJzdCwgYW5kIHNpZ24gdXAKIyAgICAgIG9ubHkgd2hlbiBXYWthcGkgYW5zd2VycyB0aGF0IHRoZSB1c2VyIGlzIG1pc3NpbmcgKDQwNCkgb3IgdGhlIHBhc3N3b3JkCiMgICAgICBkaWZmZXJzICg0MDEpLCBzbyByZXN0YXJ0cyBuZXZlciBzcGVuZCB0aGUgNS1wZXItaG91ciBzaWdudXAgYnVkZ2V0OwojICAgICAgNDA5IHRoZW4gbWVhbnMgdGhlIHVzZXIgZXhpc3RzIHdpdGggYSBjaGFuZ2VkIHBhc3N3b3JkLCB3aGljaCBpcyBmaW5lLgojICAgICAgVHJhbnNwb3J0IGVycm9ycywgNDI5IGFuZCA1eHggYXJlIHJldHJpZWQgZm9yIHVwIHRvCiMgICAgICBHQVRFV0FZX0JPT1RTVFJBUF9USU1FT1VUIHNlY29uZHMgKGRlZmF1bHQgMTIwKSwgbmV2ZXIgYW5zd2VyZWQgd2l0aCBhCiMgICAgICBzaWdudXA7IGFueSBvdGhlciBhbnN3ZXIgc3RvcHMgdGhlIGdhdGV3YXk7CiMgICAzLiBrZWVwIC90bXAvd2FrYXBpLWhlYWx0aCBpbiBzdGVwIHdpdGggV2FrYXBpJ3MgZGF0YWJhc2UgY2hlY2ssIHdoaWNoCiMgICAgICBiYWNrcyB0aGUgZ2F0ZXdheSdzIC9oZWFsdGh6OwojICAgNC4gZXhlYyBDYWRkeSB3aXRoIEdBVEVXQVlfQ09ORklHLgojIFRoZSBhZG1pbmlzdHJhdG9yIHBhc3N3b3JkIHJlYWNoZXMgY3VybCB0aHJvdWdoIGEgbW9kZS02MDAgZmlsZSwgbmV2ZXIgYXJndjsKIyBhIHRyYXAgcmVtb3ZlcyBpdCBvbiBldmVyeSBleGl0LiBOb3RoaW5nIGhlcmUgcHJpbnRzIGEgY3JlZGVudGlhbC4Kc2V0IC1ldQo6ICIke1dBS0FQSV9VUFNUUkVBTTo/U2V0IFdBS0FQSV9VUFNUUkVBTX0iICIke0FETUlOX1VTRVJOQU1FOj9TZXQgQURNSU5fVVNFUk5BTUV9IiAiJHtBRE1JTl9QQVNTV09SRDo/U2V0IEFETUlOX1BBU1NXT1JEfSIKOiAiJHtBRE1JTl9FTUFJTDo/U2V0IEFETUlOX0VNQUlMfSIgIiR7R0FURVdBWV9DT05GSUc6P1NldCBHQVRFV0FZX0NPTkZJR30iCgpkYl9yZWFkeSgpIHsKICBjdXJsIC1mc1MgLW0gMTAgLUggJ0NvbnRlbnQtVHlwZTogYXBwbGljYXRpb24vanNvbicgIiR7V0FLQVBJX1VQU1RSRUFNfS9hcGkvaGVhbHRoIiAyPi9kZXYvbnVsbCB8IGdyZXAgLXEgJyJkYiI6MScKfQp1bnRpbCBkYl9yZWFkeTsgZG8gc2xlZXAgMjsgZG9uZQoKcHc9L3RtcC93YWthcGktYWRtaW4tcGFzc3dvcmQKdHJhcCAncm0gLWYgL3RtcC93YWthcGktYWRtaW4tcGFzc3dvcmQnIEVYSVQKdHJhcCAnZXhpdCAxMzAnIElOVAp0cmFwICdleGl0IDE0MycgVEVSTQp1bWFzayAwNzcKcHJpbnRmICclcycgIiR7QURNSU5fUEFTU1dPUkR9IiA+IiR7cHd9IgpkZWFkbGluZT0kKCgkKGRhdGUgKyVzKSArICR7R0FURVdBWV9CT09UU1RSQVBfVElNRU9VVDotMTIwfSkpCiMgcG9zdCBQQVRIIFtjdXJsIGFyZ3NdOiBwcmludHMgV2FrYXBpJ3MgZmluYWwgSFRUUCBzdGF0dXMgKDAwMDogbm8gYW5zd2VyKS4KcG9zdCgpIHsKICBwYXRoPSIkMSI7IHNoaWZ0CiAgd2hpbGUgOjsgZG8KICAgIGNvZGU9IiQoY3VybCAtc1MgLW8gL2Rldi9udWxsIC13ICcle2h0dHBfY29kZX0nIC0tY29ubmVjdC10aW1lb3V0IDUgLW0gMjAgIiRAIiAiJHtXQUtBUElfVVBTVFJFQU19JHtwYXRofSIpIiB8fCBjb2RlPTAwMAogICAgY2FzZSAiJHtjb2RlfSIgaW4gMDAwIHwgNDI5IHwgNT8/KSA7OyAqKSBicmVhayA7OyBlc2FjCiAgICBbICIkKGRhdGUgKyVzKSIgLWx0ICIke2RlYWRsaW5lfSIgXSB8fCBicmVhawogICAgZWNobyAiV2FrYXBpICR7cGF0aH0gYW5zd2VyZWQgSFRUUCAke2NvZGV9OyByZXRyeWluZy4iID4mMgogICAgc2xlZXAgMwogIGRvbmUKICBlY2hvICIke2NvZGV9Igp9CmxvZ2luKCkgeyBwb3N0IC9sb2dpbiAtLWRhdGEtdXJsZW5jb2RlICJ1c2VybmFtZT0ke0FETUlOX1VTRVJOQU1FfSIgLS1kYXRhLXVybGVuY29kZSAicGFzc3dvcmRAJHtwd30iOyB9CnN0b3AoKSB7IGVjaG8gIiQxIiA+JjI7IGV4aXQgMTsgfQpzdGF0dXM9IiQobG9naW4pIgpjYXNlICIke3N0YXR1c30iIGluCiAgMzAyKSBlY2hvICJBZG1pbmlzdHJhdG9yICR7QURNSU5fVVNFUk5BTUV9IGV4aXN0cy4iIDs7CiAgNDAxIHwgNDA0KQogICAgc3RhdHVzPSIkKHBvc3QgL3NpZ251cCAtLWRhdGEtdXJsZW5jb2RlICJ1c2VybmFtZT0ke0FETUlOX1VTRVJOQU1FfSIgLS1kYXRhLXVybGVuY29kZSAicGFzc3dvcmRAJHtwd30iIFwKICAgICAgLS1kYXRhLXVybGVuY29kZSAicGFzc3dvcmRfcmVwZWF0QCR7cHd9IiAtLWRhdGEtdXJsZW5jb2RlICJlbWFpbD0ke0FETUlOX0VNQUlMfSIpIgogICAgY2FzZSAiJHtzdGF0dXN9IiBpbgogICAgICAzMDIpCiAgICAgICAgWyAiJChsb2dpbikiID0gMzAyIF0gfHwgc3RvcCAiQWRtaW5pc3RyYXRvciB3YXMgY3JlYXRlZCBidXQgY2Fubm90IHNpZ24gaW4uIgogICAgICAgIGVjaG8gIkNyZWF0ZWQgYWRtaW5pc3RyYXRvciAke0FETUlOX1VTRVJOQU1FfS4iIDs7CiAgICAgIDQwOSkgZWNobyAiQWRtaW5pc3RyYXRvciAke0FETUlOX1VTRVJOQU1FfSBleGlzdHMgd2l0aCBhIGNoYW5nZWQgcGFzc3dvcmQuIiA7OwogICAgICAqKSBzdG9wICJBZG1pbmlzdHJhdG9yIHNpZ251cCBmYWlsZWQgd2l0aCBIVFRQICR7c3RhdHVzfS4iIDs7CiAgICBlc2FjIDs7CiAgKikgc3RvcCAiQWRtaW5pc3RyYXRvciBzaWduLWluIGZhaWxlZCB3aXRoIEhUVFAgJHtzdGF0dXN9LiIgOzsKZXNhYwpybSAtZiAvdG1wL3dha2FwaS1hZG1pbi1wYXNzd29yZAp0cmFwIC0gRVhJVCBJTlQgVEVSTQoKKAogIHdoaWxlIHRydWU7IGRvCiAgICBpZiBkYl9yZWFkeTsgdGhlbiBwcmludGYgJ09LXG4nID4vdG1wL3dha2FwaS1oZWFsdGgubmV4dCAmJiBtdiAvdG1wL3dha2FwaS1oZWFsdGgubmV4dCAvdG1wL3dha2FwaS1oZWFsdGgKICAgIGVsc2Ugcm0gLWYgL3RtcC93YWthcGktaGVhbHRoOyBmaQogICAgc2xlZXAgNQogIGRvbmUKKSAmCgpwcmludGYgJyVzXG4nICIke0dBVEVXQVlfQ09ORklHfSIgPi90bXAvQ2FkZHlmaWxlCmNhZGR5IHZhbGlkYXRlIC0tY29uZmlnIC90bXAvQ2FkZHlmaWxlIC0tYWRhcHRlciBjYWRkeWZpbGUgPi9kZXYvbnVsbApleGVjIGNhZGR5IHJ1biAtLWNvbmZpZyAvdG1wL0NhZGR5ZmlsZSAtLWFkYXB0ZXIgY2FkZHlmaWxlCg==' | base64 -d >/tmp/gateway-start.sh; exec /bin/sh /tmp/gateway-start.sh"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/wakapi-coding-statistics)
