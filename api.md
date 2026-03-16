# GraphQL API Reference

## Overview

Moltis exposes a complete GraphQL API that mirrors the RPC interface. All gateway services (chat, sessions, providers, cron, channels, etc.) are accessible through typed queries, mutations, and subscriptions. The schema is built at startup and served at `/graphql`.

## Endpoints

| Method | Path | Purpose |
|--------|------|--------|
| `GET` | `/graphql` | GraphiQL playground and WebSocket subscriptions |
| `POST` | `/graphql` | Queries and mutations (JSON over HTTP) |

WebSocket subprotocols accepted:
- `graphql-transport-ws`
- `graphql-ws`

## Authentication

GraphQL is protected by the same auth as the rest of the gateway (not on public allowlist).

### Auth Methods

- Valid session cookie (`moltis_session`)
- `Authorization: Bearer <api_key>` header

### Unauthenticated Requests

When auth is required and the request is unauthenticated:
- HTTP `401` response
- JSON error: `{"error":"not authenticated"}` or `{"error":"setup required"}`

### Disabled GraphQL

When GraphQL is runtime-disabled:
- HTTP `503` response
- JSON error: `{"error":"graphql server is disabled"}`

## Feature Flags

GraphQL is compile-time feature-gated:

- **Gateway feature**: `graphql` (enabled by default)
- **CLI feature**: `graphql` (enabled by default)

When built without the feature, `/graphql` is not registered.

When built with the feature, GraphQL is runtime-toggleable:
- **Config**: `[graphql] enabled = true|false` in `moltis.toml`
- **UI**: Settings > GraphQL toggle

Changes apply immediately without restart.

## Schema Layout

The schema is organized by namespaces mapping to gateway method groups:

### Top-Level Queries

- `health` — System health status
- `status` — Gateway status (hostname, version, connections)
- `system` — System metrics and diagnostics
- `node` — Multi-node status
- `chat` — Chat operations
- `sessions` — Session queries
- `channels` — Channel status
- `config` — Configuration queries
- `cron` — Cron job listings
- `heartbeat` — Heartbeat status
- `logs` — Log queries
- `tts`, `stt`, `voice` — Voice service queries
- `skills` — Installed skills
- `models` — Available models
- `providers` — Provider status and discovery
- `mcp` — MCP server status
- `usage` — Token/usage analytics
- `execApprovals` — Exec tool approval queue
- `projects` — Project listings
- `memory` — Memory search and status
- `hooks` — Hook management
- `agents` — Agent personas
- `voicewake` — Voice wake detection
- `device` — Device information

### Top-Level Mutations

Follow namespace pattern. Examples:
- `chat.send` — Send message
- `config.set` — Update configuration
- `cron.add` — Create cron job
- `providers.oauthStart` — Initiate OAuth flow
- `mcp.reauth` — Re-authenticate MCP server
- `sessions.patch` — Modify session
- `memory.search` — Search memory

### Subscriptions

Real-time event subscriptions (WebSocket only):

- `chatEvent` — Chat streaming events (deltas, tool calls, thinking)
- `sessionChanged` — Session creation/modification/deletion
- `cronNotification` — Cron job execution status
- `channelEvent` — Incoming channel messages
- `nodeEvent` — Multi-node events
- `tick` — Periodic heartbeat tick
- `logEntry` — Real-time log entries
- `mcpStatusChanged` — MCP server status changes
- `approvalEvent` — Exec approval queue changes
- `configChanged` — Configuration changes
- `presenceChanged` — User presence/connection status
- `metricsUpdate` — Metrics snapshot updates
- `updateAvailable` — New version available
- `voiceConfigChanged` — Voice settings changes
- `skillsInstallProgress` — Skill installation progress
- `allEvents` — All events (catch-all subscription)

## Data Types

Most GraphQL return types are concrete structs (not generic `Json` scalars). The custom `Json` scalar is used where runtime shape is intentionally dynamic (arbitrary config values, context payloads, node pass-through data).

## Examples

### Simple Query (Health Check)

```bash
curl -sS http://localhost:13131/graphql \
  -H 'content-type: application/json' \
  -H 'authorization: Bearer mk_your_api_key' \
  -d '{"query":"{ health { ok connections } }"}'
```

Response:
```json
{
  "data": {
    "health": {
      "ok": true,
      "connections": 5
    }
  }
}
```

### Namespaced Query

```graphql
query {
  status {
    hostname
    version
    connections
  }
  cron {
    list {
      id
      name
      enabled
    }
  }
}
```

### Mutation (Send Chat Message)

```graphql
mutation {
  chat {
    send(message: "Hello from GraphQL") {
      ok
      sessionKey
    }
  }
}
```

### Subscription (Chat Events)

Connect to `ws://localhost:13131/graphql` with subprotocol `graphql-transport-ws`:

1. Send connection init:
```json
{ "type": "connection_init" }
```

2. Start subscription:
```json
{
  "id": "1",
  "type": "subscribe",
  "payload": {
    "query": "subscription { chatEvent { type text thinking toolCall { id name } } }"
  }
}
```

Response stream:
```json
{
  "id": "1",
  "type": "next",
  "payload": {
    "data": {
      "chatEvent": {
        "type": "delta",
        "text": "Hello, ",
        "thinking": null,
        "toolCall": null
      }
    }
  }
}
```

### Chat with Streaming

For streaming chat responses, subscribe to `chatEvent` while calling `chat.send`:

```graphql
subscription {
  chatEvent {
    type          # "delta", "thinking", "tool_call_start", "tool_call_end", "done"
    text          # Text delta content
    thinking      # Thinking block content (when type=="thinking")
    toolCall {
      id
      name
      status        # "started", "in_progress", "completed"
      arguments     # JSON string
      result        # Tool call result
    }
  }
}
```

## Streaming Architecture

### StreamEvent Enum

The underlying streaming system is built on `StreamEvent`:

- `Delta(String)` — Text chunk from LLM
- `ToolCallStart { id, name, index }` — Tool call initiated
- `ToolCallArgumentsDelta { index, delta }` — Tool argument JSON fragment
- `ToolCallComplete { index }` — Tool arguments complete
- `Done(Usage)` — Stream complete with token usage
- `Error(String)` — Stream error

### Data Flow

```
LLM Provider (SSE) → StreamEvent Enum → Runner Orchestration → RunnerEvent → WebSocket/GraphQL → Browser/Client
```

### Thinking and Extended Thinking

When an LLM provider supports extended thinking (like Anthropic Claude with extended thinking enabled), the `chatEvent` subscription receives:

```json
{
  "type": "thinking",
  "thinking": "Internal reasoning text..."
}
```

Followed by the final response:

```json
{
  "type": "delta",
  "text": "Based on my analysis..."
}
```

## Metrics Queries

### Getting Token Usage

```graphql
query {
  usage {
    llm {
      provider
      model
      inputTokens
      outputTokens
      cacheCreationTokens
      cacheReadTokens
      completions
    }
    tools {
      totalExecutions
      byTool { name count }
    }
  }
}
```

### Monitoring Metrics

```graphql
subscription {
  metricsUpdate {
    timestamp
    httpRequests
    wsActive
    llmCompletions
    llmInputTokens
    llmOutputTokens
    toolExecutions
    mcpCalls
    activeSessions
  }
}
```

## Session Management

### List Sessions

```graphql
query {
  sessions {
    list {
      key
      name
      createdAt
      messageCount
      agentId
    }
  }
}
```

### Switch Session

```graphql
mutation {
  sessions {
    switch(sessionKey: "my-session-123") {
      ok
      session { key name }
    }
  }
}
```

### Create Session

```graphql
mutation {
  sessions {
    create(name: "New Chat") {
      ok
      sessionKey
      session { key name createdAt }
    }
  }
}
```

### Delete Session

```graphql
mutation {
  sessions {
    delete(sessionKey: "old-session-123") {
      ok
      deletedKey
    }
  }
}
```

## Provider Discovery

### List Available Providers

```graphql
query {
  providers {
    list {
      id
      name
      type           # "api_key", "oauth", "subscription"
      configured
      models { id name contextWindow maxInputTokens }
    }
  }
}
```

### Get Provider Status

```graphql
query {
  providers {
    status(id: "openai") {
      id
      name
      available
      models { id name }
      lastChecked
    }
  }
}
```

## Memory Operations

### Search Memory

```graphql
query {
  memory {
    search(query: "project deadline") {
      chunks {
        id
        content
        source
        score
      }
    }
  }
}
```

### Write to Memory

```graphql
mutation {
  memory {
    write(content: "Important: Release date moved to March 15") {
      ok
      fileKey
    }
  }
}
```

## Cron Jobs

### List Cron Jobs

```graphql
query {
  cron {
    list {
      id
      name
      schedule          # cron expression
      enabled
      lastRun
      nextRun
      model
      agentId
    }
  }
}
```

### Create Cron Job

```graphql
mutation {
  cron {
    add(
      name: "Daily Report"
      schedule: "0 9 * * *"
      prompt: "Generate daily standup"
    ) {
      ok
      jobId
    }
  }
}
```

## Channels

### List Channels

```graphql
query {
  channels {
    list {
      type              # "telegram", "discord", "msteams", etc.
      accountId
      name
      online
      lastMessage
    }
  }
}
```

### Send to Channel

```graphql
mutation {
  channels {
    send(
      type: "telegram"
      accountId: "my-bot"
      target: "12345"
      message: "Hello from Moltis"
    ) {
      ok
      messageId
    }
  }
}
```

## Error Handling

GraphQL errors are returned as per-field errors with context:

```json
{
  "data": null,
  "errors": [
    {
      "message": "Invalid session key",
      "extensions": {
        "code": "SESSION_NOT_FOUND",
        "path": "sessions.switch"
      }
    }
  ]
}
```

## Web UI Integration

The web UI includes a **GraphQL** settings tab when built with the feature. At the top of that page you can enable/disable GraphQL immediately. GraphiQL playground is embedded at `/graphql` when enabled.

## Rate Limiting

GraphQL is subject to the same rate limiting as RPC:
- Per-session message limits
- Tool execution queue limits
- Provider API quotas (surfaced as `insufficient_quota` errors)

## Performance Considerations

- **Unbounded WebSocket channels**: Slow clients can accumulate messages in memory during fast streaming. Consider client-side buffering.
- **Markdown rendering**: The frontend re-renders full markdown on each delta (O(n) work). For very long responses, UI lag is possible.
- **Concurrent tool execution**: Multiple tool calls are executed in parallel, improving throughput when LLM requests several tools at once.
