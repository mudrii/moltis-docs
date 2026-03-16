# Moltis Deployment Guide

## Overview

Moltis is a Rust-native AI assistant available as a multi-architecture Docker image (`linux/amd64` and `linux/arm64`) published to `ghcr.io/moltis-org/moltis`. It can be deployed to any cloud provider supporting container images, as well as on-premises using Docker, Podman, or systemd services.

## Common Configuration

Regardless of deployment platform, the following settings are critical:

### TLS Configuration

All major cloud providers terminate TLS at the edge. Moltis must run in plain HTTP mode:

- **`--no-tls` or `MOLTIS_NO_TLS=true`**: Disable TLS (provider handles HTTPS)
- **`MOLTIS_BEHIND_PROXY=true`**: When behind a TLS-terminating reverse proxy
- **`MOLTIS_ALLOW_TLS_BEHIND_PROXY=true`**: For HTTPS-upstream proxy setups (explicit opt-in)

**Warning**: If requests are redirected to `:13131`, Moltis TLS is still enabled. Use `--no-tls` to disable.

### Networking

- **`--bind 0.0.0.0`**: Bind all interfaces (required for container networking)
- **`--port <PORT>`**: Listen port (must match cloud provider's expected internal port)

### Data Persistence

- **`MOLTIS_CONFIG_DIR=/data/config`**: Configuration directory (moltis.toml, credentials)
- **`MOLTIS_DATA_DIR=/data`**: Data directory (databases, sessions, memory)

### Platform Awareness

- **`MOLTIS_DEPLOY_PLATFORM`**: Set to provider name (e.g., `flyio`, `digitalocean`, `render`) to hide local-only providers (local-llm, Ollama) from setup page

### Authentication

- **`MOLTIS_PASSWORD`**: Set initial password via environment variable to skip browser setup wizard

### Docker-in-Docker Limitations

Most cloud providers do not support Docker-in-Docker. Sandboxed command execution (LLM running shell commands in isolated containers) will not work on these platforms. Functionality falls back to restricted-host sandbox (env clearing, PATH restriction, resource limits).

Self-hosted platforms (Coolify on Hetzner) can mount the Docker socket for full sandbox support.

## Docker (Local & Self-Hosted)

### Quick Start

```bash
docker run -d \
  --name moltis \
  -p 13131:13131 \
  -p 13132:13132 \
  -p 1455:1455 \
  -v moltis-config:/home/moltis/.config/moltis \
  -v moltis-data:/home/moltis/.moltis \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/moltis-org/moltis:latest
```

Open https://localhost:13131 and configure your LLM provider.

### Ports

| Port | Purpose |
|------|--------|
| 13131 | Gateway (HTTPS) — web UI, API, WebSocket |
| 13132 | HTTP — CA certificate download (TLS trust) |
| 1455 | OAuth callback — required for OpenAI Codex and others with pre-registered redirect URIs |

### Volumes

| Path | Contents |
|------|----------|
| `/home/moltis/.config/moltis` | Configuration: moltis.toml, credentials.json, mcp-servers.json |
| `/home/moltis/.moltis` | Runtime data: databases, sessions, memory files, logs |

### Docker Socket (Sandbox Execution)

Moltis runs LLM-generated commands in isolated containers for security. Mount the host Docker socket:

```bash
-v /var/run/docker.sock:/var/run/docker.sock
```

**Without socket**: Falls back to restricted-host sandbox (env clearing, restricted PATH, ulimit) with no filesystem isolation.

**Security**: Mounting the Docker socket gives container access equivalent to root on the host. Only run Moltis from trusted sources (`ghcr.io/moltis-org/moltis`).

### Discovering Host Data Path

If Moltis container's data mount differs from the host path, Moltis attempts to auto-discover the host path via `docker inspect`/`podman inspect`. If auto-discovery fails, add to `/home/moltis/.config/moltis/moltis.toml`:

```toml
[tools.exec.sandbox]
host_data_dir = "/absolute/host/path/to/data"
```

For bind mount `-v ./data:/home/moltis/.moltis`, use the resolved host path to `./data`.

### Docker Compose

```yaml
services:
  moltis:
    image: ghcr.io/moltis-org/moltis:latest
    container_name: moltis
    restart: unless-stopped
    ports:
      - "13131:13131"
      - "13132:13132"
      - "1455:1455"   # OAuth callback
    volumes:
      - ./config:/home/moltis/.config/moltis
      - ./data:/home/moltis/.moltis
      - /var/run/docker.sock:/var/run/docker.sock
```

### Podman Support

Moltis works with Podman using its Docker-compatible API:

```bash
# Podman rootless
podman run -d \
  --name moltis \
  -p 13131:13131 \
  -p 13132:13132 \
  -p 1455:1455 \
  -v moltis-config:/home/moltis/.config/moltis \
  -v moltis-data:/home/moltis/.moltis \
  -v /run/user/$(id -u)/podman/podman.sock:/var/run/docker.sock \
  ghcr.io/moltis-org/moltis:latest

# Podman rootful
podman run -d \
  --name moltis \
  -p 13131:13131 \
  -p 13132:13132 \
  -p 1455:1455 \
  -v moltis-config:/home/moltis/.config/moltis \
  -v moltis-data:/home/moltis/.moltis \
  -v /run/podman/podman.sock:/var/run/docker.sock \
  ghcr.io/moltis-org/moltis:latest
```

Enable socket service first:

```bash
# Rootless
systemctl --user enable --now podman.socket

# Rootful
sudo systemctl enable --now podman.socket
```

### Browser Sandbox in Docker

When Moltis launches a sandboxed browser, the browser container is a sibling on the host. Moltis connects to `127.0.0.1` (its own loopback), which doesn't reach the browser.

Add to `/home/moltis/.config/moltis/moltis.toml`:

```toml
[tools.browser]
container_host = "host.docker.internal"
```

On Linux, add `--add-host` to the container:

```bash
docker run -d \
  --name moltis \
  --add-host=host.docker.internal:host-gateway \
  -p 13131:13131 \
  -p 13132:13132 \
  -p 1455:1455 \
  -v moltis-config:/home/moltis/.config/moltis \
  -v moltis-data:/home/moltis/.moltis \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/moltis-org/moltis:latest
```

### OrbStack

OrbStack on macOS works identically to Docker — use the same socket path (`/var/run/docker.sock`).

### Trusting Self-Signed TLS Certificate

Moltis generates a self-signed CA on first run. Download and trust it:

```bash
# Download CA certificate
curl -o moltis-ca.pem http://localhost:13132/certs/ca.pem

# macOS — add to system Keychain
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain moltis-ca.pem

# Linux (Debian/Ubuntu)
sudo cp moltis-ca.pem /usr/local/share/ca-certificates/moltis-ca.crt
sudo update-ca-certificates
```

After trusting, restart your browser. The warning will not appear again (CA persists in config volume).

### Environment Variables

| Variable | Description |
|----------|-------------|
| `MOLTIS_CONFIG_DIR` | Override config directory (default: `~/.config/moltis`) |
| `MOLTIS_DATA_DIR` | Override data directory (default: `~/.moltis`) |
| `MOLTIS_PASSWORD` | Pre-configure initial password |
| `MOLTIS_PROVIDER` | Bootstrap with one LLM provider (e.g., `openai`, `anthropic`) |
| `MOLTIS_API_KEY` | API key for bootstrap provider |

Example unattended bootstrap:

```bash
docker run -d \
  --name moltis \
  -p 13131:13131 \
  -p 13132:13132 \
  -p 1455:1455 \
  -e MOLTIS_PASSWORD="change-me" \
  -e MOLTIS_PROVIDER="openai" \
  -e MOLTIS_API_KEY="sk-..." \
  -v moltis-config:/home/moltis/.config/moltis \
  -v moltis-data:/home/moltis/.moltis \
  ghcr.io/moltis-org/moltis:latest
```

### API Keys and `[env]` Section

Three ways to provide API keys:

1. **Generic bootstrap** (one provider):
   ```yaml
   environment:
     MOLTIS_PASSWORD: "change-me"
     MOLTIS_PROVIDER: "openai"
     MOLTIS_API_KEY: "sk-..."
   ```

2. **Provider-specific flags**:
   ```bash
   docker run -e BRAVE_API_KEY=... -e OPENROUTER_API_KEY=... ...
   ```

3. **`moltis.toml` `[env]` section**:
   ```toml
   [env]
   BRAVE_API_KEY = "your-key"
   OPENROUTER_API_KEY = "sk-or-..."
   ```

Precedence (highest wins):
1. Host/docker -e environment variables
2. Config file `[env]` section
3. Settings UI environment variables

### Building Locally

```bash
# Single architecture
docker build -t moltis:local .

# Multi-architecture (requires buildx)
docker buildx build --platform linux/amd64,linux/arm64 -t moltis:local .
```

## Coolify (Self-Hosted VPS, e.g., Hetzner)

Coolify deployments can run Moltis with sandboxed execution by mounting the host Docker socket.

- Use `examples/docker-compose.coolify.yml` as starting point
- Run with `--no-tls` (Coolify proxies HTTPS)
- Set `MOLTIS_BEHIND_PROXY=true` for correct client IP/auth
- Mount `/var/run/docker.sock:/var/run/docker.sock` for sandbox execution

Key points:
- Set `MOLTIS_PASSWORD` in Coolify UI before first deploy
- Set `SERVICE_FQDN_MOLTIS_13131` to your domain
- Keep `--no-tls` behind Coolify proxy

Start with:
```bash
docker compose up -d
docker compose logs -f moltis
```

## Fly.io

The repository includes `fly.toml` configured and ready to use.

### Quick Start

```bash
# Install Fly CLI
curl -L https://fly.io/install.sh | sh

# Launch from repo
fly launch --image ghcr.io/moltis-org/moltis:latest

# Set password
fly secrets set MOLTIS_PASSWORD="your-password"

# Create persistent storage
fly volumes create moltis_data --region iad --size 1
```

### Configuration

- **Image**: `ghcr.io/moltis-org/moltis:latest`
- **Port**: Internal 8080 (Fly terminates TLS)
- **Storage**: Fly Volume at `/data` persists database, sessions, memory
- **Auto-scaling**: Machines stop when idle, start on incoming requests
- **Health check**: `/health` endpoint (HTTP 200)

### Custom Domain

```bash
fly certs add your-domain.com
```

Then point CNAME to `your-app.fly.dev`.

### fly.toml Configuration

```toml
[build]
image = 'ghcr.io/moltis-org/moltis:0.10.18'

[env]
MOLTIS_BEHIND_PROXY    = 'true'
MOLTIS_CONFIG_DIR      = '/data/config'
MOLTIS_DATA_DIR        = '/data'
MOLTIS_DEPLOY_PLATFORM = 'flyio'
MOLTIS_NO_TLS          = 'true'

[processes]
app = '--bind 0.0.0.0 --port 8080 --no-tls'

[[mounts]]
destination = '/data'
source      = 'moltis_data'

[http_service]
auto_start_machines  = true
auto_stop_machines   = 'stop'
force_https          = true
internal_port        = 8080
min_machines_running = 0

[[http_service.checks]]
grace_period = '10s'
interval     = '30s'
method       = 'GET'
path         = '/health'
timeout      = '5s'
```

## DigitalOcean App Platform

[![Deploy to DO](https://www.deploytodo.com/do-btn-blue.svg)](https://cloud.digitalocean.com/apps/new?repo=https://github.com/moltis-org/moltis/tree/main)

Click the button above or create manually:

1. **Apps** > **Create App**
2. Choose **Container Image** source
3. Image: `ghcr.io/moltis-org/moltis:latest`
4. Run command: `moltis --bind 0.0.0.0 --port 8080 --no-tls`
5. Environment variables:
   - `MOLTIS_DATA_DIR` = `/data`
   - `MOLTIS_PASSWORD` = your password
6. HTTP port: `8080`

### Limitation

DigitalOcean App Platform does not support persistent disks for image-based services. Data is lost on redeployment. For persistent storage, use a DigitalOcean Droplet with Docker instead.

## Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/moltis-org/moltis)

The repository includes `render.yaml` blueprint. Click the button above or:

1. **Dashboard** > **New** > **Blueprint**
2. Connect your Moltis repository fork
3. Render detects `render.yaml` and configures automatically

### Configuration

- **Port**: 10000 (Render default)
- **Persistent disk**: 1 GB at `/tmp/moltis`
- **Environment**: Set `MOLTIS_PASSWORD` in dashboard

### render.yaml Configuration

```yaml
services:
  - type: web
    name: moltis
    runtime: image
    image:
      url: ghcr.io/moltis-org/moltis:0.10.18
    plan: free
    healthCheckPath: /health
    envVars:
      - key: MOLTIS_NO_TLS
        value: "true"
      - key: MOLTIS_CONFIG_DIR
        value: /tmp/moltis/config
      - key: MOLTIS_DATA_DIR
        value: /tmp/moltis
      - key: MOLTIS_BEHIND_PROXY
        value: "true"
      - key: MOLTIS_DEPLOY_PLATFORM
        value: render
    dockerCommand: moltis --bind 0.0.0.0 --port 10000 --no-tls
```

## OAuth Providers (OpenAI Codex, GitHub Copilot)

OAuth providers redirecting to `localhost` cannot complete when Moltis runs on a remote server — `localhost` on the browser points to the user's machine, not the cloud instance.

**Use CLI authentication instead**:

```bash
# Fly.io
fly ssh console -C "moltis auth login --provider openai-codex"

# DigitalOcean Droplet
docker exec -it moltis moltis auth login --provider openai-codex

# Generic container
docker exec -it <container> moltis auth login --provider openai-codex
```

The CLI opens a browser on the machine where you run the command. After login, tokens are saved to the config volume and picked up by the running gateway automatically — no restart needed.

**GitHub Copilot** uses device-flow auth (code you enter on github.com), so it works from the web UI without this workaround.

## Health Checks

All cloud providers should use the `/health` endpoint:

- **Path**: `/health`
- **Method**: `GET`
- **Expected status**: `200`

## Authentication Setup

On first launch, Moltis requires a password or passkey. In cloud deployments, set `MOLTIS_PASSWORD` before deploying:

```bash
# Fly.io
fly secrets set MOLTIS_PASSWORD="your-secure-password"
```

For Render and DigitalOcean, set in the dashboard's environment settings.

When accessing from a non-localhost address, a setup code is printed to logs:

```bash
docker logs moltis 2>&1 | grep -i setup
```

## Linux Systemd Service

For traditional Linux servers, create a systemd service:

```ini
[Unit]
Description=Moltis AI Assistant
After=network.target

[Service]
Type=simple
User=moltis
WorkingDirectory=/home/moltis
ExecStart=/usr/local/bin/moltis --bind 0.0.0.0 --port 13131
Restart=on-failure
RestartSec=10
Environment="MOLTIS_CONFIG_DIR=/home/moltis/.config/moltis"
Environment="MOLTIS_DATA_DIR=/home/moltis/.moltis"

[Install]
WantedBy=multi-user.target
```

Save as `/etc/systemd/system/moltis.service`, then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable moltis
sudo systemctl start moltis
sudo systemctl status moltis
```

## Monitoring and Logging

Moltis exposes a Prometheus metrics endpoint at `/metrics` (when built with `prometheus` feature, default enabled):

```bash
curl http://localhost:18789/metrics
```

Metrics include:
- HTTP requests, latency, and in-flight counts
- LLM completions, token usage, errors
- Tool execution counts and durations
- Session and cron job metrics
- WebSocket connection counts

JSON endpoints for web UI:
- `GET /api/metrics` — Full metrics snapshot
- `GET /api/metrics/summary` — Lightweight counts
- `GET /api/metrics/history` — Time-series data (10-second intervals, 7-day retention)

History is persisted to SQLite for survival across restarts.

## Troubleshooting

### Setup Code Not Appearing

The setup code only appears when accessing from a non-localhost address. For local access via `localhost`, no code is needed. For network access, wait a few seconds for gateway startup, then check logs:

```bash
docker logs moltis 2>&1 | grep -i setup
```

### OAuth Error: "unknown_error"

Port 1455 (OAuth callback) is not reachable from your browser. Ensure it's published:

```bash
-p 1455:1455
```

For remote cloud VMs, authenticate via CLI instead (see OAuth Providers section).

### Permission Denied on Bind Mounts

Ensure directories exist and are writable:

```bash
mkdir -p ./config ./data
chmod 755 ./config ./data
```

Container runs as user `moltis` (UID 1000). If permission errors occur:

```bash
sudo chown -R 1000:1000 ./config ./data
```

### Cannot Connect to Docker Daemon

The Docker socket is not mounted or user lacks permission:

```bash
docker exec moltis ls -la /var/run/docker.sock
```

Verify the mount flag and that the host Docker socket exists.
