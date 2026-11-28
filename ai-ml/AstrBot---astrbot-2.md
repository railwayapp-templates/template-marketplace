# Deploy AstrBot on Railway

AI chatbot for Telegram, Discord and Slack. Your own login, fits Free plan.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/astrbot-2)

## About

AstrBot is an open-source AI chatbot for Telegram, Discord, Slack and more, with a web dashboard and plugins. This template keeps the dashboard behind your own password and is set up for hosting outside China.

![AstrBot: AI chatbot for Telegram, Discord, Slack and more](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@1ca1b5e55b424ee7749f0a3418823e8926a70329/astrbot/banner.png)

You get AstrBot 4.29.4 (official image) with its public URL set for webhooks, UTC time, plugins from pypi.org and usage statistics off. Choose a password on the deploy form, then sign in at the URL as `astrbot`; AstrBot then asks for your own username and password. Add a model under Providers and a bot under Platforms.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AstrBot | `soulter/astrbot:v4.29.4` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | The bot's time zone (IANA name, such as Europe/Berlin). Set at first start; change it later in the dashboard. |
| `PORT` | 6185 | Port of AstrBot's dashboard, used by Railway's health check. |
| `CALLBACK_API_BASE` | - | Public URL AstrBot gives chat platforms for webhooks and files. Set at first start. |
| `ASTRBOT_DISABLE_METRICS` | 1 | 1 turns off AstrBot's anonymous usage statistics. |
| `ASTRBOT_DASHBOARD_INITIAL_PASSWORD` | (secret) | Your dashboard password, for the username astrbot. At least 8 characters, with an uppercase letter, a lowercase letter and a digit. Used at first start; AstrBot then asks you to choose your own username and password. |

## Configuration

- **Start command:** `sh -c "echo IyBSYWlsd2F5IHN0YXJ0IHNjcmlwdCBmb3IgQXN0ckJvdCAodGVtcGxhdGVzL2FzdHJib3QvdGVtcGxhdGUubWQsICJTdGFydCBzY3JpcHQiKS4KIyBTaGlwcGVkIGJhc2U2NCBpbiB0aGUgc3RhcnQgY29tbWFuZDsgZW5kcyBieSBzdGFydGluZyBBc3RyQm90IGFzIHRoZSBpbWFnZSBkb2VzLgppbXBvcnQganNvbgppbXBvcnQgb3MKaW1wb3J0IHJlCgpEQVRBID0gIi9Bc3RyQm90L2RhdGEiCkNPTkYgPSBvcy5wYXRoLmpvaW4oREFUQSwgImNtZF9jb25maWcuanNvbiIpCk1BUksgPSBvcy5wYXRoLmpvaW4oREFUQSwgIi5yYWlsd2F5LXBhc3N3b3JkLWludmFsaWQiKQpQVyA9ICJBU1RSQk9UX0RBU0hCT0FSRF9JTklUSUFMX1BBU1NXT1JEIgoKCmRlZiBsb2cobXNnKToKICAgIHByaW50KCJbcmFpbHdheS1zdGFydF0gIiArIG1zZywgZmx1c2g9VHJ1ZSkKCgpvcy5tYWtlZGlycyhEQVRBLCBleGlzdF9vaz1UcnVlKQpmaXJzdF9zdGFydCA9IG5vdCBvcy5wYXRoLmV4aXN0cyhDT05GKQoKIyBBc3RyQm90IGNyYXNoLWxvb3BzIG9uIGEgcGFzc3dvcmQgdGhhdCBicmVha3MgaXRzIHJ1bGVzOyBzdGFydCBpdCB3aXRoIGEKIyBnZW5lcmF0ZWQgcGFzc3dvcmQgaW5zdGVhZCwgYW5kIGFwcGx5IHRoZSB2YXJpYWJsZSBvbmNlIGl0IGlzIGZpeGVkLgpwdyA9IG9zLmVudmlyb24uZ2V0KFBXKQppZiBwdyBpcyBub3QgTm9uZToKICAgIG1pc3NpbmcgPSBbXQogICAgaWYgbGVuKHB3KSA8IDg6CiAgICAgICAgbWlzc2luZy5hcHBlbmQoImF0IGxlYXN0IDggY2hhcmFjdGVycyIpCiAgICBpZiBub3QgcmUuc2VhcmNoKHIiW0EtWl0iLCBwdyk6CiAgICAgICAgbWlzc2luZy5hcHBlbmQoImFuIHVwcGVyY2FzZSBsZXR0ZXIiKQogICAgaWYgbm90IHJlLnNlYXJjaChyIlthLXpdIiwgcHcpOgogICAgICAgIG1pc3NpbmcuYXBwZW5kKCJhIGxvd2VyY2FzZSBsZXR0ZXIiKQogICAgaWYgbm90IHJlLnNlYXJjaChyIlswLTldIiwgcHcpOgogICAgICAgIG1pc3NpbmcuYXBwZW5kKCJhIGRpZ2l0IikKICAgIGlmIG1pc3Npbmc6CiAgICAgICAgZGVsIG9zLmVudmlyb25bUFddCiAgICAgICAgaWYgZmlyc3Rfc3RhcnQgb3Igb3MucGF0aC5leGlzdHMoTUFSSyk6CiAgICAgICAgICAgIG9wZW4oTUFSSywgInciKS5jbG9zZSgpCiAgICAgICAgICAgIGxvZyhQVyArICIgaXMgbWlzc2luZyAiICsgIiwgIi5qb2luKG1pc3NpbmcpICsgIiwgc28gQXN0ckJvdCBjYW4ndCB1c2UgaXQuICIKICAgICAgICAgICAgICAgICJBc3RyQm90IHN0YXJ0cyB3aXRoIGEgZ2VuZXJhdGVkIHBhc3N3b3JkIGluc3RlYWQgKHByaW50ZWQgYnkgQXN0ckJvdCBvbiBpdHMgZmlyc3Qgc3RhcnQpLiAiCiAgICAgICAgICAgICAgICAiVG8gdXNlIHlvdXIgb3duOiBzZXQgYSB2YWxpZCAiICsgUFcgKyAiIGluIHRoaXMgc2VydmljZSdzIFZhcmlhYmxlcyBhbmQgcmVkZXBsb3kuIikKICAgIGVsaWYgb3MucGF0aC5leGlzdHMoTUFSSyk6CiAgICAgICAgb3MuZW52aXJvblsiQVNUUkJPVF9SRVNFVF9EQVNIQk9BUkRfUEFTU1dPUkQiXSA9ICIxIgogICAgICAgIG9zLnJlbW92ZShNQVJLKQogICAgICAgIGxvZygiQXBwbHlpbmcgdGhlIGRhc2hib2FyZCBwYXNzd29yZCBmcm9tICIgKyBQVyArICIgKHVzZXJuYW1lIGFzdHJib3QpLiIpCgojIEZpcnN0IHN0YXJ0IG9ubHk6IHNldHRpbmdzIEFzdHJCb3QgY2FuJ3QgdGFrZSBmcm9tIHRoZSBlbnZpcm9ubWVudC4KIyBBc3RyQm90IGZpbGxzIGluIGV2ZXJ5IG90aGVyIGRlZmF1bHQ7IGxhdGVyIGRhc2hib2FyZCBjaGFuZ2VzIGFyZSBrZXB0LgppZiBmaXJzdF9zdGFydDoKICAgIHNlZWQgPSB7CiAgICAgICAgInRpbWV6b25lIjogb3MuZW52aXJvbi5nZXQoIlRaIikgb3IgIlVUQyIsCiAgICAgICAgInB5cGlfaW5kZXhfdXJsIjogImh0dHBzOi8vcHlwaS5vcmcvc2ltcGxlIiwKICAgIH0KICAgIGJhc2UgPSBvcy5lbnZpcm9uLmdldCgiQ0FMTEJBQ0tfQVBJX0JBU0UiLCAiIikuc3RyaXAoKS5yc3RyaXAoIi8iKQogICAgaWYgcmUubWF0Y2gociJeaHR0cHM/Oi8vW14vXSsiLCBiYXNlKToKICAgICAgICBzZWVkWyJjYWxsYmFja19hcGlfYmFzZSJdID0gYmFzZQogICAgd2l0aCBvcGVuKENPTkYsICJ3IiwgZW5jb2Rpbmc9InV0Zi04IikgYXMgZjoKICAgICAgICBqc29uLmR1bXAoc2VlZCwgZiwgaW5kZW50PTQpCiAgICBsb2coIkZpcnN0IHN0YXJ0OiBzZXQgIiArICIsICIuam9pbihzZWVkKSArICIuIikKCm9zLmNoZGlyKCIvQXN0ckJvdCIpCm9zLmV4ZWN2cCgicHl0aG9uIiwgWyJweXRob24iLCAibWFpbi5weSJdKQo= | base64 -d > /tmp/railway-start.py && exec python /tmp/railway-start.py"`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/AstrBot/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/astrbot-2)
