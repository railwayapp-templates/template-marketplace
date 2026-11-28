# Deploy Stalwart | (Just Updated) Mail Server with JMAP, IMAP and SMTP, Generated Admin Login on Railway

Stalwart mail server: SMTP, IMAP, JMAP API, generated admin login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/stalwart-or-just-updated-mail-server-wit)

## About

**Built for an LLM agent to deploy and use.** There is no setup wizard and nothing to fill in: the admin secret is generated at deploy time, the server is configured on first boot by a script in the start command, the contract below lists every URL and variable name, and one working script reads the domain and its DKIM record over the JMAP API.

Stalwart is an open-source mail and collaboration server written in Rust: SMTP, IMAP, JMAP, CalDAV, CardDAV and WebDAV in one binary, with built-in spam filtering, DKIM and a management API. This template runs the official `stalwartlabs/stalwart` image pinned by digest, with its data on a Railway volume so mailboxes and configuration survive redeploys.

This template runs one service, the official **stalwartlabs/stalwart** image (pinned by digest, volume at `/var/lib/stalwart`). On first boot the start command starts Stalwart in its bootstrap mode, sets the server hostname and default mail domain to the Railway public domain, creates the RocksDB data store on the volume, generates DKIM keys and restarts Stalwart into normal mode. The admin account is pinned to the generated `STALWART_ADMIN_SECRET` through Stalwart's recovery-admin setting, so it is the same on every redeploy. A marker file (`/var/lib/stalwart/etc/config.json`) on the volume stops the setup from running twice.

Stalwart's web interface and JMAP API share the public HTTP port (8080). The mail protocols listen on the same container for other services in the project: SMTP on 25, SMTPS on 465, IMAPS on 993, POP3S on 995 and ManageSieve on 4190, reachable at `stalwart.railway.internal`. The template does not add a public TCP proxy, because Railway cannot run an HTTP healthcheck on a service that has one. Receiving mail from the internet needs a TCP proxy to port 25 added by you, and many hosting platforms restrict outbound port 25, so use an external relay for sending if your platform does.

### Agent contract

- Public URL: `https://`, on the `stalwart` service (set `STALWART_URL` to it); JMAP session at `/jmap/session`, API at `/jmap/`
- Private URL: `http://stalwart.railway.internal:8080` (SMTP `stalwart.railway.internal:25`, IMAPS `:993`)
- Credentials: user `admin`, secret in `STALWART_ADMIN_SECRET` on the `stalwart` service
- Auth: HTTP Basic with `admin` and `STALWART_ADMIN_SECRET` on `/jmap/session` and `/jmap/`; JMAP method names for server settings start with `x:` (for example `x:Domain/get`, `x:Account/set`) and need `"urn:stalwart:jmap"` in `using`
- Health: `GET /healthz/live` returns 200 with no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| stalwart | `stalwartlabs/stalwart:v1.0.0@sha256:baafeacd6cbde77acdd94af49972d41c6709e54a376df48e18a9fe3f445eb3d5` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `STALWART_ADMIN_SECRET` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'exec bash -c "$(echo RD0vdmFyL2xpYi9zdGFsd2FydApVSURHPTIwMDAKbWtkaXIgLXAgIiREL2V0YyIgIiREL2RhdGEiCmNob3duIC1SICRVSURHOiRVSURHICIkRCIKZXhwb3J0IFNUQUxXQVJUX1JFQ09WRVJZX0FETUlOPSJhZG1pbjoke1NUQUxXQVJUX0FETUlOX1NFQ1JFVH0iCkhPU1Q9IiR7UkFJTFdBWV9QVUJMSUNfRE9NQUlOOi1sb2NhbGhvc3R9IgpzdGFydCgpIHsKICBzZXRwcml2IC0tcmV1aWQ9JFVJREcgLS1yZWdpZD0kVUlERyAtLWNsZWFyLWdyb3VwcyAvdXNyL2xvY2FsL2Jpbi9zdGFsd2FydCAtLWNvbmZpZyAiJEQvZXRjL2NvbmZpZy5qc29uIiAmCiAgUElEPSQhCn0KdHJhcCAna2lsbCAtVEVSTSAkUElEIDI+L2Rldi9udWxsOyB3YWl0ICRQSUQ7IGV4aXQgMCcgVEVSTSBJTlQKc3RhcnQKaWYgWyAhIC1mICIkRC9ldGMvY29uZmlnLmpzb24iIF07IHRoZW4KICBmb3IgaSBpbiAkKHNlcSAxIDkwKTsgZG8gY3VybCAtZnMgaHR0cDovLzEyNy4wLjAuMTo4MDgwL2hlYWx0aHovbGl2ZSA+L2Rldi9udWxsIDI+JjEgJiYgYnJlYWs7IHNsZWVwIDE7IGRvbmUKICBCT0RZPSd7InVzaW5nIjpbInVybjppZXRmOnBhcmFtczpqbWFwOmNvcmUiLCJ1cm46c3RhbHdhcnQ6am1hcCJdLCJtZXRob2RDYWxscyI6W1sieDpCb290c3RyYXAvc2V0Iix7ImFjY291bnRJZCI6ImQzMzMzMzMiLCJ1cGRhdGUiOnsic2luZ2xldG9uIjp7ImRlZmF1bHRIb3N0bmFtZSI6IickSE9TVCciLCJkZWZhdWx0RG9tYWluIjoiJyRIT1NUJyIsInJlcXVlc3RUbHNDZXJ0aWZpY2F0ZSI6ZmFsc2UsImdlbmVyYXRlRGtpbUtleXMiOnRydWUsImRhdGFTdG9yZSI6eyJAdHlwZSI6IlJvY2tzRGIiLCJwYXRoIjoiJyREJy9kYXRhLyJ9fX19LCIwIl1dfScKICBPVVQ9JChjdXJsIC1zIC11ICJhZG1pbjoke1NUQUxXQVJUX0FETUlOX1NFQ1JFVH0iIC1IICdjb250ZW50LXR5cGU6IGFwcGxpY2F0aW9uL2pzb24nIGh0dHA6Ly8xMjcuMC4wLjE6ODA4MC9qbWFwIC1kICIkQk9EWSIpCiAgY2FzZSAiJE9VVCIgaW4KICAgIConInVwZGF0ZWQiJyopIGVjaG8gInN0YWx3YXJ0IGJvb3RzdHJhcCBvayBmb3IgJEhPU1QiIDs7CiAgICAqKSBlY2hvICJzdGFsd2FydCBib290c3RyYXAgRkFJTEVEOiAkKGVjaG8gIiRPVVQiIHwgaGVhZCAtYyA0MDApIiA7OwogIGVzYWMKICBraWxsIC1URVJNICRQSUQ7IHdhaXQgJFBJRAogIHN0YXJ0CmZpCndhaXQgJFBJRAo= | base64 -d)"'`
- **Healthcheck:** `/healthz/live`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/stalwart`

**Category:** Other

[View on Railway →](https://railway.com/deploy/stalwart-or-just-updated-mail-server-wit)
