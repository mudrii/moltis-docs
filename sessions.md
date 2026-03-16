# Session State and Session Management

Moltis provides comprehensive session management with per-session key-value state storage, multi-agent routing, session branching (forking), and advanced context preservation. This document covers the complete session architecture, including state management, branching, routing, and the session completion model.

## Session Overview

A **session** is a conversation thread between a user (via a messaging channel) and an AI agent. Sessions are uniquely identified by:

- **Session Key** — UUID-based identifier (e.g., `session:550e8400-e29b-41d4-a716-446655440000`)
- **Agent ID** — which agent handles this session
- **Channel + Peer** — which messaging platform and user

Each session maintains:
- **Message history** — ordered list of user and assistant messages
- **Metadata** — creation time, model, project, worktree, sandbox config
- **State store** — per-session key-value pairs for skills and extensions
- **Parent-child relationships** — for session branching (forking)

## Session Storage

Sessions are stored using a hybrid approach:

### JSONL Message Store

Messages are stored as JSONL (one JSON message per line) at:

```
~/.moltis/agents/<agentId>/sessions/<sessionKey>.jsonl
```

This format allows:
- **Streaming appends** — new messages added without rewriting entire file
- **File locking** — concurrent read access, exclusive write on append
- **Fast search** — load into memory, filter by message index or author
- **Compaction** — periodically consolidate and rewrite for efficiency

### SQLite Metadata

Session metadata is stored in SQLite (`moltis.db`):

```sql
CREATE TABLE sessions (
  id TEXT PRIMARY KEY,
  key TEXT UNIQUE NOT NULL,
  agent_id TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  message_count INTEGER DEFAULT 0,
  project_id TEXT,
  archived BOOLEAN DEFAULT 0,
  worktree_branch TEXT,
  sandbox_enabled BOOLEAN,
  sandbox_image TEXT,
  channel_binding TEXT,
  parent_session_key TEXT,
  fork_point INTEGER,
  mcp_disabled BOOLEAN,
  model TEXT,
  -- Foreign key constraints
  FOREIGN KEY (agent_id) REFERENCES agents(id),
  FOREIGN KEY (project_id) REFERENCES projects(id)
);
```

And a separate table for channel-to-session mappings:

```sql
CREATE TABLE channel_sessions (
  id TEXT PRIMARY KEY,
  channel_type TEXT NOT NULL,
  account_id TEXT NOT NULL,
  peer_id TEXT NOT NULL,
  session_key TEXT NOT NULL UNIQUE,
  FOREIGN KEY (session_key) REFERENCES sessions(key)
);
```

## Message Format

Each message in the JSONL store is a `PersistedMessage`:

```json
{
  "index": 0,
  "author": "user",
  "timestamp": 1708425600000,
  "content": [
    {
      "type": "text",
      "text": "Hello, what can you do?"
    }
  ],
  "metadata": {
    "tokens_in": 15,
    "tokens_out": 0,
    "model": "claude-sonnet-4-20250514",
    "channel_type": "telegram",
    "account_id": "my-bot",
    "peer_id": "123456789"
  }
}
```

### Content Blocks

Each message may contain multiple content blocks:

| Type | Purpose | Example |
|------|---------|----------|
| `text` | Text content | `"text": "Hello world"` |
| `image` | Embedded image | `"source": {"type": "base64", "data": "..."}` |
| `tool_use` | Tool invocation | `"name": "send_message", "input": {...}` |
| `tool_result` | Tool response | `"type": "tool_result", "content": "..."` |

## Session Lifecycle

### Creation

A session is created when a message arrives from a channel:

1. **Message received** — from Telegram, Discord, Slack, WhatsApp, or Teams
2. **Channel + Peer identified** — `telegram:my-bot` + user ID `123456789`
3. **Agent route resolved** — precedence: peer → guild → account → channel → default
4. **Session key computed** — unique per (agent, channel, peer)
5. **Session row inserted** — SQLite `sessions` table
6. **Channel mapping inserted** — SQLite `channel_sessions` table
7. **First message appended** — to JSONL file

### Message Addition

Each time a message is sent or received:

1. **Message index incremented** — `message_count += 1`
2. **Message appended** — to JSONL file with file lock
3. **Metadata updated** — `updated_at`, `message_count` in SQLite
4. **Session events emitted** — for real-time UI updates

### Session Compaction

As sessions grow, JSONL files can become large. Compaction:

1. **Reads entire JSONL** — loads all messages
2. **Applies compaction rules** — e.g., summarize old messages
3. **Writes new JSONL** — atomically replaces old file
4. **Updates metadata** — preserves message count

Compaction is automatic (triggered by size thresholds) but can be triggered manually via the `/compact` command.

### Archiving

Archived sessions:
- Stay in the database
- Don't appear in the sidebar (unless filter enabled)
- Can be unarchived at any time
- Marked with `archived = true` in SQLite

### Deletion

Deleted sessions:
- Removed from SQLite tables
- JSONL file deleted from disk
- Child sessions (forks) become top-level
- No cascade delete (parent deletion doesn't delete children)

## Session State: Key-Value Store

Moltis provides a per-session key-value store for skills, extensions, and agents to persist context across messages. State is stored in SQLite:

```sql
CREATE TABLE session_state (
  id TEXT PRIMARY KEY,
  session_key TEXT NOT NULL,
  namespace TEXT NOT NULL,
  key TEXT NOT NULL,
  value TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  FOREIGN KEY (session_key) REFERENCES sessions(key),
  UNIQUE (session_key, namespace, key)
);
```

### Agent Tool: `session_state`

The `session_state` tool is registered in every session and supports three operations:

#### Get a value

```json
{
  "op": "get",
  "namespace": "my-skill",
  "key": "last_query"
}
```

Returns the string value, or `null` if not found.

#### Set a value

```json
{
  "op": "set",
  "namespace": "my-skill",
  "key": "last_query",
  "value": "SELECT * FROM users"
}
```

Writes the value (overwriting if exists) and returns `"ok"`.

#### List all keys in a namespace

```json
{
  "op": "list",
  "namespace": "my-skill"
}
```

Returns an array of key names in the namespace.

### Namespacing

Every state entry belongs to a **namespace**. This prevents collisions between different skills or extensions using state in the same session. By convention:

- Use your **skill name** as the namespace
- Use **lowercase-with-hyphens** for keys
- Example: namespace `"database-query"`, key `"last_table"`

### Data Types

State values are always **strings**. To store structured data:

1. **Serialize to JSON** before writing
2. **Parse JSON** after reading

Example:

```json
{
  "op": "set",
  "namespace": "analytics",
  "key": "daily_summary",
  "value": "{\"queries\": 1024, \"errors\": 3, \"avg_latency_ms\": 250}"
}
```

### Timestamps

Each state entry automatically stores:
- **`created_at`** — when the entry was first created
- **`updated_at`** — when it was last modified

These can be useful for TTL-based cleanup or audit trails.

## Session Branching (Forking)

Session branching lets you create an independent copy of a conversation at any point. The new session diverges without affecting the original — useful for exploring alternatives or preserving checkpoints.

### Web UI Branching

Two ways to fork a session:

**Chat Header**: Click the **Fork** button in the header bar (next to Delete).

**Sidebar**: Hover over a session and click the fork icon in the action buttons.

Both create a new session copying all messages from the current one and immediately switch to it.

### Agent Tool: `branch_session`

Agents can fork programmatically:

```json
{
  "at_message": 5,
  "label": "explore-alternative"
}
```

- **`at_message`** — message index to fork at (messages 0..N are copied). If omitted, all messages are copied.
- **`label`** — optional human-readable label for the new session.

Returns the new session key.

### RPC Method: `sessions.fork`

Underlying mechanism:

```json
{ "key": "main", "at_message": 5, "label": "my-fork" }
```

Response:

```json
{ "sessionKey": "session:550e8400-e29b-41d4-a716-446655440000" }
```

### What Gets Inherited

When forking, the new session **inherits**:

| Inherited | Not Inherited |
|-----------|---------------|
| Messages (up to fork point) | Worktree branch |
| Model selection | Sandbox settings |
| Project assignment | Channel binding |
| MCP disabled flag | |

This means:
- The forked session keeps the same conversation history up to the fork point
- Model configuration is preserved
- Project membership is inherited
- But the fork gets a fresh worktree branch (no code context)
- Sandbox is reset (new container, if enabled)
- Channel binding is cleared (fork not tied to original channel)

### Parent-Child Relationships

Fork relationships are stored in the `sessions` table:

- **`parent_session_key`** — the key of the session this was forked from
- **`fork_point`** — the message index (0-based) where the fork occurred

These drive the tree rendering in the UI sidebar. Sessions with a parent appear indented under it; deeply nested forks indent further.

**Sidebar Display**:
```
main
├── fork@5 ("my-fork")
│   └── fork@3 ("explore-further")
└── fork@10 ("alternative-approach")
```

### Deleting Parent Sessions

Deleting a parent session does **NOT** cascade to its children. Instead:

- Child sessions become **top-level** in the sidebar
- They keep their full message history
- They lose visual nesting but remain functional
- Navigation falls back to next sibling or `main`

### Independence

A forked session is fully independent after creation:

- Changes to the parent do **not** propagate to the fork
- Changes to the fork do **not** affect the parent
- Each has its own message history, state, and metadata

## Multi-Agent Routing

When a message arrives from a channel, Moltis routes it to an agent using a **precedence-based cascade**:

```
1. Peer binding   (exact peer ID match)
   ↓ (not found)
2. Guild binding  (Discord guild ID) or Team binding (Slack team ID)
   ↓ (not found)
3. Account binding (channel + account ID match)
   ↓ (not found)
4. Channel binding (channel + wildcard account)
   ↓ (not found)
5. Default agent  (agents.defaults.id)
```

### Binding Types

**Peer Binding**: Route a specific user to an agent

```toml
[agents.bindings.peer]
telegram_123456789 = "my-personal-assistant"
discord_alice = "my-other-agent"
```

**Guild/Team Binding**: Route all users in a Discord guild or Slack team

```toml
[agents.bindings.guild]
discord_123456789012345678 = "server-moderator"

[agents.bindings.team]
slack_T0123456789 = "team-analyst"
```

**Account Binding**: Route all users on a specific channel account

```toml
[agents.bindings.account]
telegram_my-bot = "friendly-assistant"
discord_my-server-bot = "strict-moderator"
```

**Channel Binding**: Route all users on a channel type

```toml
[agents.bindings.channel]
telegram = "telegram-specialist"
discord = "discord-specialist"
```

**Default Binding**: Fallback for all unmatched routes

```toml
[agents.defaults]
id = "claude-default"
provider = "anthropic"
```

### Session Key Computation

Once the agent is determined, the session key is computed as:

```
session_key = hash(agent_id + channel_type + account_id + peer_id)
```

This ensures:
- Same user on same channel → same session (history preserved)
- Same user on different channels → different sessions (isolated)
- Different agents → different sessions (even same user/channel)

## Configuration

### Basic Session Config

```toml
[agents.defaults]
id = "claude-default"

[agents.claude-default]
model = "claude-sonnet-4-20250514"
model_provider = "anthropic"
```

### Per-Channel Model Overrides

Each channel can override the model:

```toml
[channels.telegram.my-bot]
token = "..."
model = "gpt-4o"
model_provider = "openai"
```

This applies to all sessions on that channel.

### Per-User Model Overrides

Telegram and Discord support per-user overrides:

```toml
[channels.telegram.my-bot.user_overrides."123456789"]
model = "claude-opus-4-20250514"
model_provider = "anthropic"

[channels.discord.my-bot.user_overrides."alice"]
model = "gpt-4-turbo"
model_provider = "openai"
```

## Advanced Features

### Project Assignment

Sessions can be assigned to a **project** for organization:

```toml
[projects.my-project]
name = "Data Analysis"
description = "For analyzing customer data"
```

Sessions belonging to a project:
- Appear grouped in the sidebar
- Share context and tools scoped to the project
- Can be filtered/searched by project

### Worktree Branch

Sessions can be tied to a **Git worktree** for code work:

```toml
[sessions]
worktree_branch = "feature/my-feature"
```

When set:
- Code execution happens in the worktree context
- Git history is available
- Commits from the session are made on that branch

### Sandbox Configuration

Sessions can enable isolated execution:

```toml
[sessions]
sandbox_enabled = true
sandbox_image = "ubuntu:22.04"
```

When enabled:
- Tools run in a container
- Files are isolated
- Network is restricted
- Container is destroyed after session ends

### MCP Disabled Flag

Optionally disable Model Context Protocol (MCP) tools for a session:

```toml
[sessions]
mcp_disabled = true
```

Useful for:
- Testing without external integrations
- Privacy-sensitive conversations
- Performance optimization

## Session Search and Retrieval

The session store provides efficient search:

### By Session Key

```rust
let session = store.get(session_key).await?;
```

### By Agent and Peer

```rust
let session = store.for_agent_peer(agent_id, channel_type, account_id, peer_id).await?;
```

### List All for Agent

```rust
let sessions = store.list_for_agent(agent_id).await?;
```

### Search by Content

```rust
let results = store.search(agent_id, query, limit).await?;
```

Returns `SearchResult` with:
- Matching messages
- Message index in session
- Session key
- Score/relevance

## Performance Considerations

### File Locking

JSONL files are locked during writes to prevent corruption. Multiple readers can access simultaneously, but writes are exclusive.

### Compaction Strategy

- **Automatic**: Triggered when file size exceeds threshold (e.g., 10 MB)
- **Manual**: Via `/compact` command
- **Async**: Runs in background without blocking reads

### Caching

Recently accessed sessions are cached in memory for faster access. Cache is invalidated on:
- Message addition
- Session metadata updates
- Manual cache clear

### Indexing

SQLite indexes on:
- `sessions.key` (PK)
- `sessions.agent_id`
- `channel_sessions.peer_id + account_id + channel_type`
- `session_state.session_key + namespace + key`

## API Examples

### Create and Add Message

```python
import requests

# Create session
response = requests.post(
    "http://localhost:7835/api/sessions/new",
    json={
        "agent_id": "claude-default",
        "label": "My Chat"
    }
)
session_key = response.json()["sessionKey"]

# Send message
response = requests.post(
    f"http://localhost:7835/api/sessions/{session_key}/message",
    json={
        "text": "Hello, assistant!",
        "channel_type": "telegram",
        "account_id": "my-bot",
        "peer_id": "123456789"
    }
)
```

### Get Session with Messages

```python
response = requests.get(
    f"http://localhost:7835/api/sessions/{session_key}"
)
session = response.json()
print(f"Messages: {session['message_count']}")
print(f"Model: {session['model']}")
```

### Fork Session

```python
response = requests.post(
    f"http://localhost:7835/api/sessions/{session_key}/fork",
    json={
        "at_message": 5,
        "label": "Alternative approach"
    }
)
fork_key = response.json()["sessionKey"]
```

### Set Session State

```python
response = requests.post(
    f"http://localhost:7835/api/sessions/{session_key}/state",
    json={
        "op": "set",
        "namespace": "my-skill",
        "key": "user_preference",
        "value": "advanced"
    }
)
```

### List Sessions

```python
response = requests.get(
    "http://localhost:7835/api/sessions",
    params={"agent_id": "claude-default", "limit": 50}
)
sessions = response.json()
```

## Migration from OpenClaw

If migrating from OpenClaw:

1. **Session format**: OpenClaw used JSON; Moltis uses JSONL (same message format, per-line)
2. **Metadata**: Moltis adds more metadata (parent_session, fork_point, mcp_disabled)
3. **State store**: Moltis adds SQLite-backed key-value store (OpenClaw didn't have this)
4. **Routing**: Moltis uses agents; OpenClaw used bots. Map 1:1.
5. **Import tool**: Use `moltis import` to convert session data

## Security

- **File permissions**: JSONL files owned by Moltis user, mode 0600
- **Encryption at rest**: Use [Vault](vault.md) for database encryption
- **Encryption in transit**: WebSocket connections use TLS/WSS
- **Access control**: Authentication required for all session APIs
- **Audit logging**: All session modifications logged with timestamp and user
