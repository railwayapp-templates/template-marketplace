# Deploy Selenium Grid 4.54 (Chrome + Firefox, Password) on Railway

Selenium Grid 4 hub with Chrome and Firefox nodes, behind a login.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/selenium-grid-454-chrome-firefox-passwor)

## About

Selenium Grid 4 on Railway: a hub with a public HTTPS endpoint that requires a login, and a Chrome node and a Firefox node on the private network. Point your WebDriver tests or scrapers-for-your-own-sites at one URL and the hub routes each session to a matching browser.

Selenium Grid lets WebDriver clients run browsers on remote machines: a hub (router, distributor, session map and queue) accepts new-session requests and hands them to nodes, each running real browsers. Hosting it means keeping the hub reachable, the nodes registered over the event bus, enough RAM per browser, and, above all, not leaving it open: an unauthenticated grid is a free browser for anyone. This community template runs the official docker-selenium 4.54 images, turns on the hub's basic authentication with a generated password (a wrapper never lets the hub start without one), requires a registration secret for nodes, keeps nodes private, and disables VNC and tracing to save RAM.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Firefox Node | `selenium/node-firefox:4.54.0-20261123@sha256:2c2dea3ffa2fd4af557a1b8fbdb9c4bc298903b0f6a5a698897d5f292cd1f950` | Worker |
| Selenium Hub | [baranberkay96/selenium-grid-railway](https://github.com/baranberkay96/selenium-grid-railway) (branch: main) (root: /services/hub) | Web service |
| Chrome Node | `selenium/node-chrome:4.54.0-20261123@sha256:318041362c34d4ff3b050d8adb114340677ee20dbf32f07591b9004f584eda73` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Firefox Node | 5555 | Port of the node's /status endpoint for Railway's healthcheck. |
| `SE_JAVA_OPTS` | Firefox Node | -Xmx256m | JVM options of the node process (the browser runs outside the JVM). |
| `SE_NODE_HOST` | Firefox Node | - | Address the hub uses to reach this node (private network). |
| `SE_NODE_PORT` | Firefox Node | 5555 | Node port (private). |
| `SE_START_VNC` | Firefox Node | false | VNC viewing of sessions; off (no public port on Railway, saves RAM). |
| `SE_SCREEN_WIDTH` | Firefox Node | 1920 | Virtual screen width for non-headless sessions. |
| `SE_START_NO_VNC` | Firefox Node | false | noVNC web viewer; off. |
| `SE_SCREEN_HEIGHT` | Firefox Node | 1080 | Virtual screen height for non-headless sessions. |
| `SE_ENABLE_TRACING` | Firefox Node | false | OpenTelemetry tracing; off (no collector in this template). |
| `SE_EVENT_BUS_HOST` | Firefox Node | - | Hub address on the private network (event bus). |
| `SE_NODE_MAX_SESSIONS` | Firefox Node | 1 | Parallel Firefox sessions on this node. Each needs about 0.3-0.6 GB RAM more. |
| `SE_REGISTRATION_SECRET` | Firefox Node | (secret) | Must match the hub's secret, or the node cannot register. |
| `SE_NODE_SESSION_TIMEOUT` | Firefox Node | 300 | Seconds without commands before an abandoned session is closed. |
| `SE_EVENT_BUS_PUBLISH_PORT` | Firefox Node | 4442 | Hub event bus publish port. |
| `SE_EVENT_BUS_SUBSCRIBE_PORT` | Firefox Node | 4443 | Hub event bus subscribe port. |
| `SE_NODE_OVERRIDE_MAX_SESSIONS` | Firefox Node | true | Allow SE_NODE_MAX_SESSIONS above the CPU count (Railway shows the host's CPUs). |
| `PORT` | Selenium Hub | 4444 | Hub port; the public domain points here. |
| `SE_JAVA_OPTS` | Selenium Hub | -Xmx512m | JVM options of the hub. |
| `SE_EXTERNAL_URL` | Selenium Hub | - | Public URL the hub reports in session details. |
| `SE_ENABLE_TRACING` | Selenium Hub | false | OpenTelemetry tracing; off (no collector in this template). |
| `SE_ROUTER_PASSWORD` | Selenium Hub | (secret) | Grid login password (12-128 characters). Empty or short locks the grid. |
| `SE_ROUTER_USERNAME` | Selenium Hub | (secret) | Grid login user (HTTP basic auth on every WebDriver and UI request). |
| `SE_REGISTRATION_SECRET` | Selenium Hub | (secret) | Shared secret nodes need to register with the hub. |
| `SE_SESSION_REQUEST_TIMEOUT` | Selenium Hub | 300 | Seconds a new-session request waits in the queue for a free browser. |
| `PORT` | Chrome Node | 5555 | Port of the node's /status endpoint for Railway's healthcheck. |
| `SE_JAVA_OPTS` | Chrome Node | -Xmx256m | JVM options of the node process (the browser runs outside the JVM). |
| `SE_NODE_HOST` | Chrome Node | - | Address the hub uses to reach this node (private network). |
| `SE_NODE_PORT` | Chrome Node | 5555 | Node port (private). |
| `SE_START_VNC` | Chrome Node | false | VNC viewing of sessions; off (no public port on Railway, saves RAM). |
| `SE_SCREEN_WIDTH` | Chrome Node | 1920 | Virtual screen width for non-headless sessions. |
| `SE_START_NO_VNC` | Chrome Node | false | noVNC web viewer; off. |
| `SE_SCREEN_HEIGHT` | Chrome Node | 1080 | Virtual screen height for non-headless sessions. |
| `SE_ENABLE_TRACING` | Chrome Node | false | OpenTelemetry tracing; off (no collector in this template). |
| `SE_EVENT_BUS_HOST` | Chrome Node | - | Hub address on the private network (event bus). |
| `SE_NODE_MAX_SESSIONS` | Chrome Node | 1 | Parallel Chrome sessions on this node. Each needs about 0.3-0.6 GB RAM more. |
| `SE_REGISTRATION_SECRET` | Chrome Node | (secret) | Must match the hub's secret, or the node cannot register. |
| `SE_NODE_SESSION_TIMEOUT` | Chrome Node | 300 | Seconds without commands before an abandoned session is closed. |
| `SE_EVENT_BUS_PUBLISH_PORT` | Chrome Node | 4442 | Hub event bus publish port. |
| `SE_EVENT_BUS_SUBSCRIBE_PORT` | Chrome Node | 4443 | Hub event bus subscribe port. |
| `SE_NODE_OVERRIDE_MAX_SESSIONS` | Chrome Node | true | Allow SE_NODE_MAX_SESSIONS above the CPU count (Railway shows the host's CPUs). |

## Configuration

- **Healthcheck:** `/status`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Tags:** selenium, selenium-grid, webdriver, chrome, firefox · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/selenium-grid-454-chrome-firefox-passwor)
