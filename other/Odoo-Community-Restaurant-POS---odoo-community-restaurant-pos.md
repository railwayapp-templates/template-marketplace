# Deploy Odoo Community Restaurant POS on Railway

Odoo 19 restaurant POS with QR self-ordering and per-outlet databases.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/odoo-community-restaurant-pos)

## About

Run Odoo 19 Community for restaurant point of sale and mobile self-ordering. Start with one outlet on a Railway HTTPS address. Operators serving independent restaurants can configure distinct outlet hostnames, administrator credentials, databases, and filestore directories within a shared deployment.

- Odoo 19 Community with Point of Sale, Restaurant and Self-Ordering modules, pinned to the tested image digest.
- PostgreSQL 16 on Railway private networking.
- Persistent volumes for PostgreSQL and the Odoo filestore. Only Odoo receives a public HTTPS endpoint.

### First login

Wait for the initial database and modules to finish installing. Open the Odoo service’s Railway HTTPS address, sign in as `admin` with the generated `ODOO_ADMIN_PASSWORD` from the Odoo service variables, and configure your business information and country-specific settings. Set up products, a restaurant floor and tables, a POS register, and the self-order mode you want. Open a register and place a disposable order before using the workflow with customers.

### Additional outlets

Attach custom or wildcard domains to the Odoo service using a DNS zone you control. The first DNS label selects the database, so `outlet2.example.com` maps to `outlet2`. Add the labels to `ODOO_ADDITIONAL_TENANTS` as a comma-separated list. Set a unique `ODOO_ADMIN_PASSWORD_<label>` for each additional tenant, uppercasing the label and replacing hyphens with underscores. Redeploy to initialize the new outlets, then verify each HTTPS URL and login independently. Set `ODOO_PRIMARY_HOST` before first deployment if you want the initial database to take its label from a custom domain. Preserve an established label when planning a domain migration.

Railway creates one generated public hostname per service. Additional branded hostnames require the operator's DNS setup and certificate verification. Each outlet has its own database, users, and filestore directory. The application, PostgreSQL server, and infrastructure are shared.

### Recovery, hardware, and cost

Back up both the database and its matching filestore. Rehearse a restore to an isolated target. This template does not schedule backups. Printer models, physical payment terminals, and integrations such as Mollie require separate setup and verification. This listing uses Odoo Community modules. Railway bills app/database compute and volume storage. Check the usage estimate for your plan and workload.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Odoo | `odoo:19.0-20261123@sha256:c30b26d599d06c2fe9ce5c215725f034ad7636326b4f9ce2469eabb5e59ea1a3` | Web service |
| Postgres | `postgres:16-alpine@sha256:81e77a4833487b8132fe4b00bedd39dc3f74b8641e387f19312a48f7de218c2e` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | Odoo | 8069 |
| `USER` | Odoo | odoo |
| `PASSWORD` | Odoo | (secret) |
| `ODOO_ADMIN_PASSWORD` | Odoo | (secret) |
| `POSTGRES_DB` | Postgres | postgres |
| `POSTGRES_USER` | Postgres | (secret) |
| `ODOO_DB_PASSWORD` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `bash -ec 'printf %s IyEvYmluL2Jhc2gKc2V0IC1ldW8gcGlwZWZhaWwKaWYgW1sgJChpZCAtdSkgPT0gMCBdXTsgdGhlbgogICAgY2hvd24gb2RvbzpvZG9vIC92YXIvbGliL29kb28KICAgIGV4ZWMgcnVudXNlciAtdSBvZG9vIC0tIC9iaW4vYmFzaCAiJDAiCmZpCgpob3N0PSR7T0RPT19QUklNQVJZX0hPU1Q6LSR7UkFJTFdBWV9QVUJMSUNfRE9NQUlOOj9ObyBwdWJsaWMgaG9zdG5hbWV9fQpwcmltYXJ5PSR7aG9zdCUlLip9CmFkZGl0aW9uYWw9JHtPRE9PX0FERElUSU9OQUxfVEVOQU5UUzotfQpkYnM9JHtwcmltYXJ5fSR7YWRkaXRpb25hbDorLCRhZGRpdGlvbmFsfQpJRlM9LCByZWFkIC1yIC1hIHRlbmFudHMgPDw8ICIkZGJzIgpkZWNsYXJlIC1BIHNlZW49KCkKZXhwb3J0IFBHUEFTU1dPUkQ9JFBBU1NXT1JECmV4cG9ydCBQT1JUPTU0MzIKdW50aWwgcGdfaXNyZWFkeSAtaCAiJEhPU1QiIC1VICIkVVNFUiIgLWQgcG9zdGdyZXM7IGRvIHNsZWVwIDI7IGRvbmUKdW1hc2sgMDc3CmZvciB0ZW5hbnQgaW4gIiR7dGVuYW50c1tAXX0iOyBkbwogICAgW1sgJHRlbmFudCA9fiBeW2EtejAtOV0oW2EtejAtOS1dezAsNjF9W2EtejAtOV0pPyQgJiYgJHRlbmFudCAhPSB3d3cgJiYgJHRlbmFudCAhPSBwb3N0Z3JlcyAmJiAkdGVuYW50ICE9IHRlbXBsYXRlMCAmJiAkdGVuYW50ICE9IHRlbXBsYXRlMSBdXSB8fCB7CiAgICAgICAgZWNobyAiSW52YWxpZCBvciByZXNlcnZlZCB0ZW5hbnQgbGFiZWwiID4mMgogICAgICAgIGV4aXQgMQogICAgfQogICAgW1sgISAke3NlZW5bJHRlbmFudF0rc2V0fSBdXSB8fCB7IGVjaG8gIkR1cGxpY2F0ZSB0ZW5hbnQgbGFiZWwiID4mMjsgZXhpdCAxOyB9CiAgICBzZWVuWyR0ZW5hbnRdPTEKICAgIG1hcmtlcj0iL3Zhci9saWIvb2Rvby8ucmctaW5pdGlhbGl6ZWQtJHRlbmFudCIKICAgIGlmIFtbICEgLWYgJG1hcmtlciBdXTsgdGhlbgogICAgICAgIGlmIFtbICR0ZW5hbnQgPT0gIiRwcmltYXJ5IiBdXTsgdGhlbgogICAgICAgICAgICBleHBvcnQgVEVOQU5UX0FETUlOX1BBU1NXT1JEPSR7T0RPT19BRE1JTl9QQVNTV09SRDo/fQogICAgICAgIGVsc2UKICAgICAgICAgICAga2V5PSJPRE9PX0FETUlOX1BBU1NXT1JEXyR7dGVuYW50Xl59IgogICAgICAgICAgICBrZXk9JHtrZXkvLy0vX30KICAgICAgICAgICAgZXhwb3J0IFRFTkFOVF9BRE1JTl9QQVNTV09SRD0keyFrZXk6P01pc3NpbmcgdGVuYW50IGFkbWluaXN0cmF0b3IgcGFzc3dvcmR9CiAgICAgICAgZmkKICAgICAgICAvZW50cnlwb2ludC5zaCBvZG9vIC1kICIkdGVuYW50IiAtaSBwb2ludF9vZl9zYWxlLHBvc19yZXN0YXVyYW50LHBvc19zZWxmX29yZGVyIC0tc3RvcC1hZnRlci1pbml0IC0tbm8taHR0cAogICAgICAgIC9lbnRyeXBvaW50LnNoIG9kb28gc2hlbGwgLWQgIiR0ZW5hbnQiIC0tbm8taHR0cCA8PCdQWScKaW1wb3J0IG9zCmVudi5yZWYoImJhc2UudXNlcl9hZG1pbiIpLndyaXRlKHsicGFzc3dvcmQiOiBvcy5lbnZpcm9uWyJURU5BTlRfQURNSU5fUEFTU1dPUkQiXX0pCmVudi5jci5jb21taXQoKQpQWQogICAgICAgIHVuc2V0IFRFTkFOVF9BRE1JTl9QQVNTV09SRAogICAgICAgIHRvdWNoICIkbWFya2VyIgogICAgZmkKZG9uZQpleGVjIC9lbnRyeXBvaW50LnNoIG9kb28gLS1wcm94eS1tb2RlIC0tbm8tZGF0YWJhc2UtbGlzdCAnLS1kYi1maWx0ZXI9XiVkJCcgLWQgIiRkYnMiIC0taHR0cC1pbnRlcmZhY2U9OjogLS1odHRwLXBvcnQ9ODA2OSAtLWRiX21heGNvbm49MTYK | base64 -d > /tmp/rg-start.sh; exec bash /tmp/rg-start.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/odoo`
- **Start command:** `sh -ec 'printf %s IyEvYmluL3NoCnNldCAtZXUKY2F0ID4gL2RvY2tlci1lbnRyeXBvaW50LWluaXRkYi5kLzEwLW9kb28uc3FsIDw8J1NRTCcKXGdldGVudiBhcHBfcHcgT0RPT19EQl9QQVNTV09SRApDUkVBVEUgUk9MRSBvZG9vIExPR0lOIENSRUFURURCIE5PU1VQRVJVU0VSIE5PQ1JFQVRFUk9MRSBQQVNTV09SRCA6J2FwcF9wdyc7ClNRTApleGVjIC91c3IvbG9jYWwvYmluL2RvY2tlci1lbnRyeXBvaW50LnNoIHBvc3RncmVzIC1jICdsaXN0ZW5fYWRkcmVzc2VzPSonCg== | base64 -d > /tmp/rg-start.sh; exec sh /tmp/rg-start.sh'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/odoo-community-restaurant-pos)
