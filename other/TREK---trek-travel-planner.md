# Deploy TREK on Railway

Plan trips together with maps, bookings, budgets and packing lists.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/trek-travel-planner)

## About

![TREK logo](https://raw.githubusercontent.com/liketrek/TREK/main/docs/logo-trek-dark.svg)

TREK is an open source **collaborative travel planner** you host yourself. Plan day by day on a live map with friends or family, keep flights, hotels and reservations in one place, split costs, build packing lists, and share a read-only trip page. It adds hikes and tours with elevation profiles, offline access, mobile apps for iPhone and Android, single sign-on, an optional AI assistant and an MCP server. It is AGPL-3.0 licensed with about 15,600 GitHub stars and comes in 28 languages; v5.1.4 shipped in November 2026. This template runs TREK 5.1.0 on Railway with one persistent volume, a generated admin password and encryption key, and a public HTTPS domain. Wanderlog Pro costs about $40/year and TripIt Pro $49/year per person. TREK on Railway costs about $5/month for everyone you travel with.

---

Trip planning usually ends up split across a shared doc, a maps list, an email folder of bookings and a spreadsheet of who paid what. Hosted planners pull that together but charge each traveler and keep your itineraries and documents on their servers. TREK puts everything in one app on your own domain.

**Day plans on a map.** Drag places, notes and bookings between days, with route lines, clustering and a whole-trip overview. Place search works without an API key.

**Routes and transit.** Auto-sort a day's stops, pick a travel mode per leg, see public transport options, and open the day in Google Maps or other navigation apps.

**Bookings.** Flights, trains, stays and 18 booking types with confirmation codes, travelers and attached files. Import confirmations from email, PDF or wallet passes.

**Costs.** Split expenses with equal or custom shares, track several payers, settle up, and use any currency with the rate locked at entry.

**Packing and to-dos.** Lists with categories, templates, assignees and reminders.

**Collaboration.** Edits sync live for everyone on the trip, with chat, polls, shared notes, invite links, guests without logins and a public read-only share page.

**Tours.** Hikes, bike rides, paddles and ski tours with elevation profiles, 3D terrain and multi-day stages.

**Journal and photo book.** Optional journal entries with photos and maps, plus a printable photo book designer.

**Offline and mobile.** Install it as an app or use the iOS and Android apps; trips open without a network.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| TREK | `mauriceboe/trek:5.1.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `APP_URL` | - | Public HTTPS URL of this TREK instance, used for links in emails and OIDC |
| `ADMIN_PASSWORD` | (secret) | Generated first-boot password for admin@trek.local (TREK asks you to change it) |
| `ENCRYPTION_KEY` | - | Generated 64-hex key that encrypts stored secrets at rest; keep it with backups |
| `ALLOWED_ORIGINS` | - | Origins allowed for CORS and email links (this service's domain) |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; S=/app/storage; mkdir -p "$S/data/logs" "$S/uploads"; for d in data uploads; do if [ ! -L "/app/$d" ]; then cp -an "/app/$d/." "$S/$d/"; rm -rf "/app/$d"; ln -s "$S/$d" "/app/$d"; fi; done; if [ "$(stat -c %u "$S/data")" != "$(id -u node)" ] || [ "$(stat -c %u "$S/uploads")" != "$(id -u node)" ]; then chown -R node:node "$S"; fi; export ADMIN_EMAIL="${ADMIN_EMAIL:-admin@trek.local}" TZ="${TZ:-UTC}"; exec dumb-init -- /usr/local/bin/trek-entrypoint'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/trek-travel-planner)
