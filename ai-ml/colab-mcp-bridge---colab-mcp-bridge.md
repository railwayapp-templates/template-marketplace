# Deploy colab-mcp-bridge on Railway

Google Colab GPU tools for any AI agent - bridge handles OAuth

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/colab-mcp-bridge)

## About

Deploy the Colab MCP Bridge with one click — zero deploy-form prompts (`SECRET_PATH`, `TOKEN_SECRET` and `MCP_TOKEN` are generated per deployment and visible on the service's Variables tab). After the deploy goes active:

1. Open `https://YOUR-DOMAIN.up.railway.app/connect` in any browser (domain under Settings → Networking).
2. Two auto-detected paste paths: (A) click the consent link — Google's consent page opens bound to Google's own cloud-SDK OAuth client (no OAuth client registration to do); approve access for your Colab account (scopes: openid, cloud-platform, userinfo.email, colaboratory), then copy the authorization code from the browser's ADDRESS BAR (the URL ends with ...code=4/0A... after your browser lands on the expected "can't connect" page at localhost:8080) and paste it; or (B) paste a full ADC credential JSON from gcloud auth application-default login.
3. Done: the bridge exchanges the code (echoing the exact loopback redirect_uri) or imports the JSON, stores the refresh token encrypted (Fernet, key derived from TOKEN_SECRET) on the /data volume, and auto-enables the Colab API on the quota project. google-auth refreshes access tokens server-side forever. Headless alternative: deploy with GOOGLE_CREDENTIALS_JSON set to a full authorized_user credential JSON (and QUOTA_PROJECT_ID to a GCP project with the Colab API enabled) — /connect is never needed.
4. Point your MCP client at `https://YOUR-DOMAIN.up.railway.app/SECRET_PATH/mcp`.

Client configuration:

- Claude Code: `claude mcp add --transport http colab "https://YOUR-DOMAIN.up.railway.app/SECRET_PATH/mcp" --header "Authorization: Bearer MCP_TOKEN"`
- Cursor (.cursor/mcp.json): a streamable-http entry with `url` set to the endpoint and `headers.Authorization` = `Bearer MCP_TOKEN`.
- ChatGPT connectors: create the connector with the endpoint URL, then delete the `MCP_TOKEN` variable on Railway (ChatGPT cannot send custom headers) — the unguessable secret URL path remains the gate.

Health check: `/health` (unauthenticated, no Google calls) reports token state and the cached runtime. Restart-safe: token and runtime bookkeeping live on the volume, so a redeploy keeps everything.

One service, one volume. The bridge is a streamable-HTTP MCP server (mcp 2.3.0, stateless JSON mode) that implements Google Colab's toolset directly over the official v1beta REST API plus the standard Jupyter API — the same architecture as Google's colab-vscode reference client: runtime lifecycle via REST, code execution via Jupyter kernel WebSocket channels, file transfer via the Jupyter Contents API. It holds YOUR Google OAuth refresh token (encrypted on the volume) so agents that cannot perform Google OAuth (ChatGPT, Cursor, simple MCP clients) can still drive Colab. A background task refreshes the runtime proxy token ~5 minutes before its ~1 h expiry, exactly like the reference client. Runs as a non-root container; /data holds token.enc (Fernet-encrypted) plus runtime bookkeeping state.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| colab-mcp-bridge | [lNamelessl/colab-mcp-bridge](https://github.com/lNamelessl/colab-mcp-bridge) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MCP_TOKEN` | (secret) |
| `SECRET_PATH` | (secret) |
| `TOKEN_SECRET` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/colab-mcp-bridge)
