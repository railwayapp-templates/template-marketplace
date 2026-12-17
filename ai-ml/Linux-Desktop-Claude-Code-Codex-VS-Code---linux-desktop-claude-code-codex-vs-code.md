# Deploy Linux Desktop (Claude Code, Codex, VS Code) on Railway

Ubuntu XFCE desktop in your browser with Claude Code, Codex and VS Code

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/linux-desktop-claude-code-codex-vs-code)

## About

Linux Desktop (Claude Code, Codex, VS Code) is a full Ubuntu XFCE desktop that runs in your browser tab, ready for AI-assisted coding: Claude Code, OpenAI Codex, OpenCode and VS Code are installed and on the desktop, next to Chromium and a terminal. Your home folder lives on a volume, so projects, logins and settings survive redeploys.

This template runs the official linuxserver.io Webtop image (Ubuntu 26.04, XFCE), pinned to a tested version, streamed to your browser with Selkies. On first boot a small script installs Node.js, Claude Code, Codex, OpenCode and VS Code into the volume, which takes about a minute; later boots reuse them and start in seconds. The desktop is protected by a login, and Railway checks `/api/health` before sending traffic to a new deploy.

After deploying:

1. Open the Desktop service's **Variables** and copy `PASSWORD`.
2. Open the service's public URL and log in as `admin` with that password.
3. Double-click **Claude Code** (opens a terminal in `~/projects`), **Visual Studio Code**, or the terminal and run `codex` or `opencode`. Sign in to each tool with your own account or API key.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Desktop | `linuxserver/webtop:ubuntu-xfce-c069b8aa-ls16` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Timezone of the desktop (for example Europe/Rome). |
| `PORT` | 3000 | Port the desktop listens on. Leave as is. |
| `TITLE` | Linux Desktop | Browser tab title. |
| `PASSWORD` | (secret) | Password for the desktop login. Generated at deploy. |
| `CUSTOM_USER` | (secret) | Username for the desktop login. |
| `DESKTOP_SETUP` | #!/bin/bash
# Railway Linux desktop: adds Node.js, Claude Code, Codex, OpenCode and VS Code.
# Runs as root at every boot (linuxserver custom-cont-init.d), before the desktop starts.
# Everything is cached on the volume (/config/.devtools), so later boots take seconds.
NODE_VERSION=v26.14.0
VSCODE_VERSION=1.150.0
AGENTS="@anthropic-ai/claude-code@2.1.337 @openai/codex@0.174.0 opencode-ai@1.19.6"

C=/config/.devtools
log() { echo "[devtools] $*"; }
case "$(uname -m)" in
  x86_64) NA=x64; VA=x64 ;;
  aarch64) NA=arm64; VA=arm64 ;;
  *) log "unsupported CPU $(uname -m), skipping"; exit 0 ;;
esac
mkdir -p "$C"
fetch() { curl -fsSL --retry 5 --connect-timeout 20 --max-time 900 "$1"; }

# Node.js
if [ ! -x "$C/node-$NODE_VERSION/bin/node" ]; then
  log "Downloading Node.js $NODE_VERSION"
  rm -rf "$C/node.tmp"; mkdir -p "$C/node.tmp"
  if fetch "https://nodejs.org/dist/$NODE_VERSION/node-$NODE_VERSION-linux-$NA.tar.gz" | tar -xz -C "$C/node.tmp" --strip-components=1; then
    rm -rf "$C/node-$NODE_VERSION"; mv "$C/node.tmp" "$C/node-$NODE_VERSION"
  else log "ERROR: Node.js download failed"; fi
fi
[ -x "$C/node-$NODE_VERSION/bin/node" ] && ln -sfn "$C/node-$NODE_VERSION" "$C/node"

# VS Code
if [ "${INSTALL_VSCODE:-true}" = "true" ] && [ ! -x "$C/vscode-$VSCODE_VERSION/bin/code" ]; then
  log "Downloading VS Code $VSCODE_VERSION"
  rm -rf "$C/vscode.tmp"; mkdir -p "$C/vscode.tmp"
  if fetch "https://update.code.visualstudio.com/$VSCODE_VERSION/linux-$VA/stable" | tar -xz -C "$C/vscode.tmp" --strip-components=1; then
    rm -rf "$C/vscode-$VSCODE_VERSION"; mv "$C/vscode.tmp" "$C/vscode-$VSCODE_VERSION"
  else log "ERROR: VS Code download failed"; fi
fi
[ -x "$C/vscode-$VSCODE_VERSION/bin/code" ] && ln -sfn "$C/vscode-$VSCODE_VERSION" "$C/vscode"

# Coding agents (npm prefix on the volume, owned by the desktop user so they can self-update)
if [ -x "$C/node/bin/node" ] && [ "$(cat "$C/tools/.versions" 2>/dev/null)" != "$NODE_VERSION $AGENTS" ]; then
  log "Installing $AGENTS"
  export PATH="$C/node/bin:$PATH"
  if timeout 900 npm install -g --prefix "$C/tools" --no-fund --no-audit --fetch-retries=5 $AGENTS 2>&1 | tail -3 | sed 's/^/[npm] /'; then
    [ -x "$C/tools/bin/claude" ] && echo "$NODE_VERSION $AGENTS" > "$C/tools/.versions"
  fi
  [ -x "$C/tools/bin/claude" ] || log "ERROR: installing coding agents failed"
fi
chown -R abc:abc "$C" 2>/dev/null

# Commands on PATH (recreated every boot; the image's /usr is not persistent)
for b in node npm npx; do [ -e "$C/node/bin/$b" ] && ln -sfn "$C/node/bin/$b" /usr/local/bin/$b; done
for b in claude codex opencode; do [ -e "$C/tools/bin/$b" ] && ln -sfn "$C/tools/bin/$b" /usr/local/bin/$b; done
cat > /etc/profile.d/devtools.sh <<'P'
export PATH="/config/.devtools/tools/bin:/config/.npm-global/bin:/config/.local/bin:$PATH"
P
grep -q devtools.sh /config/.bashrc 2>/dev/null || echo '. /etc/profile.d/devtools.sh' >> /config/.bashrc
if [ -x "$C/vscode/bin/code" ]; then
  printf '#!/bin/sh\nexec /config/.devtools/vscode/bin/code --no-sandbox "$@"\n' > /usr/local/bin/code; chmod +x /usr/local/bin/code
  cat > /usr/share/applications/code.desktop <<'D'
[Desktop Entry]
Name=Visual Studio Code
Comment=Code editor
Exec=/usr/local/bin/code %F
Icon=/config/.devtools/vscode/resources/app/resources/linux/code.png
Type=Application
Categories=Development;IDE;
StartupWMClass=Code
D
fi
cat > /usr/share/applications/claude-code.desktop <<'D'
[Desktop Entry]
Name=Claude Code
Comment=Open a terminal running Claude Code in ~/projects
Exec=xfce4-terminal --working-directory=/config/projects -x bash -lc "claude; exec bash"
Icon=utilities-terminal
Type=Application
Categories=Development;
D

# Desktop shortcuts (symlinks to the menu entries, which XFCE trusts) and a projects folder, once
mkdir -p /config/projects /config/Desktop
if [ ! -f "$C/.shortcuts-done" ]; then
  for f in code claude-code xfce4-terminal chromium; do
    [ -f "/usr/share/applications/$f.desktop" ] && ln -sfn "/usr/share/applications/$f.desktop" "/config/Desktop/$f.desktop"
  done
  touch "$C/.shortcuts-done"
fi
chown -h abc:abc /config/projects /config/Desktop /config/Desktop/*.desktop 2>/dev/null
log "Ready: $(command -v claude >/dev/null && echo claude) $(command -v codex >/dev/null && echo codex) $(command -v opencode >/dev/null && echo opencode) $(command -v code >/dev/null && echo code) node $("$C/node/bin/node" -v 2>/dev/null)"
exit 0
 | Boot script that installs Node.js, Claude Code, Codex, OpenCode and VS Code on the volume. Leave as is. |
| `INSTALL_VSCODE` | true | Set to false to skip installing VS Code. |

## Configuration

- **Start command:** `/bin/sh -c 'mkdir -p /custom-cont-init.d && printf "%s\n" "$DESKTOP_SETUP" > /custom-cont-init.d/50-devtools && chmod +x /custom-cont-init.d/50-devtools; exec /init'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/linux-desktop-claude-code-codex-vs-code)
