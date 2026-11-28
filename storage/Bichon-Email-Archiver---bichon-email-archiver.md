# Deploy Bichon Email Archiver on Railway

Archive and full-text search your IMAP email (Gmail, Outlook) in a web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bichon-email-archiver)

## About

[Bichon](https://github.com/rustmailer/bichon) is a lightweight email archiver written in Rust. It downloads your IMAP mailboxes (Gmail, Outlook, Fastmail, any IMAP server) into a private archive with full-text search, attachment browsing, contacts and dashboards in a web UI. It only reads and stores mail. It never sends, forwards or replies.

Bichon is a single Rust server with an embedded search index and a compressed blob store, so it needs no database: one container and one volume. This template runs upstream's unmodified `rustmailer/bichon:latest` image (2.4.2 at the time of writing) with your archive on a Railway volume.

Upstream seeds an admin login of `admin` / `admin@bichon` on first start. On a public URL that default is open to anyone until you change it. This template sets a generated password before the app ever accepts a connection from the internet, so your instance is never reachable with the default login.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| bichon | `rustmailer/bichon:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 15630 | Port Railway healthchecks and the public domain targets. |
| `BICHON_BIND_IP` | :: | Listen on IPv4 and IPv6 (Railway's network is IPv6). |
| `BICHON_ROOT_DIR` | /data/bichon | Where Bichon keeps its index, mail blobs and metadata (on the volume). |
| `BICHON_HTTP_PORT` | 15630 | Port Bichon listens on. Keep equal to PORT. |
| `BICHON_LOG_LEVEL` | info | trace, debug, info, warn or error. |
| `BICHON_PUBLIC_URL` | - | Public origin, used for OAuth2 redirects. Change to https://your.domain after adding a custom domain. |
| `BICHON_ADMIN_PASSWORD` | (secret) | Password for the admin user, generated per deploy. Edit and redeploy to change it (8+ characters, no quotes or backslashes). |
| `BICHON_ENCRYPT_PASSWORD` | (secret) | Encrypts stored IMAP passwords and OAuth tokens. Never change it after first boot or saved accounts become unreadable. |

## Configuration

- **Start command:** `/bin/sh -c "echo IyEvYmluL3NoCiMgQmljaG9uIHNlZWRzIGFkbWluIC8gYWRtaW5AYmljaG9uIG9uIGZpcnN0IHN0YXJ0LiBBcHBseSBCSUNIT05fQURNSU5fUEFTU1dPUkQgb24gYQojIGxvb3BiYWNrLW9ubHkgc2VydmVyIGZpcnN0LCBzbyB0aGUgcHVibGljIGxpc3RlbmVyIG5ldmVyIHNlcnZlcyB0aGUgc2VlZGVkIHBhc3N3b3JkLgpzZXQgLXUKU1JWPS9vcHQvYmljaG9uL2JpY2hvbi1zZXJ2ZXIKQVBQTElFRD0iJEJJQ0hPTl9ST09UX0RJUi8uYWRtaW4tcGFzc3dvcmQtYXBwbGllZCIKbWtkaXIgLXAgIiRCSUNIT05fUk9PVF9ESVIiCgppZiBbIC1uICIke0JJQ0hPTl9BRE1JTl9QQVNTV09SRDotfSIgXTsgdGhlbgogIEJJQ0hPTl9CSU5EX0lQPTEyNy4wLjAuMSBCSUNIT05fSFRUUF9QT1JUPTE1Njk5ICRTUlYgJiBwaWQ9JCEKICBhcGk9aHR0cDovLzEyNy4wLjAuMToxNTY5OS9hcGkKICBpPTA7IHVudGlsIGN1cmwgLWZzICRhcGkvc3RhdHVzID4vZGV2L251bGw7IGRvIGk9JCgoaSsxKSk7IFsgJGkgLWd0IDEyMCBdICYmIGJyZWFrOyBzbGVlcCAxOyBkb25lCiAgbG9naW4oKSB7CiAgICBjdXJsIC1zIC1IICdjb250ZW50LXR5cGU6IGFwcGxpY2F0aW9uL2pzb24nIC1kICJ7XCJ1c2VybmFtZVwiOlwiYWRtaW5cIixcInBhc3N3b3JkXCI6XCIkMVwifSIgJGFwaS9sb2dpbiBcCiAgICAgIHwgc2VkIC1uICdzLy4qImFjY2Vzc190b2tlbiI6IlwoW14iXSpcKSIuKi9cMS9wJwogIH0KICByZW1lbWJlcigpIHsgKHVtYXNrIDA3NzsgcHJpbnRmICVzICIkQklDSE9OX0FETUlOX1BBU1NXT1JEIiA+ICIkQVBQTElFRCIpOyB9CiAgaWYgWyAtbiAiJChsb2dpbiAiJEJJQ0hPTl9BRE1JTl9QQVNTV09SRCIpIiBdOyB0aGVuCiAgICByZW1lbWJlcjsgZWNobyAiYm9vdDogYWRtaW4gcGFzc3dvcmQgbWF0Y2hlcyBCSUNIT05fQURNSU5fUEFTU1dPUkQiCiAgZWxzZQogICAgIyBzZWVkZWQgcGFzc3dvcmQgb24gZmlyc3QgYm9vdCwgb3IgdGhlIGxhc3QgdmFsdWUgd2UgYXBwbGllZCB3aGVuIHRoZSB2YXJpYWJsZSB3YXMgZWRpdGVkCiAgICB0b2s9JChsb2dpbiBhZG1pbkBiaWNob24pCiAgICBbIC16ICIkdG9rIiBdICYmIFsgLWYgIiRBUFBMSUVEIiBdICYmIHRvaz0kKGxvZ2luICIkKGNhdCAiJEFQUExJRUQiKSIpCiAgICBpZiBbIC1uICIkdG9rIiBdOyB0aGVuCiAgICAgIGNvZGU9JChjdXJsIC1zIC1vIC9kZXYvbnVsbCAtdyAnJXtodHRwX2NvZGV9JyAtSCAiYXV0aG9yaXphdGlvbjogQmVhcmVyICR0b2siIC1IICdjb250ZW50LXR5cGU6IGFwcGxpY2F0aW9uL2pzb24nIFwKICAgICAgICAtZCAie1wicGFzc3dvcmRcIjpcIiRCSUNIT05fQURNSU5fUEFTU1dPUkRcIn0iICRhcGkvdjEvdXNlcnMvMTAwMDAwMDAwMDAwMDAwKQogICAgICBpZiBbICIkY29kZSIgPSAyMDAgXTsgdGhlbiByZW1lbWJlcjsgZWNobyAiYm9vdDogYXBwbGllZCBCSUNIT05fQURNSU5fUEFTU1dPUkQgdG8gYWRtaW4iCiAgICAgIGVsc2UgZWNobyAiYm9vdDogV0FSTklORyBCaWNob24gcmVmdXNlZCBCSUNIT05fQURNSU5fUEFTU1dPUkQgKEhUVFAgJGNvZGUpOyB1c2UgOC0yNTYgY2hhcmFjdGVycyB3aXRob3V0IHF1b3RlcyBvciBiYWNrc2xhc2hlcyI7IGZpCiAgICBlbHNlCiAgICAgIGVjaG8gImJvb3Q6IFdBUk5JTkcgYWRtaW4gcGFzc3dvcmQgd2FzIGNoYW5nZWQgaW4gdGhlIGFwcCAob3IgTUZBIGlzIG9uKTsgQklDSE9OX0FETUlOX1BBU1NXT1JEIG5vdCBhcHBsaWVkIgogICAgZmkKICBmaQogIGtpbGwgJHBpZDsgd2FpdCAkcGlkCmZpCmV4ZWMgJFNSVgo= | base64 -d > /tmp/boot.sh && exec sh /tmp/boot.sh"`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/bichon-email-archiver)
