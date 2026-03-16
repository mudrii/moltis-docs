# Moltis Features: Voice, Browser Automation, MCP, Skills, Hooks, Cron, and Sandbox

Moltis v0.10.18 ships with comprehensive features enabling AI agents to interact with voice, browse the web, integrate external tools via MCP, extend capabilities with skills, trigger on events via hooks, schedule recurring work with cron, and execute commands in isolated sandboxes.

## Voice Services (TTS/STT)

Voice services enable text-to-speech and speech-to-text capabilities through the `moltis-voice` crate. Both are feature-gated (enabled by default) and support cloud and local providers.

### Text-to-Speech Providers

Moltis supports 5 TTS providers across cloud and local:

| Provider | Type | Setup | Voice Count | Notes |
|----------|------|-------|-------------|-------|
| **ElevenLabs** | Cloud | API key | 32+ | Fast, high quality, voice cloning |
| **OpenAI** | Cloud | API key | 6 | Integrated with OpenAI provider |
| **Google Cloud** | Cloud | API key | 100+ | Neural voices, multiple languages |
| **Piper** | Local | Binary + ONNX model | 100+ | Offline, ~300MB, fast synthesis |
| **Coqui** | Local | Server + models | 100+ | Self-hosted, voice cloning capable |

### Speech-to-Text Providers

Moltis supports 8 STT providers:

| Provider | Type | Setup | Languages | Notes |
|----------|------|-------|-----------|-------|
| **OpenAI Whisper** | Cloud | API key | 99 | State-of-the-art accuracy |
| **Groq** | Cloud | API key | Multiple | Very fast inference |
| **Deepgram** | Cloud | API key | Multiple | Optimized for streaming |
| **Google Cloud** | Cloud | API key | 100+ | Neural speech recognition |
| **Mistral Voxtral** | Cloud | API key | Multiple | Fast, low latency |
| **Voxtral Local** | Local | vLLM server | 13 | Open-weights, self-hosted |
| **whisper.cpp** | Local | Binary + GGML model | Multiple | Offline, lightweight |
| **sherpa-onnx** | Local | Binary + ONNX model | Multiple | Streaming-capable, fast |

### Audio Format Support

Voice tools support multiple audio formats:
- **MP3** (default) - Widely compatible
- **Opus/OGG** - Good for Telegram voice notes
- **AAC** - Apple devices
- **PCM** - Raw audio for processing

### Configuration

```toml
[voice.tts]
enabled = true
provider = "elevenlabs"      # Auto-select first if omitted
max_text_length = 2000

[voice.tts.elevenlabs]
api_key = "sk-..."
voice_id = "21m00Tcm4TlvDq8ikWAM"  # Rachel
model = "eleven_flash_v2_5"
stability = 0.5
similarity_boost = 0.75

[voice.stt]
enabled = true
provider = "whisper"

[voice.stt.whisper]
model = "whisper-1"
language = "en"
```

### RPC Methods

**TTS**:
- `tts.status` - Get current status and configuration
- `tts.providers` - List available providers and their setup status
- `tts.enable` - Enable TTS with optional provider
- `tts.disable` - Disable TTS
- `tts.convert` - Convert text to speech audio
- `tts.setProvider` - Change active provider

**STT**:
- `stt.status` - Get current status
- `stt.providers` - List available providers
- `stt.transcribe` - Transcribe audio to text
- `stt.setProvider` - Change active provider

### Auto-Speak Modes

| Mode | Behavior |
|------|----------|
| `always` | Speak all AI responses |
| `off` | Never auto-speak (default) |
| `inbound` | Only when user sent voice input |
| `tagged` | Only with explicit `[[tts]]` markup |

### Local Provider Setup

**Piper TTS** (recommended for offline)
```bash
pip install piper-tts
curl -L -o ~/.moltis/models/en_US-lessac-medium.onnx \
  https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/lessac/medium/en_US-lessac-medium.onnx
```

**whisper.cpp** (offline STT)
```bash
brew install whisper-cpp
curl -L -o ~/.moltis/models/ggml-base.en.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.en.bin
```

**Voxtral via vLLM** (streaming STT)
```bash
pip install "vllm[audio]"
vllm serve mistralai/Voxtral-Mini-3B-2507
```

## Browser Automation

Browser automation via Chrome DevTools Protocol (CDP) enables agents to interact with JavaScript-heavy websites, fill forms, click buttons, and capture screenshots.

### Architecture

The `moltis-browser` crate implements a pool-based architecture:

- **BrowserTool** - AgentTool wrapper for LLM
- **BrowserManager** - High-level action API (navigate, click, type, etc.)
- **BrowserPool** - Chrome instance management and lifecycle
- **Snapshot** - DOM element extraction and reference assignment

### Configuration

```toml
[tools.browser]
enabled = true
headless = true               # Run without visible window
viewport_width = 2560
viewport_height = 1440
device_scale_factor = 2.0     # Retina scaling

max_instances = 0             # 0 = unlimited (memory-limited)
memory_limit_percent = 90     # Block new instances at 90% memory
idle_timeout_secs = 300       # Close idle browsers after 5 min
navigation_timeout_ms = 30000 # Page load timeout

allowed_domains = ["docs.example.com", "*.github.com"]
sandbox_image = "browserless/chrome"
```

### Browser Actions

| Action | Parameters | Description |
|--------|------------|-------------|
| `navigate` | `url` | Go to a URL |
| `snapshot` | - | Get DOM with element refs |
| `screenshot` | `full_page` (optional) | Capture page image |
| `click` | `ref_` | Click element by reference |
| `type` | `ref_`, `text` | Type into element |
| `scroll` | `x`, `y`, `ref_` (optional) | Scroll page/element |
| `evaluate` | `code` | Run JavaScript in page |
| `wait` | `selector` or `ref_` | Wait for element |
| `get_url` | - | Get current URL |
| `get_title` | - | Get page title |
| `back` | - | Go back in history |
| `forward` | - | Go forward |
| `refresh` | - | Reload page |
| `close` | - | Close browser session |

### Element Reference System

The snapshot action extracts interactive elements and assigns numeric references. This provides:

- **Stability**: References don't break with minor page updates
- **Security**: No CSS selectors exposed to the model
- **Reliability**: Elements identified by role/content, not fragile paths

**Extracted Info**:
```json
{
  "ref_": 1,
  "tag": "button",
  "role": "button",
  "text": "Submit",
  "placeholder": null,
  "aria_label": "Submit form",
  "visible": true,
  "bounds": { "x": 100, "y": 200, "width": 80, "height": 40 }
}
```

### Session Tracking

The browser tool automatically tracks and reuses session IDs. After `navigate` creates a session, subsequent actions inject `session_id` automatically, preventing pool exhaustion.

### Sandbox Integration

Browser sandbox mode **automatically follows the session's sandbox mode**. When a session uses sandbox mode, Chrome runs in a Docker container with network/filesystem isolation. Otherwise, it runs on the host with `--no-sandbox`.

### Host Mode Browser Detection

Moltis automatically detects installed Chromium-based browsers in priority order:

1. Custom path from `chrome_path` config
2. `CHROME` environment variable
3. Platform-specific app bundles (macOS: `/Applications/Google Chrome.app`, Windows: `C:\Program Files\Google\Chrome\Application\chrome.exe`)
4. PATH executables: `chrome`, `chromium`, `msedge`, `brave`, `opera`, `vivaldi`, `arc`

Supported browsers: Chrome, Chromium, Edge, Brave, Opera, Vivaldi, Arc (macOS).

### Metrics

When metrics feature enabled:
- `moltis_browser_instances_active` - Currently running browsers
- `moltis_browser_instances_created_total` - Total browsers launched
- `moltis_browser_instances_destroyed_total` - Total browsers closed
- `moltis_browser_screenshots_total` - Screenshots taken
- `moltis_browser_navigation_duration_seconds` - Page load time histogram
- `moltis_browser_errors_total` - Errors by type

### Security Considerations

**Prompt Injection Risk**: Web pages can contain content designed to manipulate LLM behavior. Mitigations:

1. **Domain restrictions** - Use `allowed_domains` to limit navigation to trusted sites only
2. **Review returned content** - Snapshot element text could contain injected prompts
3. **Sandbox mode** - Use session sandboxing for additional isolation

## Model Context Protocol (MCP)

MCP is an open protocol letting AI assistants connect to external tool servers without modifying Moltis. MCP servers provide tools, resources, and prompt templates.

### Supported Transports

| Transport | Description | Use Case |
|-----------|-------------|----------|
| **stdio** | Local process via stdin/stdout | npm packages, local scripts |
| **Streamable HTTP (SSE)** | Remote server via HTTP | Cloud services, shared servers |

### Configuration

```toml
[mcp.servers.filesystem]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "/Users/me/projects"]

[mcp.servers.github]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]
env = { GITHUB_TOKEN = "ghp_..." }

[mcp.servers.remote_api]
transport = "sse"
url = "https://mcp.example.com/mcp?api_key=$REMOTE_MCP_KEY"
headers = { Authorization = "Bearer ${REMOTE_MCP_TOKEN}" }
```

Remote URLs and headers support `$NAME` and `${NAME}` placeholders that resolve from Moltis environment variables.

### Popular Official MCP Servers

| Server | Description | Command |
|--------|-------------|----------|
| **filesystem** | Read/write local files | `npx @modelcontextprotocol/server-filesystem` |
| **github** | GitHub API access | `npx @modelcontextprotocol/server-github` |
| **postgres** | PostgreSQL queries | `npx @modelcontextprotocol/server-postgres` |
| **sqlite** | SQLite database | `npx @modelcontextprotocol/server-sqlite` |
| **puppeteer** | Browser automation | `npx @modelcontextprotocol/server-puppeteer` |
| **brave-search** | Web search | `npx @modelcontextprotocol/server-brave-search` |

### Server Lifecycle

Moltis monitors MCP servers with automatic recovery:

1. **Start → Initialize → Ready** - Server startup and capability negotiation
2. **Tool Calls** - Agent uses tools provided by server
3. **Health Check** - Periodic health monitoring
4. **Crash Detection** - Detects process exit
5. **Restart with Backoff** - Exponential backoff, max attempts, cooldown period

### Health Monitoring

Moltis automatically:
- Detects crashes via process exit
- Restarts with exponential backoff (5s → 10s → 20s → ...)
- Disables after max restart attempts (default: 5)
- Re-enables after cooldown period (default: 60s)

### OAuth Authentication

Remote MCP servers requiring OAuth 2.1 work automatically via RFC 9728 Protected Resource Metadata discovery and RFC 7591 dynamic client registration:

1. Server returns `401 Unauthorized`
2. Moltis discovers authorization server
3. Dynamic client registration via PKCE flow
4. Browser opens for login
5. Tokens cached locally

Manual configuration available for non-standard servers:

```toml
[mcp.servers.private_api.oauth]
client_id = "your-client-id"
auth_url = "https://auth.example.com/authorize"
token_url = "https://auth.example.com/token"
scopes = ["mcp:read", "mcp:write"]
```

### Security

MCP servers run with same permissions as Moltis:
- Review server code before running
- Limit file access to specific paths
- Use environment variables for secrets
- Use placeholders in remote URLs instead of hardcoding secrets
- Run untrusted servers in containers

## Skills (OpenClaw Store Compatible)

Skills enable the agent to create and manage project-local capabilities. Each skill is a `SKILL.md` file containing instructions and optional linked scripts.

### Skill Discovery

Skills are discovered from Markdown files in (priority order):
1. **Project-local**: `<workspace>/.moltis/skills/<name>/SKILL.md`
2. **User-global**: `~/.moltis/skills/<name>/SKILL.md`
3. **Third-party**: Installed from external repos

Project-local skills override global skills with the same name.

### Skill Structure

```markdown
+++
name = "summarize-pr"
description = "Summarize GitHub pull requests"
tags = ["github", "review"]
# Optional: language = "python", entrypoint = "main.py"
+++

# summarize-pr

Summarize a GitHub pull request with key changes and review notes.

## Usage

Call this skill when you need to analyze a PR.

## Requirements

- GitHub token in environment
- Access to pull request URL
```

### Skill Tools

Three agent tools manage skills:

**create_skill**
```json
{
  "name": "summarize-pr",
  "content": "# summarize-pr\n\nSummarize a GitHub PR...",
  "description": "Summarize GitHub PRs"
}
```

**update_skill**
```json
{
  "name": "summarize-pr",
  "content": "# Updated instructions..."
}
```

**delete_skill**
```json
{
  "name": "summarize-pr"
}
```

### Skill Watcher

The skill watcher monitors `.moltis/skills/` for filesystem changes using debounced notifications. When a `SKILL.md` is created/modified/deleted, a `skills.changed` event fires via WebSocket so the UI refreshes.

### Third-Party Skills Security

Installed marketplace skills use a trust gate:

- `installed` - repo is on disk
- `trusted` - explicitly marked as reviewed
- `enabled` - active for agent use

Untrusted skills cannot be enabled.

**Provenance Pinning**: Installed repos have pinned `commit_sha` via `git rev-parse HEAD`. If local HEAD changes from pinned SHA:
- Skills auto-marked `trusted=false`
- Skills auto-disabled
- Re-enable blocked until explicit trust granted

**Dependency Install Guardrails**:
- Explicit `confirm=true` required
- Host installs blocked when sandbox mode is off (unless override)
- Suspicious command chains blocked by default (curl | sh, base64 chains, etc.)

**Emergency Kill Switch**: `skills.emergency_disable` disables all third-party skills immediately for incident response.

**Security Audit Log**: Security-sensitive actions logged to `~/.moltis/logs/security-audit.jsonl`:
- Installs, removals, trust changes
- Enable/disable events
- Dependency install attempts
- Source drift detection

## Hooks (Event Lifecycle)

Hooks observe, modify, or block actions at key agent lifecycle points. Use them for auditing, policy enforcement, prompt injection filtering, and custom integrations.

### Event Types

**Modifying Events** (sequential execution, can modify/block):
- `BeforeAgentStart` - Before agent loop starts
- `BeforeLLMCall` - Before prompt sent to LLM
- `AfterLLMCall` - After LLM response, before tool execution
- `BeforeToolCall` - Before tool executes
- `BeforeCompaction` - Before context compaction
- `MessageSending` - Before sending response
- `ToolResultPersist` - When tool result persisted

**Read-Only Events** (parallel execution, cannot modify):
- `AfterToolCall` - After tool completes
- `AfterCompaction` - After context compacted
- `AgentEnd` - Agent loop completes
- `MessageReceived` - User message arrives
- `MessageSent` - After response delivered
- `SessionStart` - New session begins
- `SessionEnd` - Session ends
- `GatewayStart` - Moltis starts
- `GatewayStop` - Moltis shuts down
- `Command` - Slash command used

### Hook Discovery

Hooks discovered from `HOOK.md` files (priority order):
1. **Project-local**: `<workspace>/.moltis/hooks/<name>/HOOK.md`
2. **User-global**: `~/.moltis/hooks/<name>/HOOK.md`

Project-local hooks override global hooks.

### Hook Structure

```markdown
+++
name = "audit-log"
description = "Logs all tool calls"
events = ["BeforeToolCall", "AfterToolCall"]
command = "./handler.sh"
timeout = 5

[requires]
os = ["darwin", "linux"]
bins = ["jq"]
env = ["LOG_FILE"]
+++

# Audit Log Hook

This hook logs all tool calls for auditing.
```

### Hook Communication Protocol

Hooks communicate via stdin/stdout and exit codes:

**Input**: JSON payload on stdin
```json
{
  "event": "BeforeToolCall",
  "data": {
    "tool": "bash",
    "arguments": { "command": "ls -la" }
  },
  "session_id": "abc123",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

**Output**:
- Exit 0, empty stdout: Continue normally
- Exit 0, JSON stdout: Modify payload with `{"action":"modify","data":{...}}`
- Exit 1: Block (stderr = reason)

### Bundled Hooks

**boot-md**: Reads `BOOT.md` from workspace on `GatewayStart`, injects into agent context.

**session-memory**: Saves session context on `/new` command, preserving information for future sessions.

**command-logger**: Logs all `Command` events to JSONL for auditing.

### Example Hooks

**dcg (Destructive Command Guard)**

Scans shell commands against 49+ destructive patterns via external `dcg` tool:

```bash
install dcg  # cargo install dcg
cp -r examples/hooks/dcg-guard ~/.moltis/hooks/dcg-guard
```

Blocks commands flagged as destructive by dcg (complements, doesn't replace built-in guards).

**Slack Notification**
```bash
#!/bin/bash
payload=$(cat)
session_id=$(echo "$payload" | jq -r '.session_id')
message_count=$(echo "$payload" | jq -r '.data.message_count')
curl -X POST "$SLACK_WEBHOOK_URL" \
  -H 'Content-Type: application/json' \
  -d "{\"text\":\"Session $session_id ended with $message_count messages\"}"
exit 0
```

### Circuit Breaker

Hooks that fail repeatedly are auto-disabled:
- **Threshold**: 5 consecutive failures
- **Cooldown**: 60 seconds
- **Recovery**: Auto re-enabled after cooldown

## Scheduling (Cron Jobs)

Moltis includes a built-in cron system for scheduling and managing recurring tasks. Jobs fire agent turns, send system events, or trigger other actions on flexible schedules.

### Heartbeat

The **heartbeat** is a special system cron job (`__heartbeat__`) that runs periodically (default: 30 minutes). It gives the agent an opportunity to:

- Check reminders
- Run deferred tasks
- React to events while the user was away

The heartbeat prompt is assembled from `HEARTBEAT.md` in the workspace data directory. If empty and no pending events, the turn is skipped to save tokens.

Heartbeat replies can be delivered to a configured channel via `[heartbeat]` config or web UI under **Settings → Heartbeat**.

### Event-Driven Heartbeat Wake

The **wake** system triggers an immediate heartbeat when something noteworthy happens, enabling near-real-time agent reactions.

**Wake Modes**:
- `"nextHeartbeat"` (default) - No extra wake, events picked up on next scheduled heartbeat
- `"now"` / `"immediate"` - Immediately reschedule heartbeat to run ASAP

**System Events Queue**: Moltis maintains an in-memory bounded queue (max 20 events) of system event summaries. When heartbeat fires, pending events are drained and prepended to the heartbeat prompt so the agent sees what occurred.

**Exec Completion Events**: When a background command finishes via `exec` tool, a summary event is enqueued with command name, exit code, and stdout/stderr preview. If heartbeat is idle, it wakes immediately so the agent can react.

### Schedule Types

| Kind | Fields | Example |
|------|--------|----------|
| `every` | `every_ms` | Every 5 minutes: `{"kind": "every", "every_ms": 300000}` |
| `cron` | `expr`, optional `tz` | Daily at 9am: `{"kind": "cron", "expr": "0 9 * * *", "tz": "Europe/Paris"}` |
| `at` | `at_ms` | Once at timestamp: `{"kind": "at", "at_ms": 1705319400000}` |

### Cron Tool

Agent manages jobs through the `cron` tool:

| Action | Description |
|--------|-------------|
| `add` | Create a new job |
| `list` | List all jobs |
| `run` | Trigger job immediately |
| `update` | Patch existing job |
| `remove` | Delete job |
| `runs` | View execution history |

### Channel Delivery

Background agent turns can deliver output to a configured channel after running:

```json
{
  "action": "add",
  "job": {
    "name": "daily summary",
    "schedule": {"kind": "cron", "expr": "0 9 * * *"},
    "sessionTarget": "isolated",
    "payload": {
      "kind": "agentTurn",
      "message": "Summarize yesterday's activity and send to Telegram.",
      "deliver": true,
      "channel": "my-telegram-bot",
      "to": "123456789"
    }
  }
}
```

Required: `sessionTarget: "isolated"`, `payload.kind: "agentTurn"`, `payload.deliver: true`, `payload.channel`, `payload.to`.

### Session Targeting

| Target | Description |
|--------|-------------|
| `"main"` | Inject systemEvent into main session |
| `"isolated"` | Run agentTurn in throwaway cron session |
| `named("<name>")` | Internal/persistent session (not user-configurable) |

### One-Shot Jobs

Set `deleteAfterRun: true` to automatically remove after first execution. Useful with `at` schedule for deferred reminders.

### Metrics

- `moltis_cron_jobs_scheduled` - Number of scheduled jobs
- `moltis_cron_executions_total` - Job executions
- `moltis_cron_execution_duration_seconds` - Job duration histogram
- `moltis_cron_errors_total` - Failed jobs
- `moltis_cron_stuck_jobs_cleared_total` - Jobs exceeding 2h timeout
- `moltis_cron_input_tokens_total` - Input tokens from runs
- `moltis_cron_output_tokens_total` - Output tokens from runs

## Sandbox Execution

Moltis runs LLM-generated commands in containers to protect the host system. The sandbox backend controls which container technology is used.

### Backend Selection

```toml
[tools.exec.sandbox]
backend = "auto"          # Picks strongest available
# backend = "podman"      # Force Podman (daemonless)
# backend = "docker"      # Force Docker
# backend = "apple-container"  # Force Apple Container (macOS)
# backend = "wasm"        # Force WASM sandbox
# backend = "restricted-host"  # env clearing + rlimits
```

**Auto-detection Priority**:
1. Apple Container (macOS only) - VM via Virtualization.framework
2. Podman - Linux namespaces/cgroups, daemonless, rootless
3. Docker - Linux namespaces/cgroups
4. Restricted Host - env clearing, rlimits (no filesystem isolation)
5. none (host) - No isolation

### Apple Container

Recommended on macOS. Uses lightweight VMs via Apple's Virtualization.framework.

```bash
# Install signed package
gh release download --repo apple/container --pattern "container-installer-signed.pkg" --dir /tmp
sudo installer -pkg /tmp/container-installer-signed.pkg -target /
container system start
```

### Podman

Preferred over Docker: daemonless, rootless by default.

```bash
# macOS
brew install podman
podman machine init && podman machine start

# Debian/Ubuntu
sudo apt-get install -y podman
```

### Docker Hardening

Docker/Podman containers include hardening flags:

| Flag | Effect |
|------|--------|
| `--cap-drop ALL` | Drop all Linux capabilities |
| `--security-opt no-new-privileges` | Prevent setuid privilege escalation |
| `--tmpfs /tmp:rw,nosuid,size=256m` | Writable tmpfs, no execute |
| `--read-only` | Read-only root (prebuilt images only) |

### WASM Sandbox

WASM sandbox via Wasmtime + WASI provides real sandboxed execution without container overhead.

**Two Execution Tiers**:

1. **Built-in commands** (~20 coreutils in Rust): `echo`, `cat`, `ls`, `mkdir`, `rm`, `cp`, `pwd`, `env`, `head`, `tail`, `wc`, `sort`, `touch`, `test`, `basename`, `dirname`, etc.

2. **Real WASM modules**: `.wasm` files loaded via Wasmtime + WASI preview1 with:
   - Preopened directories
   - Fuel metering (instruction limits)
   - Epoch interruption (timeout)
   - Captured I/O

**Configuration**:
```toml
[tools.exec.sandbox]
backend = "wasm"
wasm_fuel_limit = 1000000000
wasm_epoch_interval_ms = 100
```

**Limitations**:
- Built-in commands only (no arbitrary binaries)
- No pipe support yet
- No network access
- Gated behind `wasm` cargo feature (enabled by default)

### Restricted Host Sandbox

Lightweight isolation on host via environment clearing and `ulimit` wrappers:

1. **Clear environment** - Remove all inherited variables
2. **Restrict PATH** - Only `/usr/local/bin:/usr/bin:/bin`
3. **Set HOME to /tmp** - Prevent home directory access
4. **Apply resource limits** via `ulimit`
5. **Enforce timeout** via tokio

**Limitations**:
- No filesystem isolation
- No network isolation
- No image building

### Home Persistence

By default, `/home/sandbox` persists so CLI auth/config files survive:

```toml
[tools.exec.sandbox]
home_persistence = "session"   # "off", "session", or "shared"
```

- `off` - No mount, ephemeral
- `session` - Per-session host folder
- `shared` - One shared folder for all sessions

### Resource Limits

```toml
[tools.exec.sandbox.resource_limits]
memory_limit = "512M"
cpu_quota = 1.0
pids_max = 256
```

How limits apply depends on backend:

| Limit | Docker | Apple Container | WASM | Restricted Host |
|-------|--------|-----------------|------||-----------|
| `memory_limit` | `--memory` | `--memory` | Wasmtime reservation | `ulimit -v` |
| `cpu_quota` | `--cpus` | `--cpus` | epoch timeout | `ulimit -t` (seconds) |
| `pids_max` | `--pids-limit` | `--pids-limit` | n/a | `ulimit -u` |

### Network Policy

By default, sandbox containers have no network (`no_network = true`). For filtered internet access:

```toml
[tools.exec.sandbox]
network = "trusted"
trusted_domains = ["registry.npmjs.org", "github.com"]
```

Proxy-based allowlist lets containers reach approved domains while blocking everything else.

### Failover Chain

Moltis wraps sandbox backend with automatic failover:
- Apple Container → Docker → Restricted Host
- Docker → Restricted Host

Failover is sticky for gateway lifetime. Restart gateway to retry primary backend.

## Configuration Files

Workspace context files loaded from `data_dir()`:

- **BOOT.md** - Loaded on `GatewayStart`, injected into agent context
- **TOOLS.md** - Loaded in system prompt, contains tool preferences and guidance
- **AGENTS.md** - Workspace-level agent instructions
- **HEARTBEAT.md** - Heartbeat prompt template

All optional. Empty or missing files are not injected.
