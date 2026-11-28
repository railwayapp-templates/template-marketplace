# Deploy OpenZeppelin Monitor on Railway

OpenZeppelin Monitor 1.7.0 alerting a signed webhook, Slack or Discord

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openzeppelin-monitor)

## About

OpenZeppelin Monitor is open-source software (AGPL-3.0) that watches blockchain activity and sends alerts when transactions, events or function calls match the conditions you set. This template runs the official Monitor 1.7.0 image and builds its configuration from template variables, so a deploy needs only the address to watch and where to send alerts.

This is not an official OpenZeppelin template. Nonceworks publishes and maintains it, and Nonceworks is not affiliated with OpenZeppelin.

The template deploys one service from the official `openzeppelin/openzeppelin-monitor` image, version 1.7.0, pinned by digest. The image includes Node.js, Python and jq, so JavaScript, Python and Bash filter scripts run as written. The Monitor's network, monitor and trigger files are built from template variables and written when the container starts. Its block checkpoint (`data/`) is kept on a volume. Railway's health check calls the Monitor's `/metrics` endpoint.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Monitor | `openzeppelin/openzeppelin-monitor:v1.7.0@sha256:0d5ac20151328d691cfcb90eeec77d9ce4d9f2f962ddbbb90988c8e0e7c2d616` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8081 | Metrics port. Railway's health check calls /metrics on it once per deploy. |
| `RPC_URL` | https://base-sepolia-rpc.publicnode.com | HTTPS RPC endpoint for the chain, tried first. The default is a free public Base Sepolia endpoint (PublicNode). Public endpoints rate-limit a Monitor that runs all day, so for real use put your own provider URL here. |
| `CHAIN_ID` | 84532 | EVM chain id. The default is Base Sepolia (84532). |
| `IN_DOCKER` | true | Container mode: metrics bind to all interfaces. |
| `LOG_LEVEL` | info | Log level: error, warn, info, debug or trace. |
| `WEBHOOK_URL` | - | HTTPS endpoint you run that receives each alert as a JSON POST with title and body, signed in the X-Signature and X-Timestamp headers. For Slack or Discord, change the trigger in MONITOR_TRIGGERS_JSON to trigger_type slack (slack_url) or discord (discord_url), as the template overview shows: with the default webhook trigger, a Slack or Discord URL here delivers nothing. |
| `METRICS_PORT` | - | Port the monitor serves Prometheus metrics on. Follows PORT. |
| `MONITOR_JSON` | - | The monitor file (config/monitors/monitor.json). Edit it to watch events or functions with an ABI, add expressions, or add trigger_conditions that run MONITOR_FILTER_SCRIPT. |
| `MONITOR_NAME` | Watched address | Name shown in alerts. |
| `NETWORK_SLUG` | base_sepolia | Short name for the chain. The start command writes the network file as config/networks/<NETWORK_SLUG>.json, and Monitor finds networks by that file name, so the monitor's networks list must use it too (the defaults do). |
| `BLOCK_TIME_MS` | 200 | Average block time of the chain in milliseconds. Base Sepolia makes a block every 200 ms (the default), Base mainnet every 2000 ms, Ethereum mainnet every 12000 ms. Set it to your chain's value. |
| `CRON_SCHEDULE` | 0 */1 * * * * | How often the monitor polls for new blocks (six-field cron, seconds first). Every minute by default. |
| `WATCH_ADDRESS` | - | Contract or account to watch. Every transaction that involves it (sent to it, sent from it, or carrying a log it emitted), successful or failed, sends an alert. |
| `WEBHOOK_SECRET` | (secret) | HMAC-SHA256 key. Each webhook carries X-Signature (hex HMAC over the JSON payload followed by the X-Timestamp value), so your endpoint can check the alert came from this monitor. Generated at deploy. |
| `MAX_PAST_BLOCKS` | 700 | Most blocks processed per poll when the monitor is behind; older blocks are skipped. Keep it at least two polling intervals of blocks plus a margin: 700 covers two one-minute polls on Base Sepolia (300 blocks a minute). On a 2000 ms chain with the same schedule, 70 is enough. |
| `METRICS_ENABLED` | true | Serve /metrics (needed for the health check). |
| `RPC_FALLBACK_URL` | https://sepolia.base.org | Second RPC endpoint for the same chain, used when RPC_URL fails or rate-limits. The default is Base's own public Base Sepolia endpoint. If you have only one endpoint, set this to the same URL as RPC_URL. |
| `CONFIRMATION_BLOCKS` | 3 | Blocks to wait before a block is processed. |
| `MONITOR_FILTER_FILE` | filter.js | File name for MONITOR_FILTER_SCRIPT, with the extension that matches its language. |
| `MONITOR_NETWORK_JSON` | - | The network file (config/networks/<NETWORK_SLUG>.json), built from the variables above. RPC_URL is used first and RPC_FALLBACK_URL when it fails. Edit it for more endpoints or other chain settings. |
| `MONITOR_FILTER_SCRIPT` | - | Optional trigger-condition script (JavaScript, Python or Bash; jq is available). Written to config/filters/MONITOR_FILTER_FILE; reference it from trigger_conditions in MONITOR_JSON. Monitor drops a match when the script's last output line is true and keeps it on false or on a script error. |
| `MONITOR_TRIGGERS_JSON` | - | The triggers file (config/triggers/triggers.json). The default is a signed generic webhook to WEBHOOK_URL. For Slack or Discord use trigger_type slack or discord (see the template overview); Telegram, email or script triggers go here too. |

## Configuration

- **Start command:** `/bin/sh -c 'mkdir -p config/networks config/monitors config/triggers config/filters data && printenv MONITOR_NETWORK_JSON > config/networks/$NETWORK_SLUG.json && printenv MONITOR_JSON > config/monitors/monitor.json && printenv MONITOR_TRIGGERS_JSON > config/triggers/triggers.json && if [ -n "$MONITOR_FILTER_SCRIPT" ]; then printenv MONITOR_FILTER_SCRIPT > config/filters/$MONITOR_FILTER_FILE; fi && exec /app/openzeppelin-monitor'`
- **Healthcheck:** `/metrics`
- **Volume:** `/app/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/openzeppelin-monitor)
