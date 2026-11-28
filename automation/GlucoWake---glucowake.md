# Deploy GlucoWake on Railway

Loud Dexcom CGM alarms for caregivers via Pushover or phone calls

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/glucowake)

## About

GlucoWake is free, open-source software that wakes caregivers when a Dexcom CGM wearer's glucose goes low or high, or when readings stop. It sends a loud Pushover alarm that repeats every minute until someone taps Acknowledge (it can ring through silent mode on iPhone), and can also phone you until you press 1.

> Dosing decisions should not be made based on this device. The user should follow instructions on the continuous glucose monitoring system. This device is not intended to replace self-monitoring practices as advised by a physician. Not FDA-cleared and not affiliated with Dexcom. Keep Dexcom's own alerts on.

GlucoWake is a single Python (FastAPI) service with an SQLite database on a Railway volume mounted at /data. Every five minutes it reads the latest value from Dexcom Share using the sensor wearer's Dexcom login, which is stored encrypted. When you deploy, paste your Pushover application token (free from pushover.net); Twilio settings are optional and only needed for phone calls. An admin password is generated for you in the Variables tab. Open the public URL, add a person with their Dexcom login and Pushover user key, and tap Test alert. Run exactly one replica, and keep the volume attached.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Glucowake | [Dada610/Glucowake](https://github.com/Dada610/Glucowake) (root: /server) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the server listens on. Leave as 8080. |
| `ADMIN_PASSWORD` | (secret) | Dashboard password, generated for you. Find it here after deploy. |
| `TWILIO_AUTH_TOKEN` | (secret) | Twilio Auth Token, from the Twilio Console home page. |
| `PUSHOVER_APP_TOKEN` | (secret) | Recommended. Pushover API token from pushover.net (Create an Application). Needed for Pushover alarms. |
| `TWILIO_ACCOUNT_SID` | - | Twilio Account SID (starts with AC), from the Twilio Console. |
| `TWILIO_FROM_NUMBER` | - | Your Twilio voice number in +1XXXXXXXXXX format. Calls come from it. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation · **Languages:** Kotlin, Python, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/glucowake)
