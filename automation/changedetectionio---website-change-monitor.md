# Deploy changedetection.io on Railway

Get alerts when web pages, prices or stock change, with JS rendering.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/website-change-monitor)

## About

![changedetection.io logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/changedetection.svg)

changedetection.io is an open source **website change monitor**. You give it a list of URLs, it checks them on a schedule, and when the content changes it alerts you by email, Slack, Discord, Telegram, Microsoft Teams, webhooks or any of the 85-plus services supported through Apprise. It can watch a whole page or just one part of it, track prices and restocks, follow JSON APIs, and run multi-step browser actions to log in or click before checking. It's Apache-2.0 licensed with about 35,800 GitHub stars. This template runs it on Railway with a persistent volume for your watches and history, plus a headless Chrome service so pages that load with JavaScript are checked correctly. A password is generated for the web UI and session cookies are hardened for HTTPS. The official hosted service is $8.99/month; self-hosting on Railway costs about $5–15/month with no watch limits beyond your resources.

---

Plenty of important things on the web have no notification button: a price drop, a back-in-stock product, a new job posting, a changed policy page, a government form update, a competitor's pricing table. changedetection.io turns any of them into an alert.

**Two fetchers.** The fast plain-HTTP fetcher works for most static pages. For sites that build their content with JavaScript, choose the Chrome fetcher per watch; requests go to the `browser` service, which runs up to three Chrome processes at a time.

**Watch only what matters.** Use CSS or XPath filters, or the visual selector, to watch one element, such as a price, a table or a headline, and ignore ads and timestamps. Text filters can trigger only when certain words appear or disappear.

**Price and restock tracking.** Built-in restock and price detection reads product data from shop pages and alerts you on thresholds instead of every small change.

**Browser steps.** For pages behind a login or a cookie banner, record steps such as typing, clicking and waiting, and changedetection.io replays them before each check.

**Visual diffs.** Every check is stored as a snapshot, and the history page shows additions and removals side by side or inline, with screenshots when the Chrome fetcher is used.

**Schedules and tags.** Set a check interval per watch or per tag, from minutes to weeks, and use tags to group, pause or mute watches.

**Notifications everywhere.** Notification URLs use Apprise syntax, so one setting can send to email, chat apps, push services or your own webhook, with the diff included.

Typical cost: **~$5–15/month** on Railway for both services, depending on how many watches use Chrome and how often they run. The hosted changedetection.io plan is $8.99/month for up to 5,000 URLs.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| browser | `dgtlmoon/sockpuppetbrowser:latest` | Worker |
| changedetection | [gridalpha/changedetection-io-railway](https://github.com/gridalpha/changedetection-io-railway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | browser | 8080 | Stats port used for health checks |
| `LOG_LEVEL` | browser | INFO | Chrome proxy log verbosity |
| `SCREEN_DEPTH` | browser | 16 | Chrome colour depth |
| `SCREEN_WIDTH` | browser | 1920 | Chrome viewport width |
| `SCREEN_HEIGHT` | browser | 1024 | Chrome viewport height |
| `STATS_REFRESH_SECONDS` | browser | 60 | Stats log interval |
| `MAX_CONCURRENT_CHROME_PROCESSES` | browser | 3 | Simultaneous Chrome instance cap |
| `TZ` | changedetection | UTC | Timezone for watch scheduling |
| `PORT` | changedetection | 5000 | HTTP listening port |
| `BASE_URL` | changedetection | - | Public URL in notification links |
| `HIDE_REFERER` | changedetection | true | Strip Referer toward monitored sites |
| `LOGGER_LEVEL` | changedetection | INFO | Application log verbosity |
| `FETCH_WORKERS` | changedetection | 5 | Concurrent page fetch workers |
| `PLAYWRIGHT_DRIVER_URL` | changedetection | - | Chrome fetcher WebSocket address |
| `CHANGEDETECTION_PASSWORD` | changedetection | (secret) | UI login password |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/datastore`

**Category:** Automation · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/website-change-monitor)
