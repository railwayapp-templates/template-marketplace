# Deploy Agent Zero | (Just Updated) Autonomous AI Agent with Web UI, Login and API Key Preset on Railway

Agent Zero: self-hosted autonomous AI agent with web UI, login and API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agent-zero-or-just-updated-autonomous-ai)

## About

**Built for an LLM agent to deploy and use.** There is no setup form and nothing to fill in: the login secret and the API-key seed are generated at deploy time, and the contract below lists every address, variable name and one script that proves the login and the API key work.

Agent Zero is an open source, general purpose AI agent framework. It runs a multi-agent system in its own Linux container: it writes and executes code, browses the web, keeps persistent memory and can create tools as it works. You drive it from a web UI or from its HTTP API.

This template runs one service: the official `agent0ai/agent-zero` v2.15 image, pinned by digest, with a volume on `/a0/usr` that holds memory, knowledge, projects, uploads, scheduler tasks and settings. The image hardcodes its UI port to 80; the start command moves it to Railway's injected `PORT` so the healthcheck and the public domain reach it.

The UI is behind a login. The user name is `admin` and the secret is `AUTH_PASSWORD`, generated per deploy and stable across redeploys. The API key for the external API is derived from three values you already have: `A0_PERSISTENT_RUNTIME_ID`, the user name and `AUTH_PASSWORD`. If you change the login secret inside the UI, the new value is stored on the volume and wins over the variable, and the key changes with it (Settings, External Services shows the current key).

Agent Zero needs a language model before it can answer. Add the provider key as a variable on the `agent-zero` service, for example `API_KEY_OPENROUTER`, `API_KEY_ANTHROPIC` or `API_KEY_OPENAI`, then choose the model under Settings. Until then the UI, login, API authentication and health all work, and a chat request returns the provider's authentication error.

### Agent contract

- Public URL: `A0_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). The web UI is at `/`.
- Private URL: `http://agent-zero.railway.internal:8080`, exposed as `A0_PRIVATE_URL`.
- Credentials: `AUTH_PASSWORD` (UI login secret, user name `admin`) and `A0_PERSISTENT_RUNTIME_ID` (seed for the API key).
- Auth: the UI needs the login form (`POST /login` with `username` and `password` fields). The external API under `/api/api_*` needs the header `X-API-KEY`, whose value is the first 16 characters of the URL-safe base64 of `sha256("RUNTIME_ID:admin:PASSWORD")`, with `RUNTIME_ID` the value of `A0_PERSISTENT_RUNTIME_ID` and `PASSWORD` the value of `AUTH_PASSWORD`, without padding; the script below computes it.
- Health: `GET /api/health` returns 200 without credentials.
- API: `POST /api/api_message` (send a task, returns the reply and a `context_id`), `GET /api/api_log_get`, `POST /api/api_reset_chat`, `POST /api/api_terminate_chat`, `GET /api/api_files_get`.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agent-zero | `agent0ai/agent-zero:v2.15@sha256:05d6ab347bd7db4b6bd5a7d902c9965281ff852ff23f29fffcc1c8919e628bd8` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `AUTH_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBib290IGZvciBBZ2VudCBaZXJvIChhZ2VudDBhaS9hZ2VudC16ZXJvKS4gUnVucyBhcyByb290LCBsaWtlIHRoZSBpbWFnZSdzIG93biBpbml0LgojCiMgVHdvIHRoaW5ncyBpbiB0aGUgaW1hZ2UgZG8gbm90IGZpdCBSYWlsd2F5LCBhbmQgYm90aCBhcmUgZml4ZWQgaGVyZSBiZWNhdXNlIGEgdGVtcGxhdGUgdmFyaWFibGUKIyBjYW5ub3QgY2FycnkgYSBsaXRlcmFsIChhIGxpdGVyYWwgZGVmYXVsdCBwdWJsaXNoZXMgYXMgYSBibGFuayByZXF1aXJlZCBmaWVsZCk6CiMKIyAxLiBUaGUgVUkgcG9ydCBpcyBoYXJkY29kZWQuIC9leGUvc2VsZl91cGRhdGVfbWFuYWdlci5weSBsYXVuY2hlcyBgcnVuX3VpLnB5IC0tcG9ydD04MGAsIGFuZAojICAgIFdFQl9VSV9QT1JUIGlzIGlnbm9yZWQgb24gdGhhdCBwYXRoLiBSYWlsd2F5J3MgSFRUUCBoZWFsdGhjaGVjayBkaWFscyB0aGUgaW5qZWN0ZWQgJFBPUlQsIG5vdAojICAgIHRoZSBkb21haW4ncyB0YXJnZXQgcG9ydCwgc28gdGhlIFVJIGhhcyB0byBsaXN0ZW4gb24gJFBPUlQuIFRoZSBzY3JpcHQgaXMgcGFydCBvZiB0aGUgaW1hZ2UKIyAgICBsYXllciAobm90IHRoZSB2b2x1bWUpLCBzbyBwYXRjaGluZyBpdCBhdCBldmVyeSBib290IGlzIHNhZmUgYW5kIGlkZW1wb3RlbnQuCiMgMi4gSXRzIG93biBwb3N0LXN0YXJ0IGhlYWx0aCBwcm9iZSBkZWZhdWx0cyB0byAxMjcuMC4wLjE6ODA7IHBvaW50IGl0IGF0IHRoZSBzYW1lIHBvcnQuCiMKIyAzLiBUaGUgYXBwIGxvYWRzIC9hMC91c3IvLmVudiB3aXRoIG92ZXJyaWRlPVRydWUsIHNvIGEgdmFsdWUgaW4gdGhlIGVudmlyb25tZW50IGxvc2VzIHRvIHRoZSBvbmUgaW4KIyAgICB0aGUgdm9sdW1lLiBUaGUgQVBJIGtleSAoWC1BUEktS0VZKSBpcyBkZXJpdmVkIGZyb20gQTBfUEVSU0lTVEVOVF9SVU5USU1FX0lELCBBVVRIX0xPR0lOIGFuZAojICAgIEFVVEhfUEFTU1dPUkQ7IHRoZSBpZCBpcyBnZW5lcmF0ZWQgYnkgdGhlIGFwcCBvbiBmaXJzdCBib290LCBzbyBhIGRlcGxveWVyIGNvdWxkIG5vdCBjb21wdXRlIHRoZQojICAgIGtleS4gV3JpdGluZyB0aGUgcGVyLWRlcGxveSBBMF9QRVJTSVNURU5UX1JVTlRJTUVfSUQgdmFyaWFibGUgaW50byB0aGF0IGZpbGUgbWFrZXMgdGhlIGtleSBhCiMgICAgZnVuY3Rpb24gb2YgdGhyZWUgdmFyaWFibGVzIHRoZSBjb250cmFjdCBuYW1lcy4KIwojIExvZ2luIGlzIG9uIGJ5IGRlZmF1bHQgaGVyZTogQVVUSF9MT0dJTiBpcyBhIGZpeGVkIHVzZXIgbmFtZSwgQVVUSF9QQVNTV09SRCBpcyBnZW5lcmF0ZWQgcGVyIGRlcGxveS4Kc2V0IC1ldQoKOiAiJHtBVVRIX1BBU1NXT1JEOj9BVVRIX1BBU1NXT1JEIG11c3QgYmUgc2V0fSIKOiAiJHtQT1JUOj04MDgwfSIKClNVTT0vZXhlL3NlbGZfdXBkYXRlX21hbmFnZXIucHkKc2VkIC1pICJzL1wiLS1wb3J0PTgwXCIvXCItLXBvcnQ9JHtQT1JUfVwiLyIgIiRTVU0iCmdyZXAgLXEgIlwiLS1wb3J0PSR7UE9SVH1cIiIgIiRTVU0iIHx8IHsgZWNobyAiYWdlbnQtemVybyBib290OiBjb3VsZCBub3QgcGF0Y2ggVUkgcG9ydCBpbiAkU1VNIiA+JjI7IGV4aXQgMTsgfQoKIyBUaGUgaW1hZ2Ugc2hpcHMgbnVtcHkgMS4yNi40IGxhaWQgb3ZlciBhIGhhbGYtcmVtb3ZlZCBudW1weSAyLjMuNSAobGVmdG92ZXIgbnVtcHkvX2NvcmUgYW5kCiMgZGlzdC1pbmZvKS4gc2NpcHkuc3BlY2lhbCB0aGVuIGZhaWxzIG9uIFJhaWx3YXkgaG9zdHMgd2l0aCAiQWxsIHVmdW5jcyBtdXN0IGhhdmUgdHlwZQojIG51bXB5LnVmdW5jIiBhbmQgdGhlIGFnZW50J3MgZW1iZWRkaW5nL21lbW9yeSBwcmVsb2FkIGJyZWFrcy4gUmVpbnN0YWxsIG51bXB5IG9ubHkgd2hlbiB0aGUKIyBpbXBvcnQgZmFpbHMsIHNvIGEgZml4ZWQgdXBzdHJlYW0gaW1hZ2Ugc2tpcHMgdGhpcy4KUFlCSU49L29wdC92ZW52LWEwL2Jpbi9weXRob24KaWYgISAiJFBZQklOIiAtYyAiaW1wb3J0IG51bXB5LCBzY2lweS5zcGVjaWFsIiA+L2Rldi9udWxsIDI+JjE7IHRoZW4KICBlY2hvICJhZ2VudC16ZXJvIGJvb3Q6IHNjaXB5LnNwZWNpYWwgaW1wb3J0IGJyb2tlbiwgcmVpbnN0YWxsaW5nIG51bXB5IDEuMjYuNCIKICAiJFBZQklOIiAtbSBwaXAgaW5zdGFsbCAtLXF1aWV0IC0tZm9yY2UtcmVpbnN0YWxsIC0tbm8tZGVwcyBudW1weT09MS4yNi40IFwKICAgICYmICIkUFlCSU4iIC1jICJpbXBvcnQgbnVtcHksIHNjaXB5LnNwZWNpYWwiIFwKICAgIHx8IGVjaG8gImFnZW50LXplcm8gYm9vdDogbnVtcHkgcmVwYWlyIGZhaWxlZCwgcHJlbG9hZCBtYXkgYmUgZGVncmFkZWQiID4mMgpmaQpta2RpciAtcCAvYTAvdXNyCmVjaG8gImFnZW50LXplcm8gYm9vdDogdWlfcG9ydD0ke1BPUlR9IGRhdGFfb3duZXI9JChzdGF0IC1jICV1OiVnIC9hMC91c3IpIGRhdGFfd3JpdGFibGU9JCh0b3VjaCAvYTAvdXNyLy5ydyAmJiBybSAvYTAvdXNyLy5ydyAmJiBlY2hvIHllcyB8fCBlY2hvIE5PKSIKCmlmIFsgLW4gIiR7QTBfUEVSU0lTVEVOVF9SVU5USU1FX0lEOi19IiBdOyB0aGVuCiAgRU5WRj0vYTAvdXNyLy5lbnYKICB0b3VjaCAiJEVOVkYiCiAgeyBncmVwIC12ICdeQTBfUEVSU0lTVEVOVF9SVU5USU1FX0lEPScgIiRFTlZGIiB8fCB0cnVlOyBlY2hvICJBMF9QRVJTSVNURU5UX1JVTlRJTUVfSUQ9JHtBMF9QRVJTSVNURU5UX1JVTlRJTUVfSUR9IjsgfSA+ICIkRU5WRi50bXAiCiAgY2F0ICIkRU5WRi50bXAiID4gIiRFTlZGIgogIHJtIC1mICIkRU5WRi50bXAiCmZpCgpleHBvcnQgQVVUSF9MT0dJTj0iJHtBVVRIX0xPR0lOOi1hZG1pbn0iCmV4cG9ydCBXRUJfVUlfUE9SVD0iJHtQT1JUfSIKZXhwb3J0IEEwX1NFTEZfVVBEQVRFX0hFQUxUSF9VUkw9Imh0dHA6Ly8xMjcuMC4wLjE6JHtQT1JUfS9hcGkvaGVhbHRoIgpleGVjIC9leGUvaW5pdGlhbGl6ZS5zaCAiJHtCUkFOQ0g6LW1haW59Igo= | base64 -d > /tmp/boot.sh; exec /bin/sh /tmp/boot.sh'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/a0/usr`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agent-zero-or-just-updated-autonomous-ai)
