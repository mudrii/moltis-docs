# Installation

Moltis is distributed as a single self-contained binary for macOS, Linux, and Docker. Choose the installation method that best fits your environment.

## Quick Install (Recommended)

The fastest way to get started on macOS or Linux:

```bash
curl -fsSL https://www.moltis.org/install.sh | sh
```

This downloads the latest release for your platform and installs it to `~/.local/bin`. The installer automatically detects your OS and architecture (x86_64, aarch64, armv7, i686) and selects the appropriate installation method.

### Installer Features

- **Cross-platform**: Supports macOS (Darwin), Linux, and Windows
- **Smart method selection**: Detects OS and installed package managers
- **Fallback chain**: Tries package manager first, falls back to binary download
- **Checksum verification**: Validates binary integrity via SHA-256
- **Shared assets**: Installs web UI assets and WASM modules to `~/.moltis/share`
- **PATH detection**: Alerts if install directory is not in PATH

### Installer Options

```bash
# Skip Homebrew (useful on macOS without brew)
curl -fsSL https://www.moltis.org/install.sh | sh -s -- --no-homebrew

# Force specific installation method
curl -fsSL https://www.moltis.org/install.sh | sh -s -- --method=binary
curl -fsSL https://www.moltis.org/install.sh | sh -s -- --method=deb
curl -fsSL https://www.moltis.org/install.sh | sh -s -- --method=rpm

# Install specific version
curl -fsSL https://www.moltis.org/install.sh | sh -s -- --version=0.10.18

# Set custom installation directory
INSTALL_DIR=~/.local/bin curl -fsSL https://www.moltis.org/install.sh | sh
```

## Package Managers

### Homebrew (macOS and Linux)

For macOS and Linux users with Homebrew installed:

```bash
brew install moltis-org/tap/moltis
```

Update to the latest version:

```bash
brew upgrade moltis
```

Uninstall:

```bash
brew uninstall moltis
```

## Linux Package Distributions

Moltis publishes native packages for major Linux distributions with automatic dependency resolution.

### Debian / Ubuntu (.deb)

```bash
# Download the latest .deb package
curl -LO https://github.com/moltis-org/moltis/releases/latest/download/moltis_amd64.deb

# For ARM64 (Apple Silicon, Raspberry Pi, etc.)
curl -LO https://github.com/moltis-org/moltis/releases/latest/download/moltis_arm64.deb

# Install
sudo dpkg -i moltis_amd64.deb

# If dependencies are missing, install them
sudo apt-get install -f
```

### Fedora / RHEL / CentOS (.rpm)

```bash
# Download the latest .rpm package
curl -LO https://github.com/moltis-org/moltis/releases/latest/download/moltis.x86_64.rpm

# For ARM64
curl -LO https://github.com/moltis-org/moltis/releases/latest/download/moltis.aarch64.rpm

# Install with dnf (modern systems)
sudo dnf install ./moltis.x86_64.rpm

# Or with yum (older systems)
sudo yum install ./moltis.x86_64.rpm

# Or with rpm directly
sudo rpm -i moltis.x86_64.rpm
```

### Arch Linux (.pkg.tar.zst)

```bash
# Download the latest Arch package
curl -LO https://github.com/moltis-org/moltis/releases/latest/download/moltis.pkg.tar.zst

# Install
sudo pacman -U moltis.pkg.tar.zst
```

### Snap (Universal Linux)

```bash
sudo snap install moltis
```

Snap packages automatically update to the latest version. To check for updates:

```bash
sudo snap refresh moltis
```

### AppImage (Universal Linux)

AppImage is a portable format that runs on any Linux distribution without installation:

```bash
# Download
curl -LO https://github.com/moltis-org/moltis/releases/latest/download/moltis.AppImage
chmod +x moltis.AppImage

# Run directly
./moltis.AppImage

# Or move to PATH
mkdir -p ~/.local/bin
mv moltis.AppImage ~/.local/bin/moltis
moltis
```

## Docker

Moltis publishes multi-architecture container images to GitHub Container Registry supporting both `linux/amd64` and `linux/arm64`.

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

Open https://localhost:13131 in your browser. The container generates a self-signed TLS certificate on first run; browsers show a security warning until you trust the CA (download from `http://localhost:13132/certs/ca.pem`).

### Port Mapping

| Port | Purpose |
|------|------|
| 13131 | Gateway (HTTPS) — web UI, API, WebSocket |
| 13132 | HTTP — CA certificate download for TLS trust |
| 1455 | OAuth callback — required for OpenAI Codex and other OAuth providers |

### Volume Mounts

Moltis requires two persistent volumes:

```bash
# Named volumes (recommended for data preservation)
-v moltis-config:/home/moltis/.config/moltis  # Configuration: moltis.toml, credentials
-v moltis-data:/home/moltis/.moltis           # Data: databases, sessions, memory

# Bind mounts (easier to edit config on host)
-v ./config:/home/moltis/.config/moltis
-v ./data:/home/moltis/.moltis
```

### Docker Socket for Sandboxing

For full sandbox isolation, mount the container runtime socket:

```bash
# Docker
-v /var/run/docker.sock:/var/run/docker.sock

# Podman (rootless)
-v /run/user/$(id -u)/podman/podman.sock:/var/run/docker.sock

# Podman (rootful)
-v /run/podman/podman.sock:/var/run/docker.sock
```

Without the socket, Moltis falls back to a restricted-host sandbox with environment clearing and resource limits, but no filesystem or network isolation.

### Docker Compose

```yaml
services:
  moltis:
    image: ghcr.io/moltis-org/moltis:latest
    container_name: moltis
    restart: unless-stopped
    ports:
      - "13131:13131"  # HTTPS gateway
      - "13132:13132"  # CA certificate download
      - "1455:1455"    # OAuth callback
    volumes:
      - ./config:/home/moltis/.config/moltis
      - ./data:/home/moltis/.moltis
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      MOLTIS_CONFIG_DIR: /home/moltis/.config/moltis
      MOLTIS_DATA_DIR: /home/moltis/.moltis
```

### Podman Support

Moltis is compatible with Podman (Docker-compatible API):

```bash
# Enable Podman socket (rootless)
systemctl --user enable --now podman.socket

# Run with Podman
podman run -d \
  -v /run/user/$(id -u)/podman/podman.sock:/var/run/docker.sock \
  ghcr.io/moltis-org/moltis:latest
```

## Build from Source

### Prerequisites

- **Rust 1.91 or later** (install via [rustup](https://rustup.rs/))
- **C compiler** (gcc, clang, or MSVC for native dependencies)
- **just** command runner: `cargo install just` or `brew install just`
- **Node.js** (for building Tailwind CSS UI)
- **WASM target**: The build script adds `wasm32-wasip2` automatically

### Clone and Build

```bash
git clone https://github.com/moltis-org/moltis.git
cd moltis

# Build Tailwind CSS (style.css is gitignored)
just build-css

# Build in release mode
just build-release

# For full build including WASM sandbox tools
just build-release-with-wasm
```

The binary is at `target/release/moltis`.

### Install via Cargo

```bash
cargo install moltis --git https://github.com/moltis-org/moltis
```

### Platform-Specific Notes

**macOS**: Requires Xcode Command Line Tools:

```bash
xcode-select --install
```

**Linux (Ubuntu/Debian)**: Install build essentials:

```bash
sudo apt-get install -y build-essential libssl-dev pkg-config
```

**Linux (Fedora/RHEL)**: Install development tools:

```bash
sudo dnf groupinstall "Development Tools"
```

## Cloud Deployments

Moltis can be deployed to managed cloud platforms with persistent storage. All cloud deployments use the Docker image and require:

- `--no-tls` or `MOLTIS_NO_TLS=true` (the cloud platform terminates TLS)
- `--bind 0.0.0.0` (for container networking)
- Persistent storage mounted at `/data` for config and databases
- `MOLTIS_PASSWORD` environment variable for initial authentication

### Fly.io

Fly.io includes a pre-configured `fly.toml` for zero-config deployment:

```bash
# Install Fly CLI
curl -L https://fly.io/install.sh | sh

# Deploy using fly.toml from repository
fly launch --image ghcr.io/moltis-org/moltis:latest

# Set your password
fly secrets set MOLTIS_PASSWORD="your-secure-password"

# Create persistent volume (1 GB)
fly volumes create moltis_data --region iad --size 1

# View logs
fly logs

# Set custom domain
fly certs add your-domain.com
```

Fly.io provides:
- Auto-scaling (machines stop when idle)
- Automatic TLS termination
- Global CDN
- Built-in monitoring

### Render

Render includes a `render.yaml` blueprint:

```bash
# Option 1: Click deploy button
# https://render.com/deploy?repo=https://github.com/moltis-org/moltis

# Option 2: Manual deployment
# 1. Go to Dashboard > New > Blueprint
# 2. Connect your Moltis repository fork
# 3. Render auto-detects render.yaml
```

Render provides:
- Persistent disk (1 GB at `/data`)
- Zero-downtime deploys
- Environment variable management via dashboard
- Health checks automatically configured

### Railway

Railway configuration is available in `railway.json`:

```bash
# Create project and add Docker image service
# Set environment variables in Railway dashboard
# Rail auto-injects $PORT variable
```

### DigitalOcean App Platform

```bash
# 1. Go to Apps > Create App
# 2. Choose Container Image source
# 3. Set image: ghcr.io/moltis-org/moltis:latest
# 4. Run command: moltis --bind 0.0.0.0 --port 8080 --no-tls
# 5. Set environment variables:
#    MOLTIS_DATA_DIR=/data
#    MOLTIS_PASSWORD=your-password
# 6. Set HTTP port to 8080
```

**Note**: DigitalOcean App Platform does not include persistent storage. For persistent deployments, use DigitalOcean Droplets with Docker instead.

### Coolify (Self-Hosted VPS)

Coolify deployments on Hetzner, DigitalOcean Droplets, or other VPS providers support full sandboxing:

```bash
# Use example Docker Compose configuration
docker compose -f examples/docker-compose.coolify.yml up -d

# Set password before first deploy
MOLTIS_PASSWORD="your-password" docker compose up -d
```

Coolify provides:
- Reverse proxy with automatic HTTPS
- Docker socket mount for sandbox execution
- Persistent volume management

## First Run

After installation, start Moltis:

```bash
moltis
```

The startup message shows:

```
🚀 Moltis gateway starting...
🌐 Open http://localhost:13131 in your browser
```

### Initial Setup (First Time)

1. **Open the UI**: Navigate to `http://localhost:13131` in your browser (or `https://localhost:13131` if using TLS)

2. **Trust the TLS certificate** (if using HTTPS with self-signed cert):
   - Browsers show a security warning
   - Download the CA certificate from `http://localhost:<port+1>/certs/ca.pem`
   - Import into your system's certificate store

3. **Network Access Setup**: If accessing from a non-localhost address (e.g., over network):
   - A one-time setup code is printed to the terminal
   - Remote connections trigger authentication setup
   - Use the code to configure a password or passkey

4. **Configure LLM Provider**:
   - Go to **Settings > Providers**
   - Enter API key for your provider (Anthropic, OpenAI, Gemini, etc.)
   - Or complete OAuth flow for supported providers

5. **Start Chatting**:
   - Click the **Chat** tab
   - Select a model
   - Type your message

### Configuration Files

After first run, Moltis creates:

```
~/.config/moltis/
  moltis.toml           # Main configuration file (edit this)
  provider_keys.json    # Encrypted provider API keys
  cert.pem              # Self-signed TLS certificate
  key.pem               # TLS private key

~/.moltis/
  moltis.db            # SQLite database (sessions, message history, etc.)
  network-audit.jsonl  # Network audit log
  moltis.log           # Application logs
  share/               # Web UI assets (auto-installed)
```

## Verify Installation

```bash
moltis --version
# Expected: moltis v0.10.18

moltis --help
# Shows available commands
```

## Updating

### Via Homebrew

```bash
brew upgrade moltis
```

### Via Snap

```bash
sudo snap refresh moltis
```

### From Source

```bash
cd moltis
git pull origin main
just build-css
just build-release
./target/release/moltis
```

### Manual Binary Update

Re-run the installer to download the latest binary:

```bash
curl -fsSL https://www.moltis.org/install.sh | sh
```

## Uninstalling

### Homebrew

```bash
brew uninstall moltis
```

### Snap

```bash
sudo snap remove moltis
```

### Manual Binary

```bash
rm ~/.local/bin/moltis
```

### Remove Data

```bash
# Configuration files
rm -rf ~/.config/moltis

# Data (sessions, databases, memory files)
rm -rf ~/.moltis
```

**Warning**: This permanently deletes all conversations, sessions, memory, and settings.

## Service Installation (Auto-Start)

Install Moltis as a background service that starts on boot:

```bash
moltis service install
```

Service configuration:

| Platform | Service file | Init system |
|----------|---|---|
| macOS | `~/Library/LaunchAgents/org.moltis.gateway.plist` | launchd |
| Linux | `~/.config/systemd/user/moltis.service` | systemd |

Both auto-start on boot and restart on failure with 10-second cooldown.

### Service Commands

```bash
# Manage service
moltis service install [--bind ADDR] [--port PORT] [--log-level LEVEL]
moltis service status    # Show running/stopped status and PID
moltis service start
moltis service stop
moltis service restart
moltis service logs      # Show log file path
moltis service uninstall # Stop and remove service
```

## Installation Troubleshooting

### "moltis: command not found"

The installation directory is not in your PATH. Add it:

```bash
# Bash/Zsh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Fish
fish_add_path ~/.local/bin
```

### "Permission denied" on macOS app

MacOS blocks unsigned binaries. Remove the quarantine attribute:

```bash
xattr -d com.apple.quarantine ~/.local/bin/moltis
```

### Docker "Permission denied" on socket

The Moltis container user needs docker group access:

```bash
docker exec -u root moltis usermod -aG docker moltis
```

Or use Podman (rootless by default).

### Build fails on macOS

Install Xcode Command Line Tools:

```bash
xcode-select --install
```

### Port already in use

Moltis randomly selects a port on first run to avoid conflicts. To use a specific port:

```bash
moltis --port 8080
```

Or edit `~/.config/moltis/moltis.toml`:

```toml
[server]
port = 8080
```
