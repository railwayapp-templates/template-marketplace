# Deploy God's Eye View Live Satellite and World Tracker on Railway

Track real satellites, flights and world events on a live 3D globe.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gods-eye-view-v03-live-satellite-and-wor)

## About

God's Eye View is an open-source 3D globe for live public data: aircraft, satellites, earthquakes, cyclones, rocket launches, weather and public traffic cameras, with optional ships, wildfires and voice control. This community template builds release v0.3.0 from source, puts it behind a generated login and keeps its feed cache on a volume. No API key is required.

God's Eye View is a CesiumJS app with a Node server. The server is more than a file host: about thirty middleware routes fetch, cache and throttle the data feeds, and they hold any provider keys you add. This template builds the tagged release once and serves the production bundle with Vite's preview server, which runs the same data routes as upstream's Docker image. A small Caddy gateway is the only public endpoint and asks for a password, so nobody can spend your keys. The disk cache (satellite elements, launches, map queries, the TomTom daily budget) lives on a volume, which keeps restarts gentle on the public data providers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gods-eye-view | [baranberkay96/gods-eye-view-railway](https://github.com/baranberkay96/gods-eye-view-railway) (branch: main) (root: /services/gods-eye-view) | Database |
| gateway | [baranberkay96/gods-eye-view-railway](https://github.com/baranberkay96/gods-eye-view-railway) (branch: main) (root: /services/gateway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | gods-eye-view | 4173 | Port vite preview listens on (upstream default); the gateway and Railway's healthcheck use it. |
| `GITHUB_TOKEN` | gods-eye-view | (secret) | Optional: a GitHub token with no extra scopes for the GhostMaps layer's GitHub API calls (shared cloud IPs hit the anonymous limit). |
| `FIRMS_MAP_KEY` | gods-eye-view | - | Optional, free: NASA FIRMS active-fire detections (map key). Server-side only. |
| `LL2_API_TOKEN` | gods-eye-view | (secret) | Optional, paid: Launch Library 2 token for higher limits. Public access (15 calls/hour, cached) works without it. |
| `GEMINI_API_KEY` | gods-eye-view | (secret) | Optional, metered: Gemini Live as an alternative voice provider. Server-side only. |
| `OPENAI_API_KEY` | gods-eye-view | (secret) | Optional, metered: voice control (OpenAI Realtime) and the AI HUD summary. Server-side only. |
| `TOMTOM_API_KEY` | gods-eye-view | (secret) | Optional, free tier: TomTom live flow speeds for the traffic layer. Server-side only. |
| `CESIUM_ION_TOKEN` | gods-eye-view | (secret) | Optional, free for eligible personal non-commercial use: Google Photorealistic 3D and world terrain via Cesium ion. Browser-visible; built into the bundle. |
| `AISSTREAM_API_KEY` | gods-eye-view | (secret) | Optional, free: live ships from aisstream.io. Server-side only. |
| `GEV_ALLOWED_HOSTS` | gods-eye-view | - | Comma-separated host names the app answers (upstream Host allowlist). Add your custom domain here. |
| `OPENSKY_CLIENT_ID` | gods-eye-view | - | Optional, free account: OpenSky OAuth client id for more flight-polling credits. Anonymous access works without it. |
| `OVERPASS_UPSTREAMS` | gods-eye-view | - | Optional: comma-separated Overpass API URLs you run or pay for. Upstream uses no public Overpass instance by default. |
| `GOOGLE_MAPS_API_KEY` | gods-eye-view | (secret) | Optional, metered: direct Google Photorealistic 3D, place search and Street View. Browser-visible; restrict it to your domain. Built into the bundle. |
| `ONTARIO_511_API_KEY` | gods-eye-view | (secret) | Optional, free developer key: adds the Ontario 511 traffic cameras. |
| `OPENSKY_CLIENT_SECRET` | gods-eye-view | (secret) | Optional: OpenSky OAuth client secret, paired with OPENSKY_CLIENT_ID. |
| `MAPILLARY_CLIENT_TOKEN` | gods-eye-view | (secret) | Optional, free: Mapillary street-level photos. A public client token by design; built into the bundle. |
| `TOMTOM_DAILY_TILE_BUDGET` | gods-eye-view | 6000 | Max TomTom tile fetches per UTC day (upstream default, about 186k a month). Counter kept on the volume. |
| `GEV_REBUILD_ON_KEY_CHANGE` | gods-eye-view | true | Rebuild the browser bundle at start if the three browser keys differ from the image's build (needs about 2 GB RAM). |
| `GOOGLE_MAPS_SERVER_API_KEY` | gods-eye-view | (secret) | Optional, metered: separate server-only Google key for Places, Geocoding and the camera Street View fallback. Falls back to GOOGLE_MAPS_API_KEY. |
| `GEV_RATELIMIT_GOOGLE_PER_MIN` | gods-eye-view | 60 | Google Places requests per minute (upstream's advice for non-localhost hosts). Shared by all users. 0 = unlimited. |
| `GEV_RATELIMIT_OPENAI_PER_MIN` | gods-eye-view | 30 | OpenAI token and HUD-summary requests per minute. Behind the gateway all users share one budget. 0 = unlimited. |
| `PORT` | gateway | 8080 | Port Caddy listens on; the public domain and Railway's healthcheck use it. |
| `GEV_UI_PASSWORD` | gateway | (secret) | Login password, generated at deploy (at least 12 characters). Change it here and redeploy the gateway. |
| `GEV_UI_USERNAME` | gateway | (secret) | Login name for the globe (HTTP basic auth). Letters, digits and . _ @ - only. |
| `GEV_APP_UPSTREAM` | gateway | - | Private host:port of the gods-eye-view service. |
| `GEV_PUBLIC_ACCESS` | gateway | false | true removes the login. Visitors then see your Google Maps and Cesium ion keys; the app refuses its paid routes (voice, Places, TomTom, Mapillary). |

## Configuration

- **Healthcheck:** `/`
- **Volume:** `/app/.gev-cache`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Tags:** gods-eye-view, 3d-globe, cesium, satellites, flight-tracking · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/gods-eye-view-v03-live-satellite-and-wor)
