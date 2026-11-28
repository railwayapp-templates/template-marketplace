# Deploy signalbox on Railway

Alerts on 5xx errors, slow requests, error logs and crashes

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/signalbox)

## About

signalbox is an open-source alert engine for logs and HTTP requests. It watches the deploy and HTTP logs of every service in your Railway environment and alerts Slack, Discord, PagerDuty or any webhook when requests start failing, slow down, error lines spike, or a service crashes. Alerts resolve on their own when the problem stops.

Add signalbox to the project you want to watch: open that project, create a project token for its environment (Settings > Tokens), then Create > Template > signalbox and paste the token. It runs as one small service inside your project, so your logs and tokens never leave it. It reads logs through Railway's API with that token, checks four built-in rules over a time window (5 minutes by default), and keeps alert state on a volume so a redeploy doesn't re-send or forget alerts. Thresholds and the window are variables (SIGNALBOX_WINDOW, SIGNALBOX_5XX_RATIO, SIGNALBOX_P99_MS, SIGNALBOX_ERROR_LINES, SIGNALBOX_MIN_REQUESTS), so you can tune them without forking. It works alongside Railway's resource Monitors (CPU, memory, disk), which it doesn't replace.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| signalbox | [shanurwan/signalbox](https://github.com/shanurwan/signalbox) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | The port signalbox serves its health check and API on. Leave as 8080. |
| `SIGNALBOX_CONFIG` | /etc/signalbox/railway.yaml | The built-in config for Railway (4 alert rules). Leave as is. |
| `SIGNALBOX_P99_MS` | 2000 | Alert when the slowest 1% of requests take longer than this, in milliseconds. |
| `SIGNALBOX_WINDOW` | 5m | How far back every rule looks, e.g. 5m or 15m. |
| `ALERT_WEBHOOK_URL` | - | Optional. Any URL that accepts a JSON POST. Set at least one place to send alerts. |
| `SLACK_WEBHOOK_URL` | - | Optional. A Slack incoming webhook URL. |
| `DISCORD_WEBHOOK_URL` | - | Optional. A Discord channel webhook URL. |
| `SIGNALBOX_5XX_RATIO` | 0.05 | Alert when this share of requests fails with 5xx. A fraction: 0.05 means 5%. |
| `SIGNALBOX_API_TOKEN` | (secret) | Generated for you. Protects the /api/alerts, /tail and /metrics endpoints. |
| `PAGERDUTY_ROUTING_KEY` | - | Optional. A PagerDuty Events API v2 routing key. |
| `SIGNALBOX_ERROR_LINES` | 25 | Alert when more error-level log lines than this appear in the window. |
| `SIGNALBOX_MIN_REQUESTS` | 20 | Requests needed in the window before the 5xx and slow-request rules judge, so a few requests can't trigger them. |

## Configuration

- **Healthcheck:** `/healthz`
- **Volume:** `/data`

**Category:** Observability · **Languages:** Go, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/signalbox)
