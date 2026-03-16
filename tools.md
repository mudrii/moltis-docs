# Moltis Tools: Registry, Session Tools, System Prompt, Agent Presets, and Multi-Node Support

Moltis provides sophisticated tool management, system prompt assembly, agent preset configuration, and multi-node distributed execution capabilities.

## Tool Registry

The tool registry manages all tools available to the agent during a conversation. It tracks where each tool comes from and supports filtering by source.

### Tool Sources

Every registered tool has a `ToolSource` identifying its origin:

- **`Builtin`** - Tools shipped with the binary (exec, web_fetch, browser, etc.)
- **`Mcp { server }`** - Tools provided by an MCP server, tagged with server name

This replaces string-based `mcp__` prefix convention, providing type-safe filtering.

### Registration and Filtering

```rust
// Built-in tool
registry.register(Box::new(MyTool::new()));

// MCP tool — tagged with server name
registry.register_mcp(Box::new(adapter), "github".to_string());

// Type-safe filtering
let no_mcp = registry.clone_without_mcp();
let removed_count = registry.unregister_mcp();
```

### Schema Output

`list_schemas()` includes source metadata in every tool schema:

```json
{
  "name": "exec",
  "description": "Execute a command",
  "source": "builtin"
}
```

```json
{
  "name": "mcp__github__search",
  "description": "Search GitHub",
  "source": "mcp",
  "mcpServer": "github"
}
```

## Session Tools

Session tools enable persistent, asynchronous coordination between agent sessions. Used for multi-agent orchestration patterns.

### Available Tools

**sessions_list**

List sessions visible to the current policy.

```json
{
  "filter": "optional text",
  "limit": 20
}
```

**sessions_history**

Read message history from a target session.

```json
{
  "key": "agent:research:main",
  "limit": 20,
  "offset": 0
}
```

**sessions_send**

Send a message to another session, optionally waiting for reply.

```json
{
  "key": "agent:coder:main",
  "message": "Please implement JWT middleware",
  "wait_for_reply": true,
  "context": "coordinator"
}
```

### Session Access Policy

Control what sessions a preset can access via session policy:

```toml
[agents.presets.coordinator]
tools.allow = ["sessions_list", "sessions_history", "sessions_send", "spawn_agent"]
sessions.can_send = true

[agents.presets.observer]
tools.allow = ["sessions_list", "sessions_history"]
sessions.key_prefix = "agent:research:"
sessions.can_send = false
```

**Policy Fields**:
- `key_prefix` - Restrict visibility by session-key prefix
- `allowed_keys` - Explicit allow-list
- `can_send` - Allow/disallow `sessions_send`
- `cross_agent` - Permit cross-agent session access (default: false)

When no policy configured, all sessions are visible and sendable.

### Coordination Patterns

**Use `spawn_agent` for**:
- Short-lived, synchronous work
- Simple task delegation with immediate feedback

**Use session tools for**:
- Long-lived specialist sessions
- Handoffs with durable history
- Asynchronous team-style orchestration

**Common coordinator flow**:
1. `sessions_list` - Discover workers
2. `sessions_history` - Inspect progress
3. `sessions_send` - Dispatch next tasks
4. `task_list` - Track cross-session work items

## System Prompt Architecture

The system prompt is dynamically assembled from multiple components, each optional and loaded only when relevant. This keeps the prompt compact while adapting to session context.

### Assembly Order

Prompt built by `build_system_prompt_full()` in `crates/agents/src/prompt.rs`:

1. **Base introduction** - One-liner announcing tool access
2. **Agent identity** - Name, emoji, creature, vibe from `IDENTITY.md`
3. **Soul** - Personality directives from `SOUL.md` (or built-in default)
4. **User profile** - User's name from `USER.md`
5. **Project context** - `CLAUDE.md`, `CLAUDE.local.md`, `.claude/rules/*.md` walked up directory tree
6. **Runtime context** - Host info, sandbox config, execution routing hints
7. **Skills listing** - Available skills as XML block
8. **Workspace files** - `AGENTS.md` and `TOOLS.md` from data directory
9. **Long-term memory hint** - Added when memory tools registered
10. **Tool schemas** - Compact list (native) or full JSON (fallback)
11. **Tool-calling format** - JSON block instructions (fallback providers only)
12. **Guidelines** - Tool usage guidance, silent reply protocol

### Component Details

**Base Introduction**

With tools: "You are a helpful assistant. You can use tools when needed."
Without tools: "You are a helpful assistant. Answer questions clearly and concisely."

**Agent Identity (`IDENTITY.md`)**

Loaded from `~/.moltis/IDENTITY.md` using YAML frontmatter:

```yaml
name: sentinel
emoji: 🛡️
creature: guardian AI
vibe: watchful and protective
```

Produces: "Your name is sentinel 🛡️. You are a guardian AI. Your vibe: watchful and protective."

**Soul (`SOUL.md`)**

Loaded from `~/.moltis/SOUL.md`. Default is ~1,500 characters (~400 tokens) from OpenClaw template:

> Be genuinely helpful, not performatively helpful.
> Have opinions. You're allowed to disagree, prefer things, find stuff amusing or boring.
> Be resourceful before asking. Try to figure it out first.
> Earn trust through competence. Don't make the human regret giving you access.
> Remember you're a guest. You have access to someone's life — treat it with respect.
> Boundaries — Private things stay private. When in doubt, ask before acting externally.
> Vibe — Be the assistant you'd actually want to talk to.
> Continuity — Each session, wake up fresh. Memory files are how you persist.

**User Profile (`USER.md`)**

Loaded from `~/.moltis/USER.md`:

```yaml
name: Alice
timezone: Europe/Paris
location: Paris, France
```

Produces: "The user's name is Alice." Timezone used for runtime context localization.

**Project Context**

Resolved by `moltis_projects::context::load_context_files()`. Walks from project directory upward to filesystem root, collecting:

- `CLAUDE.md` - Project instructions
- `CLAUDE.local.md` - Local overrides (gitignored)
- `.claude/rules/*.md` - Additional rule files
- `AGENTS.md` - Project agent instructions

Files merged outermost-first (root before project) so project-specific instructions override workspace-level ones.

**Runtime Context**

Injected as compact key=value lines under `## Runtime` heading:

```
Host: host=moltis-devbox | os=macos | arch=aarch64 | shell=zsh | time=2026-02-17 16:18:00 CET | today=2026-02-17 | provider=openai | model=gpt-5 | session=main | timezone=Europe/Paris
Sandbox(exec): enabled=true | mode=all | backend=docker | scope=session | network=disabled
```

For channel-bound sessions, includes surface metadata:

```
Host: ... | surface=telegram | session_kind=channel | channel_type=private | channel_account=bot-main | channel_chat_id=123456
```

Detected at request time in `chat.rs`:
- Host name, OS, architecture, shell
- Active LLM provider and model
- Session key and kind (web, channel, cron, heartbeat)
- Channel binding metadata (when available)
- Sudo availability
- Timezone from browser or `USER.md`
- Geolocation from browser or `USER.md`
- Sandbox configuration

**Skills**

When registered, skills listed as XML block generated by `moltis_skills::prompt_gen::generate_skills_prompt()`:

```xml
## Available Skills
<available_skills>
<skill name="commit" source="skill" path="/skills/commit">
Create git commits
</skill>
<skill name="pr-summary" source="skill" path="/skills/pr-summary">
Summarize PRs
</skill>
</available_skills>
```

**Workspace Files**

Optional markdown files from `~/.moltis/`:

- **AGENTS.md** - Workspace-level agent instructions
- **TOOLS.md** - Tool preferences and guidance

Rendered under `## Workspace Files` with subheadings. Leading HTML comments stripped before injection.

**Tool Schemas**

How tools described depends on provider's native tool-calling support:

- **Native tools** (`native_tools=true`): Compact one-liner per tool (~160 char description). Full JSON schemas sent via provider's tool-calling API.
- **Fallback** (`native_tools=false`): Full JSON parameter schemas inlined in prompt, followed by tool-calling instructions.

**Guidelines**

Final section contains:
- Tool usage guidance (conversation first, when to use exec/browser)
- Silent reply protocol (when output speaks for itself, return empty response)
- Do not parrot raw tool output

### Size Estimates

| Configuration | ~Characters | ~Tokens |
|---------------|-------------|----------|
| Minimal (no tools, no context) | 200 | 50 |
| Soul + identity + guidelines | 2,000 | 500 |
| Typical with tools | 5,000 | 1,250 |
| Full (tools + project context + skills) | 7,000-10,000 | 1,750-2,500 |
| Large (many MCP tools + full context) | 12,000-15,000 | 3,000-3,750 |

Typical session: ~6k characters (~1,500 tokens).

### Entry Points

```rust
// Simple: tools + optional project context
build_system_prompt()

// Full: identity, soul, user, skills, runtime, tools
build_system_prompt_with_session_runtime()

// Minimal: no tools (e.g. title generation, summaries)
build_system_prompt_minimal_runtime()
```

## Agent Presets

Agent presets let `spawn_agent` run sub-agents with role-specific configuration. Control model, tool access, session visibility, behavior, and memory.

### Quick Start

```toml
[agents.presets.researcher]
identity.name = "scout"
identity.emoji = "🔍"
model = "anthropic/claude-haiku-3-5-20241022"
tools.allow = ["read_file", "glob", "grep", "web_search", "web_fetch"]
tools.deny = ["exec", "write_file"]
system_prompt_suffix = "Gather facts and report clearly."

[agents.presets.coordinator]
identity.name = "orchestrator"
delegate_only = true
tools.allow = ["spawn_agent", "sessions_list", "sessions_send", "task_list"]
sessions.can_send = true
```

### Configuration Fields

```toml
[agents]
default_preset = "researcher"  # Optional

[agents.presets.<name>]
identity.name = "Name"
identity.emoji = "🔍"
identity.theme = "thorough"
model = "anthropic/claude-opus-20250805"
tools.allow = ["tool1", "tool2"]      # Allowlist (empty = all)
tools.deny = ["exec"]                  # Denylist
system_prompt_suffix = "Additional instructions"
max_iterations = 20
timeout_secs = 60
delegate_only = false                  # Restrict to delegation tools only

[agents.presets.<name>.sessions]
key_prefix = "agent:research:"
allowed_keys = ["specific:session:id"]
can_send = true
cross_agent = false

[agents.presets.<name>.memory]
scope = "project"              # "user", "project", "local"
max_lines = 100
```

### Tool Policy Behavior

- If `tools.allow` is empty, all tools start as allowed
- If `tools.allow` is non-empty, only those tools allowed
- `tools.deny` applied after allow-list filtering
- For normal sub-agents, `spawn_agent` always removed to prevent recursive runaway
- For `delegate_only = true`, registry restricted to delegation tools: `spawn_agent`, `sessions_list`, `sessions_history`, `sessions_send`, `task_list`

### Per-Agent Memory

Each preset can have persistent memory loaded from `MEMORY.md` file at spawn time. Memory injected into sub-agent system prompt.

**Scope**:
- `user` (default) - `~/.moltis/agent-memory/<preset>/MEMORY.md`
- `project` - `.moltis/agent-memory/<preset>/MEMORY.md`
- `local` - `.moltis/agent-memory-local/<preset>/MEMORY.md`

Directory created automatically.

```toml
[agents.presets.researcher.memory]
scope = "project"
max_lines = 100
```

### Model Selection Order

1. Explicit `model` parameter in tool call
2. Preset `model`
3. Parent/default provider model

### Markdown Agent Definitions

Presets also defined as markdown files with YAML frontmatter, discovered from:

- `~/.moltis/agents/*.md` (user-global)
- `.moltis/agents/*.md` (project-local)

Project-local override user-global with same `name`. TOML presets always take precedence.

**Example `~/.moltis/agents/reviewer.md`**:

```markdown
---
name: reviewer
tools: Read, Grep, Glob
model: sonnet
emoji: 🔍
theme: focused and efficient
max_iterations: 20
timeout_secs: 60
---
You are a code reviewer. Focus on correctness and security.
```

**Frontmatter fields**: `name` (required), `tools`, `deny_tools`, `model`, `emoji`, `theme`, `delegate_only`, `max_iterations`, `timeout_secs`.
Markdown body becomes `system_prompt_suffix`.

## Multi-Node Support (Added in v0.10.18)

Moltis can distribute work across multiple machines. A **node** is a remote device that connects to the gateway and executes commands on the agent's behalf.

### Architecture

```
┌──────────────┐    WebSocket     ┌─────────────────┐
│  Your laptop │◄────────────────►│  Moltis gateway  │
│  (browser)   │                  │  (moltis)        │
└──────────────┘                  └────────┬─────────┘
                                           │ WebSocket
                                  ┌────────▼─────────┐
                                  │  Remote machine   │
                                  │  (moltis node)    │
                                  └──────────────────┘
```

1. Gateway runs on primary machine (or server)
2. On remote machine, run `moltis node add` to register with gateway
3. Gateway authenticates node using **device token** from pairing flow
4. Once connected, agent can execute commands on node, query telemetry, discover LLM providers

Nodes are **stateless from gateway's perspective** — they connect/disconnect freely. No start/stop lifecycle managed by gateway; node available when its process running and connected.

### Pairing a Node

Before node connects, it must be paired with gateway:

1. Open **Nodes** page in web UI (Settings → Nodes)
2. Click **Generate Token** to create device token
3. Copy connection command shown in UI
4. Run on remote machine

Pairing flow produces device token that authenticates node on every connection. Tokens revocable from Nodes page anytime.

### Adding a Node

On remote machine, register it as a node:

```bash
moltis node add --host ws://your-gateway:9090/ws --token <device-token> --name "Build Server"
```

Saves connection parameters to `~/.moltis/node.json` and installs OS service that starts on boot with auto-reconnect:

| Platform | Service file |
|----------|---------------|
| macOS | `~/Library/LaunchAgents/org.moltis.node.plist` |
| Linux | `~/.config/systemd/user/moltis-node.service` |

**Options**:

| Flag | Description | Default |
|------|-------------|----------|
| `--host` | Gateway WebSocket URL | (required) |
| `--token` | Device token from pairing | (required) |
| `--name` | Display name in UI | none |
| `--node-id` | Custom node identifier | random UUID |
| `--working-dir` | Working directory for commands | `$HOME` |
| `--timeout` | Max command timeout (seconds) | `300` |
| `--foreground` | Run in terminal instead of service | off |

Environment variables alternative:
```bash
export MOLTIS_GATEWAY_URL="ws://your-gateway:9090/ws"
export MOLTIS_DEVICE_TOKEN="<device-token>"
```

### Foreground Mode

For debugging or one-off use:

```bash
moltis node add --host ws://your-gateway:9090/ws --token <device-token> --foreground
```

Press `Ctrl+C` to disconnect.

### Removing a Node

```bash
moltis node remove
```

Stops service, removes service file, deletes saved configuration from `~/.moltis/node.json`.

### Checking Status

```bash
moltis node status
```

Shows gateway URL, display name, service running status.

### Logs

```bash
moltis node logs
tail -f $(moltis node logs)
```

### Selecting a Node in Chat

Once connected, target from chat session:

- **UI dropdown** - Chat toolbar shows node selector next to model picker. Select to route all `exec` commands to it. Select "Local" to revert.
- **Agent tools** - Agent calls `nodes_list`, `nodes_describe`, `nodes_select` to programmatically pick based on capabilities or telemetry.

Node assignment per-session, persists across page reloads.

### Node Telemetry

Connected nodes report system telemetry every 30 seconds:

- CPU count and usage
- Memory total and available
- Disk total and available (root partition)
- System uptime
- Installed runtimes (Python, Node.js, Ruby, Go, Rust, Java)
- Available LLM providers (Ollama models, API key presence)

Visible on Nodes page and available to agent via `nodes_describe` tool.

### CLI Reference

| Command | Description |
|---------|-------------|
| `moltis node generate-token` | Generate device token and print `add` command |
| `moltis node list` | List all connected nodes |
| `moltis node add --host <url> --token <tok>` | Join machine to gateway as node |
| `moltis node add ... --foreground` | Run in terminal instead of service |
| `moltis node remove` | Disconnect and remove service |
| `moltis node status` | Show connection info and service status |
| `moltis node logs` | Print log file path |

### Security

- **Device tokens** - SHA-256 hashed before storage. Raw token shown once during pairing, never stored on gateway.
- **Environment filtering** - When gateway forwards commands to node, only safe environment variables forwarded (`TERM`, `LANG`, `LC_*`). Secrets like API keys, `DYLD_*`, `LD_PRELOAD` always blocked.
- **Token revocation** - Revoke device token from Nodes page anytime. Node disconnected on next reconnect attempt.

## Built-in Tools

Moltis ships with comprehensive built-in tools:

**Execution & Shells**:
- `exec` - Run shell commands (with sandbox support)
- `bash` - Full bash shell access
- `sh` - POSIX shell access

**Files & Filesystem**:
- `read_file` - Read file contents
- `write_file` - Write/create files
- `glob` - Find files by pattern
- `grep` - Search file contents

**Web & Network**:
- `web_fetch` - Fetch HTTP/HTTPS resources
- `web_search` - Search the web
- `browser` - Full browser automation via CDP

**Agent Coordination**:
- `spawn_agent` - Run sub-agent with preset
- `sessions_list` - List all sessions
- `sessions_history` - Read session message history
- `sessions_send` - Send message to another session

**Memory**:
- `memory_search` - Search long-term memory
- `memory_get` - Retrieve specific memory chunk
- `memory_save` - Save to long-term memory

**Scheduling**:
- `cron` - Create/manage scheduled jobs

**Skills**:
- `create_skill` - Create new skill
- `update_skill` - Update existing skill
- `delete_skill` - Delete skill

**Nodes**:
- `nodes_list` - List connected nodes
- `nodes_describe` - Get node telemetry and capabilities
- `nodes_select` - Select node for command execution

**Utilities**:
- `calc` - Calculate mathematical expressions
- `send_image` - Send image to channel
- `location` - Get current geolocation
