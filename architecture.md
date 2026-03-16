# Moltis Architecture: Core Components and Design

**Version:** 0.10.18 (2026-03-09)  
**Repository:** https://github.com/moltis-org/moltis  
**Language:** Rust 1.91+ (2024 edition)  
**Build:** Single binary, 44 MB, Docker/Apple Container sandbox  

## Executive Summary

Moltis is a local-first, Rust-native AI gateway with an auditable agent loop (5,000 LoC), modular provider architecture, and streaming protocol. The core codebase totals approximately 236,000 lines across 51 Cargo crates with 2,300+ tests and zero `unsafe` code. It provides sandboxed execution, multi-provider LLM support, persistent memory with full-text and vector search, and extensibility through MCP servers and hooks.

**Key design principles:**
- **Type safety over strings:** Match on concrete types; avoid `serde_json::Value` except at I/O boundaries
- **Streaming first:** All provider APIs prefer streaming; handle backpressure gracefully
- **Trait-based composition:** `LlmProvider`, `ToolRegistry`, `HookRegistry` drive extensibility
- **Memory safety:** Ownership-based, zero `unsafe` unless opt-in behind feature flags
- **Fail-visible:** Explicit error types; never silently drop events or results

---

## Part 1: Crate Architecture and Dependency Graph

### Core Crates (Always Compiled)

| Crate | LoC | Role | Key Dependencies |
|-------|-----|------|------------------|
| `moltis` (CLI) | 4.0K | Entry point, CLI subcommands | clap, tokio, moltis-gateway |
| `moltis-agents` | 9.6K | Agent loop, model selection, tool execution, streaming | async-trait, tokio-stream, secrecy |
| `moltis-providers` | 17.6K | LLM provider implementations (OpenAI, Anthropic, local, etc.) | reqwest, async-openai, genai, tokio-tungstenite |
| `moltis-gateway` | 36.1K | HTTP/WS server, RPC handler, auth, channel dispatch | axum, tokio, tower, jsonwebtoken |
| `moltis-chat` | 11.5K | Chat engine, turn orchestration, agent invocation | moltis-agents, moltis-tools, moltis-memory |
| `moltis-tools` | 21.9K | Tool execution, sandbox (Docker/Apple), WASM runtime | wasmtime, tokio, ipnet |
| `moltis-config` | 7.0K | Schema validation, config parsing, directories | serde_yaml, toml, directories |
| `moltis-sessions` | 3.8K | Session JSONL persistence, auto-compaction | sqlx, tokio |
| `moltis-plugins` | 1.9K | Hook registry, event dispatch, plugin loader | async-trait, toml |
| `moltis-service-traits` | 1.3K | Trait interfaces for domain services | async-trait, thiserror |
| `moltis-common` | 1.1K | Shared types, hook definitions, error types | thiserror |
| `moltis-protocol` | 0.8K | Wire protocol types, frame definitions, constants | serde |

### Optional Crates (Feature-Gated)

**Web & UI** (4.5K LoC)
- `moltis-web`: Askama templates, static assets, web UI server

**Voice I/O** (6.0K LoC)
- `moltis-voice`: 15+ TTS and STT provider integrations

**Memory & Embeddings** (5.9K LoC)
- `moltis-memory`: SQLite + full-text search, embeddings cache
- `moltis-qmd`: Optional sidecar-based vector search

**Channels** (14.9K LoC)
- `moltis-telegram`, `moltis-discord`, `moltis-msteams`, `moltis-whatsapp`, `moltis-slack`

**Browser Automation** (5.1K LoC)
- `moltis-browser`: Playwright-based automation

**Scheduling** (5.2K LoC)
- `moltis-cron`, `moltis-caldav`: Task scheduling and iCalendar integration

**Extensibility** (9.1K LoC)
- `moltis-mcp`: Model Context Protocol (stdio + HTTP/SSE)
- `moltis-skills`: OpenClaw skill system
- `moltis-wasm-tools`: WASM tool runtime and precompilation

**Authentication & Security** (6.6K LoC)
- `moltis-auth`: Password + passkey (WebAuthn) + API keys
- `moltis-oauth`: GitHub Copilot, OpenAI Codex flows
- `moltis-onboarding`: Setup code, initial user creation
- `moltis-vault`: XChaCha20-Poly1305 vault

**Other** (18.3K LoC)
- Networking, metrics, projects, import, native bridges, etc.

### Crate Dependencies Tree (Simplified)

```
moltis (CLI)
├── moltis-gateway (HTTP/WS server)
│   ├── moltis-agents (agent loop)
│   │   ├── moltis-config (schema)
│   │   ├── moltis-common (types)
│   │   └── moltis-protocol (wire types)
│   ├── moltis-chat (orchestrator)
│   │   ├── moltis-agents
│   │   ├── moltis-tools (exec, sandbox)
│   │   ├── moltis-memory (RAG)
│   │   └── moltis-plugins (hooks)
│   ├── moltis-auth (credentials, sessions)
│   ├── moltis-providers (LLM backends)
│   │   └── moltis-agents (types)
│   ├── moltis-channels (Telegram, Discord, etc.)
│   └── [optional crates]
└── moltis-config
```

---

## Part 2: Agent Loop Architecture (Runner)

The agent loop is the core decision-making engine. Source: `crates/agents/src/runner.rs` (~600 LoC).

### Conceptual Flow

```
┌─────────────────────────────────────────────┐
│ 1. Assemble Messages                        │
│    - Load history (sessions + memory)       │
│    - Build system prompt (context, tools)   │
│    - Add user input + attachments           │
└──────────────┬──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────┐
│ 2. Select Provider & Model                  │
│    - Provider priority chain                │
│    - Model-specific reasoning effort        │
│    - Tool mode resolution (native/text)     │
└──────────────┬──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────┐
│ 3. Call Provider (with streaming)           │
│    - SSE or WebSocket transport             │
│    - Accumulate text & tool calls           │
│    - Record usage stats                     │
└──────────────┬──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────┐
│ 4. Parse Tool Calls (if present)            │
│    - Native (Anthropic, OpenAI)             │
│    - Text-based (fenced, XML, JSON)         │
│    - Repair malformed JSON                  │
└──────────────┬──────────────────────────────┘
               │
       ┌───────┴───────┐
       │               │
   Tool Calls       Text Only
       │               │
  ┌────▼────┐     ┌────▼────┐
  │ Execute │     │ Return  │
  │ Tools   │     │ Answer  │
  │ (loop)  │     │ (done)  │
  └────┬────┘     └─────────┘
       │
       │ [insert results]
       │
   ┌───┴─────────────────┐
   │ Iteration counter   │
   │ ≤ max_iterations?   │
   └───┬───────────┬─────┘
       │ Yes       │ No
       │           ├──────────────────┐
       │           │ Return error:    │
       │           │ Max iterations   │
       │           └──────────────────┘
       │
  [go to step 3]
```

### Key Runtime Functions

#### `pub async fn run_agent(...) -> Result<AgentRunResult>`

Signature:
```rust
pub async fn run_agent(
    provider: Arc<dyn LlmProvider>,
    messages: Vec<ChatMessage>,
    tool_registry: &ToolRegistry,
    hook_registry: &HookRegistry,
    on_event: Option<OnEvent>,
    config: &ToolsConfig,
    /// Maximum tool result size (bytes) before truncation.
    max_tool_result_bytes: usize,
) -> Result<AgentRunResult, AgentRunError>
```

Returns:
```rust
pub struct AgentRunResult {
    pub text: String,                // Final text response
    pub iterations: usize,           // Number of LLM calls
    pub tool_calls_made: usize,      // Total tools invoked
    pub usage: Usage,                // Cumulative tokens
    pub request_usage: Usage,        // Last request tokens
    pub raw_llm_responses: Vec<serde_json::Value>, // Debug
}
```

#### Streaming Events

The runner emits `RunnerEvent` values via callback (`OnEvent`):

```rust
pub enum RunnerEvent {
    Thinking,                        // Show spinner
    ThinkingDone,                    // Hide spinner
    ToolCallStart {
        id: String,
        name: String,
        arguments: serde_json::Value,
    },
    ToolCallEnd {
        id: String,
        name: String,
        success: bool,
        error: Option<String>,
        result: Option<serde_json::Value>,
    },
    ThinkingText(String),            // Reasoning/planning
    TextDelta(String),               // Output text fragment
    Iteration(usize),                // Loop iteration #
    SubAgentStart { task, model, depth },    // Delegation
    SubAgentEnd { task, model, depth, ... }, // Delegation complete
    RetryingAfterError {
        error: String,
        delay_ms: u64,
    },
}
```

### Error Handling & Retries

The runner distinguishes between three error categories and retries transient errors:

**1. Context Window Exceeded**
- Pattern detection: "context_length_exceeded", "max_tokens", "token limit", etc.
- Type: `AgentRunError::ContextWindowExceeded(String)`
- Action: Return immediately (not retryable)
- Recovery: Upstream should compact or drop older messages

**2. Rate Limiting (HTTP 429)**
- Pattern detection: "http 429", "too many requests", "rate_limit"
- Retry strategy: Exponential backoff with cap
  - Initial: 2,000 ms
  - Max: 60,000 ms
  - Max retries: 10 attempts
- Respects `Retry-After` headers when present

**3. Transient Server Errors (5xx)**
- Pattern detection: "http 5xx", "503", "bad gateway", "service unavailable", "overloaded"
- Retry strategy: Fixed 2-second delay
- Max retries: 3 attempts per call

**4. Billing/Quota Exhaustion**
- Pattern detection: "insufficient_quota", "billing limit", "credit balance"
- Action: Return immediately (not retryable short-term)

Code snippet:
```rust
fn next_retry_delay_ms(
    msg: &str,
    server_retries_remaining: &mut u8,
    rate_limit_retries_remaining: &mut u8,
    rate_limit_backoff_ms: &mut Option<u64>,
) -> Option<u64> {
    // Check billing → not retryable
    if is_billing_quota_error(msg) { return None; }
    
    // Check rate limit → exponential backoff
    if is_rate_limit_error(msg) {
        if *rate_limit_retries_remaining == 0 { return None; }
        *rate_limit_retries_remaining -= 1;
        let backoff = next_rate_limit_retry_ms(*rate_limit_backoff_ms);
        *rate_limit_backoff_ms = Some(backoff);
        return Some(backoff.clamp(1, RATE_LIMIT_MAX_RETRY_MS));
    }
    
    // Check server error → fixed delay
    if is_retryable_server_error(msg) {
        if *server_retries_remaining == 0 { return None; }
        *server_retries_remaining -= 1;
        return Some(SERVER_RETRY_DELAY.as_millis() as u64);
    }
    
    None
}
```

### Tool Parsing (Text-Based Models)

For models without native tool calling, the runner extracts tool calls from free-form text.

Supported formats (priority order):
1. **Fenced blocks:** `` ```tool_call\n{"tool": "name", "arguments": {...}}\n``` ``
2. **XML functions:** `<function=name><parameter=key>value</parameter></function>`
3. **Bare JSON:** `{"tool": "name", "arguments": {...}}`

Example (text-based model output):
```
Let me search for that.
```tool_call
{"tool": "web_search", "arguments": {"query": "rust async patterns"}}
```

Here are the results...
```

The parser:
1. Finds all blocks (fenced, XML, JSON)
2. De-overlaps (keeps first occurrence)
3. Extracts remaining text
4. Returns `(Vec<ToolCall>, Option<String>)`

Source: `crates/agents/src/tool_parsing.rs`

### Tool Result Sanitization

Before feeding tool results back to the LLM, the runner sanitizes large/noisy payloads:

```rust
pub fn sanitize_tool_result(input: &str, max_bytes: usize) -> String {
    // 1. Strip base64 data URIs ≥ 200 chars → "[screenshot captured]"
    // 2. Strip hex sequences ≥ 200 chars → "[hex data removed — N bytes]"
    // 3. Truncate to max_bytes at char boundary → "[truncated — N bytes total]"
}
```

This prevents context explosion from screenshot/image results while preserving JSON structure.

### Iteration Limits

- **Default max iterations:** 25 (unless configured)
- **Per-crate config:** `ToolsConfig::agent_max_iterations`
- **Fallback:** `DEFAULT_AGENT_MAX_ITERATIONS = 25`

---

## Part 3: Provider Model and Implementations

Source: `crates/providers/src/` (~17.6K LoC)

### Provider Trait Interface

```rust
#[async_trait]
pub trait LlmProvider: Send + Sync {
    fn name(&self) -> &str;
    fn id(&self) -> &str;
    
    async fn complete(
        &self,
        messages: &[ChatMessage],
        tools: &[serde_json::Value],
    ) -> anyhow::Result<CompletionResponse>;
    
    fn supports_tools(&self) -> bool { false }
    fn context_window(&self) -> u32 { 200_000 }
    fn supports_vision(&self) -> bool { false }
    fn tool_mode(&self) -> Option<ToolMode> { None }
    
    fn stream(
        &self,
        messages: Vec<ChatMessage>,
        tools: Vec<serde_json::Value>,
    ) -> Pin<Box<dyn Stream<Item = StreamEvent> + Send>>;
    
    fn metadata(&self) -> Option<ModelMetadata> { None }
    fn reasoning_effort(&self) -> Option<ReasoningEffort> { None }
}
```

### Provider Implementations

#### A. API Key Providers (OpenAI-Compatible)

**Providers:**
- OpenAI (OpenAI API + o-series reasoning)
- Anthropic (Claude family)
- Google Gemini
- Mistral
- DeepSeek
- Groq, xAI, OpenRouter, Cerebras, MiniMax, Moonshot (Kimi), Venice, Zhipu (Z.AI)

**Common traits:**
- Streaming via SSE or WebSocket
- Native tool calling
- Vision/multimodal support
- Model discovery (`/v1/models` endpoint)
- Custom base URLs (BYOM providers like OpenRouter)

**Implementation details:**

OpenAI provider (`crates/providers/src/openai.rs`):
```rust
pub struct OpenAiProvider {
    api_key: secrecy::Secret<String>,
    model: String,
    base_url: String,
    stream_transport: ProviderStreamTransport,
    metadata_cache: tokio::sync::OnceCell<ModelMetadata>,
    tool_mode_override: Option<ToolMode>,
    reasoning_effort: Option<ReasoningEffort>,
}
```

Default models: GPT-5.2, GPT-5.2 Chat Latest, GPT-5 Mini

Anthropic provider (`crates/providers/src/anthropic.rs`):
```rust
pub struct AnthropicProvider {
    api_key: secrecy::Secret<String>,
    model: String,
    base_url: String,
    alias: Option<String>,  // For metrics
    reasoning_effort: Option<ReasoningEffort>,
}
```

Tool conversion:
- Generic → Anthropic: `{"name", "description", "input_schema"}`
- Parse: `tool_use` blocks from content array
- Reasoning: Budget tokens 4K/10K/32K for Low/Medium/High

#### B. OAuth Providers

**OpenAI Codex** (`provider-openai-codex` feature)
- OAuth callback: `localhost:1455`
- Fallback: Manual paste of callback URL
- Token storage: `provider_keys.json`

**GitHub Copilot** (`provider-github-copilot` feature)
- Device-flow auth (code entry on github.com)
- Requires active Copilot subscription
- Crates: `moltis-oauth` for auth; `moltis-provider-setup` for setup UI

#### C. Local LLM Providers

**Ollama** (OpenAI-compatible)
- Auto-detect: `http://127.0.0.1:11434`
- No auth required
- Inline model discovery

**LM Studio / llama.cpp**
- Auto-detect: `http://127.0.0.1:1234`
- No auth required
- Any OpenAI-compatible endpoint

**Local LLM (GGUF)** (`local-llm` feature)
- Runs models directly via `llama-cpp-2` crate
- CPU + GPU support (Metal on macOS, CUDA on Linux)
- System info querying (RAM, disk)
- Chat template support (many GGUF architectures)

### Provider Registry & Selection

Source: `crates/providers/src/lib.rs`

**Model ID namespacing:**
```rust
pub fn namespaced_model_id(provider: &str, model_id: &str) -> String {
    format!("{provider}::{model_id}")
    // Example: "openai::gpt-5.2"
}
```

**Reasoning effort suffixes:**
```rust
pub fn split_reasoning_suffix(model_id: &str) 
    -> (&str, Option<ReasoningEffort>) {
    // Example: "anthropic::claude-opus-4-5@reasoning-high"
    // → ("anthropic::claude-opus-4-5", Some(High))
}
```

**Provider chain / fallback:**
- `ProvidersConfig.offered`: Ordered list of providers to display
- Per-provider `models` field: Preferred models shown first
- `chat.priority_models`: Global defaults
- Automatic failover if primary provider unavailable

**Configuration example** (`moltis.toml`):
```toml
[providers]
offered = ["openai", "anthropic", "gemini"]

[providers.openai]
enabled = true
models = ["gpt-5.2", "gpt-5-mini"]
stream_transport = "websocket"  # or "sse"

[providers.anthropic]
enabled = true

[chat]
priority_models = ["gpt-5.2"]
```

### Streaming Protocol

Providers support two transport mechanisms:

**1. Server-Sent Events (SSE)**
- HTTP streaming via `Content-Type: text/event-stream`
- Compatible with all HTTP proxies
- Default transport for most providers

**2. WebSocket**
- Bidirectional streaming
- Lower latency for chat applications
- Requires proxy support (Nginx, HAProxy)

**Configuration:**
```rust
pub enum ProviderStreamTransport {
    Sse,
    Websocket,
    Auto,  // Provider default
}
```

### Supported Models & Capabilities

| Provider | Reasoning | Vision | Context | Native Tools | Auto-Discovery |
|----------|-----------|--------|---------|--------------|----------------|
| OpenAI | o-series | ✓ | 200K | ✓ | ✓ |
| Anthropic | Extended thinking | ✓ | 200K | ✓ | — |
| Gemini | — | ✓ | 1M | ✓ | ✓ |
| DeepSeek | ✓ (R1) | — | 128K | ✓ | ✓ |
| Mistral | — | ✓ | 200K | ✓ | ✓ |
| Groq | — | — | 8K | ✓ | ✓ |
| Ollama | — | — | Model-dep | — | ✓ |
| Local GGUF | — | — | Model-dep | — | — |

---

## Part 4: Protocol Design (Wire Protocol v4)

Source: `crates/protocol/src/lib.rs` (~0.8K LoC, but comprehensive)

### Version History

- **v3:** Initial RPC protocol (backward-compatible)
- **v4:** Bidirectional RPC, streaming frames, channel multiplexing

### Constants

```rust
pub const PROTOCOL_VERSION: u32 = 4;
pub const MAX_PAYLOAD_BYTES: usize = 524_288;     // 512 KB
pub const MAX_BUFFERED_BYTES: usize = 1_572_864;  // 1.5 MB
pub const TICK_INTERVAL_MS: u64 = 30_000;         // 30s keepalive
pub const HANDSHAKE_TIMEOUT_MS: u64 = 10_000;     // 10s
pub const DEDUPE_TTL_MS: u64 = 300_000;           // 5 min dedup
pub const DEDUPE_MAX_ENTRIES: usize = 1_000;
```

### Frame Types (JSON over WebSocket)

#### 1. RequestFrame (client → server or server → client in v4)

```json
{
  "type": "req",
  "id": "request-1",
  "method": "chat.send",
  "params": { "sessionId": "...", "text": "hello" },
  "channel": "session:xyz"  // optional
}
```

#### 2. ResponseFrame (server → client or client → server in v4)

```json
{
  "type": "res",
  "id": "request-1",
  "ok": true,
  "payload": { "sessionId": "...", "messageId": "..." },
  "channel": "session:xyz"  // optional
}
```

Error response:
```json
{
  "type": "res",
  "id": "request-1",
  "ok": false,
  "error": {
    "code": "FORBIDDEN",
    "message": "User not authorized",
    "retryable": false
  }
}
```

#### 3. EventFrame (server → client push)

Simple event:
```json
{
  "type": "event",
  "event": "presence.online",
  "payload": { "userId": "...", "timestamp": 1234567890 },
  "seq": 42
}
```

Streamed event (chunked delivery for large payloads):
```json
{
  "type": "event",
  "event": "chat",
  "payload": { "token": "hello" },
  "seq": 43,
  "stream": "run-abc-123",  // stream group ID
  "done": false             // false = more coming, true = final
}
```

### Handshake (Connect)

v4 format (extensible):
```json
{
  "protocol": { "min": 3, "max": 4 },
  "client": {
    "id": "web-client-1",
    "version": "1.0.0",
    "platform": "browser",
    "mode": "operator"
  },
  "auth": {
    "token": "...",
    "password": "...",
    "api_key": "..."
  },
  "extensions": {
    "moltis": {
      "caps": ["audio"],
      "pathEnv": "/usr/bin"
    }
  }
}
```

Server hello response:
```json
{
  "type": "hello-ok",
  "protocol": 4,
  "server": {
    "version": "0.10.18",
    "commit": "abc123...",
    "connId": "conn-def456"
  },
  "features": {
    "methods": ["chat.send", "chat.history", ...],
    "events": ["chat", "presence", "health", ...]
  },
  "policy": {
    "maxPayload": 524288,
    "maxBufferedBytes": 1572864,
    "tickIntervalMs": 30000
  }
}
```

### Error Codes

v4 standardized:
- `UNKNOWN_METHOD`: RPC method not found
- `UNAUTHORIZED`: Auth required/failed
- `FORBIDDEN`: Authenticated but not allowed
- `NOT_FOUND`: Resource doesn't exist
- `CONFLICT`: State conflict (e.g., duplicate session)
- `RATE_LIMITED`: Too many requests
- `TIMEOUT`: Operation took too long
- `INTERNAL`: Server error
- `PROTOCOL_ERROR`: Malformed frame
- `PAYLOAD_TOO_LARGE`: Message > MAX_PAYLOAD_BYTES

v3 backward-compat:
- `NOT_LINKED`, `NOT_PAIRED`, `AGENT_TIMEOUT`, `INVALID_REQUEST`, `UNAVAILABLE`

### Subscriptions & Events

**Wildcard subscription:**
```rust
pub const WILDCARD: &str = "*";  // Receive all events
```

**Known events:**
- `tick`: Keepalive / periodic heartbeat
- `shutdown`: Server shutting down
- `agent`: Agent started/stopped
- `chat`: Chat message / streaming token
- `presence`: User online/offline
- `health`: System health status
- `exec.approval.requested`: Tool exec requires approval
- `exec.approval.resolved`: Approval decision
- `device.pair.requested`: Device pairing flow
- `device.pair.resolved`: Pairing complete
- `node.pair.requested`: Remote node pairing
- `node.pair.resolved`: Node pairing complete
- `node.invoke.request`: RPC from node

### Authentication & Authorization

**Roles:**
- `operator`: Human user (full control)
- `node`: Remote Moltis instance (limited delegation)

**Scopes:**
- `operator.admin`: Full access
- `operator.read`: Read-only
- `operator.write`: Send messages, modify settings
- `operator.approvals`: Approve exec/pairing

**Auth methods:**
- Password (Argon2id hashed)
- Passkey (WebAuthn)
- API key (rate-limited)
- Device token (node-to-node)

---

## Part 5: Supporting Systems

### Message & Turn Model

Source: `crates/agents/src/model.rs` (~300 LoC)

Typed message interface (never strings):

```rust
#[derive(Debug, Clone)]
pub enum ChatMessage {
    System { content: String },
    User { content: UserContent },
    Assistant { content: Option<String>, tool_calls: Vec<ToolCall> },
    Tool { tool_call_id: String, content: String },
}

pub enum UserContent {
    Text(String),
    Multimodal(Vec<ContentPart>),
}

pub enum ContentPart {
    Text(String),
    Image { media_type: String, data: String },
}

pub struct ToolCall {
    pub id: String,
    pub name: String,
    pub arguments: serde_json::Value,
}

pub struct Usage {
    pub input_tokens: u32,
    pub output_tokens: u32,
}
```

**Serialization:**
- To OpenAI format: `to_openai_value()` (handles vision, tool calls)
- From JSON: `values_to_chat_messages()` (loads history, handles orphan cleanup)

### Prompt Assembly

Source: `crates/agents/src/prompt.rs` (~150 LoC)

**Context injected into system prompt:**

```rust
pub struct PromptRuntimeContext {
    pub host: PromptHostRuntimeContext {
        pub host: Option<String>,           // hostname
        pub os: Option<String>,             // "linux", "macos"
        pub arch: Option<String>,           // "aarch64", "x86_64"
        pub shell: Option<String>,          // "/bin/zsh"
        pub time: Option<String>,           // ISO 8601 localized
        pub today: Option<String>,          // "2026-03-16"
        pub provider: Option<String>,       // "anthropic"
        pub model: Option<String>,          // "claude-opus-4-5"
        pub session_key: Option<String>,    // session ID
        pub surface: Option<String>,        // "web", "telegram", "cron"
        pub session_kind: Option<String>,   // "web", "channel", "cron"
        pub channel_type: Option<String>,   // "telegram", "discord"
        pub channel_chat_id: Option<String>,
        pub data_dir: Option<String>,       // "~/.moltis"
        pub sudo_status: Option<String>,
        pub timezone: Option<String>,
        pub location: Option<String>,       // "lat,lon"
        // ... more
    },
    pub sandbox: Option<PromptSandboxRuntimeContext> {
        pub exec_sandboxed: bool,
        pub backend: Option<String>,        // "docker", "apple-container"
        pub image: Option<String>,          // container image
        pub home: Option<String>,           // sandbox home dir
        pub workspace_path: Option<String>,
    },
    pub nodes: Option<PromptNodesRuntimeContext> {
        pub nodes: Vec<PromptNodeInfo>,     // remote nodes
    },
}
```

**Voice mode suffix** (Layer 1 of TTS friendliness):
- No URLs (instead: "the Rust docs site")
- No markdown, lists, or headers
- Conversational prose

### Tool Registry

Source: `crates/agents/src/tool_registry.rs` (~150 LoC)

Manages available tools as JSON schemas:

```rust
pub struct ToolRegistry {
    tools: HashMap<String, serde_json::Value>,  // tool ID → schema
    metadata: HashMap<String, ToolMetadata>,     // ID → info
}

pub struct ToolMetadata {
    pub name: String,
    pub description: String,
    pub requires_approval: bool,
    pub tags: Vec<String>,
}
```

Tool schema format (JSON Schema):
```json
{
  "name": "web_search",
  "description": "Search the web",
  "parameters": {
    "type": "object",
    "properties": {
      "query": { "type": "string" }
    },
    "required": ["query"]
  }
}
```

### Hook System

Source: `crates/common/src/hooks.rs` (~100 LoC)

Event-based extensibility with 15 lifecycle events:

```rust
pub enum HookPayload {
    BeforeToolCall { tool_name: String, arguments: serde_json::Value },
    AfterToolCall { tool_name: String, result: serde_json::Value },
    BeforeLlmCall { messages: Vec<ChatMessage> },
    AfterLlmCall { response: CompletionResponse },
    SessionStart { session_id: String },
    SessionEnd { session_id: String },
    // ... 9 more
}

pub enum HookAction {
    Allow,
    Block { reason: String },
    Modify { value: serde_json::Value },
}
```

**Circuit breaker:**
- Plugins can block tool calls with reason
- Error budget: 3 failures before disabling plugin
- Metrics: hooks.called, hooks.failed, hooks.blocked

### Session Persistence

Source: `crates/sessions/src/` (~3.8K LoC)

Sessions are JSONL files:
```json
{"role": "user", "content": "hello", "created_at": "..."}
{"role": "assistant", "content": "hi", "model": "claude-opus-4-5", "inputTokens": 100, "outputTokens": 50}
{"role": "tool_result", "tool_call_id": "call-123", "result": "..."}
```

Auto-compaction:
- Trim old messages when token count exceeds threshold
- Preserve important context (system prompt, recent turns)
- Keep metadata (created_at, model, usage)

### Security Features

**Secret handling:**
- All API keys: `secrecy::Secret<String>`
- Exposed only at consumption point (HTTP request)
- Custom `Debug` impl redacts as `[REDACTED]`
- Zeroed on drop

**SSRF protection:**
```rust
// Blocks loopback, private, link-local, CGNAT IPs
fn is_allowed_ip(addr: IpAddr) -> bool {
    !addr.is_loopback() && !addr.is_private() && !addr.is_link_local()
}
```

**Sandbox execution:**
- Docker (Linux) or Apple Container (macOS)
- Per-session isolation
- Network filtering (optional)

**Authentication:**
- Password + passkey (WebAuthn)
- Rate-limited (per-IP throttle)
- Setup code (one-time, printed to terminal)

---

## Part 6: Key Design Decisions & Trade-Offs

### 1. Agent Loop Design: Simple State Machine vs. Complex Orchestrator

**Decision:** Simple state machine (25 max iterations, linear tool execution)

**Trade-off:**
- ✓ Auditable (code fits ~600 LoC in one file)
- ✓ Predictable token consumption
- ✗ Cannot handle complex multi-step workflows (e.g., MapReduce over large datasets)
- ✗ No concurrent tool execution by default

**Rationale:** Moltis prioritizes transparency and control for local-first use. Complex workflows are better handled by explicit skill composition or sub-agents.

### 2. Tool Mode: Native vs. Text-Based

**Decision:** Provider trait reports `supports_tools()`, but fallback to text parsing is always available.

**Implementation:**
```rust
pub enum ToolMode {
    Native,      // Provider has native tool calling
    Text,        // Parse from free-form text
    Off,         // No tools
}
```

**Trade-off:**
- ✓ Fallback for providers with broken/missing tool APIs
- ✓ Single codebase handles both native and text-based models
- ✗ Text parsing is fragile (model formatting variance)
- ✗ Additional latency (regex + JSON repair)

**Rationale:** Enables support for older/budget models while preferring native APIs when available.

### 3. Streaming Protocol: Multiple Transports (SSE + WebSocket)

**Decision:** Providers can stream via SSE (default) or WebSocket, configured per-provider.

**Trade-off:**
- ✓ Broader proxy compatibility (SSE works everywhere)
- ✓ Lower overhead for serverless (SSE is simpler)
- ✗ Increased complexity (two streaming parsers)
- ✗ Proxy misconfiguration common (WebSocket upgrade issues)

**Rationale:** Moltis targets diverse deployment scenarios (Fly.io, DigitalOcean, self-hosted). SSE handles most cases; WebSocket is opt-in for latency-sensitive deployments.

### 4. Memory Safety: Zero `unsafe` Code (Except FFI)

**Decision:** Workspace-wide `unsafe_code = "deny"`, except opt-in `local-embeddings` feature.

**Trade-off:**
- ✓ No memory bugs, buffer overflows, use-after-free
- ✗ Slight performance overhead (no manual SIMD, etc.)
- ✗ FFI wrappers are still unsafe (e.g., llama-cpp-2)

**Rationale:** Primary value is correctness and auditability. FFI is isolated behind a feature flag for users concerned about binary embeddings.

### 5. Config Validation: Schema-Based vs. Runtime

**Decision:** Static schema map + semantic warnings (`moltis-config/src/validate.rs`)

**Trade-off:**
- ✓ Typos caught at startup
- ✓ Missing fields reported before agent loop
- ✗ Config drift (schema must match code)
- ✗ Warnings are not errors (can miss issues)

**Rationale:** Moltis runs unattended (cron, cloud). Early validation prevents silent failures.

### 6. Provider Architecture: Trait vs. Enum Dispatch

**Decision:** Trait-based `dyn LlmProvider` with Arc wrapper.

**Trade-off:**
- ✓ Easy to add new providers (implement trait)
- ✓ Runtime provider selection
- ✗ Dynamic dispatch (vtable lookups) vs. static monomorphization
- ✗ Trait object conversion overhead

**Rationale:** Most workloads do not call the LLM in tight loops. The flexibility to swap providers at runtime outweighs the performance cost.

### 7. Session Format: JSONL vs. SQLite

**Decision:** JSONL for session messages, SQLite for metadata (cron jobs, projects).

**Trade-off:**
- ✓ JSONL is human-readable and version-control-friendly
- ✓ Easy to extend (just add fields)
- ✓ Fast streaming reads
- ✗ No indexing (slow to search old sessions)
- ✗ Memory-intensive for 10K+ turn sessions

**Rationale:** Sessions are typically 50–500 turns. JSONL simplicity wins. For long-running memory, vector embeddings are indexed in SQLite.

---

## Part 7: Metrics, Testing, and Observability

### Tracing

All async functions instrumented with `#[tracing::instrument]`:
```rust
#[tracing::instrument(skip(provider, messages))]
pub async fn run_agent(
    provider: Arc<dyn LlmProvider>,
    messages: Vec<ChatMessage>,
    // ...
) -> Result<AgentRunResult, AgentRunError>
```

Logging levels:
- `error!`: Unrecoverable (context window exceeded, auth failed)
- `warn!`: Recoverable but unexpected (provider unavailable, retry)
- `info!`: Operational milestones (agent started, session created)
- `debug!`: Detailed diagnostics (token counts, tool arguments)
- `trace!`: Very verbose (every stream event)

### Metrics

Emitted via `metrics::counter!` and `metrics::histogram!`:
```rust
counter!("llm.requests_total", "provider" => "openai", "model" => "gpt-5.2");
histogram!("llm.tokens_used", usage.input_tokens + usage.output_tokens);
histogram!("agent.iterations", iterations as u64);
counter!("tools.executed", "tool" => "web_search");
counter!("tools.errors", "tool" => "exec", "error" => "timeout");
```

Export format: Prometheus `/metrics` endpoint (built-in).

### Testing

Test coverage: 2,300+ tests across core crates.

**Unit tests** (inline):
```rust
#[cfg(test)]
mod tests {
    #[test]
    fn test_sanitize_tool_name() {
        assert_eq!(sanitize_tool_name("\"web_search\""), "web_search");
    }
}
```

**Integration tests** (e.g., `crates/agents/tests/integration.rs`):
- Mock provider implementation
- Tool registry with sample tools
- Full agent loop execution

**E2E tests** (web UI):
- Playwright-based (JavaScript)
- Playwright helpers: `getByRole()`, `waitForWsConnected()`
- No timeout waits; explicit state checks

---

## Part 8: Deployment & Distribution

### Release Cadence

**Date-based versioning:** `YYYYMMDD.NN` (e.g., `20260309.01`)
- `cargo.toml` version: Static `0.1.0`
- Real version: Injected via `MOLTIS_VERSION` env var at build time

**Latest release:** v0.10.18 (2026-03-09)

### Binary Size

- **Core (no UI/WASM):** ~40 MB (release build, stripped)
- **Full (with web UI + WASM):** ~50 MB

### Build System

- **Toolchain:** Rust 1.91+, 2024 edition
- **Build tool:** `just` (command runner)
- **Profile:** Release with LTO thin, panic=abort, strip
- **Target:** Linux x86_64, macOS aarch64/x86_64

Commands:
```bash
just build-release              # Build core
just build-release-with-wasm    # Build + WASM tools
just build-css                  # Rebuild Tailwind CSS
```

### Docker/OrbStack

Multi-arch image (amd64, arm64):
```bash
docker run -d \
  --name moltis \
  -p 13131:13131 \
  -v moltis-config:/home/moltis/.config/moltis \
  -v moltis-data:/home/moltis/.moltis \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/moltis-org/moltis:latest
```

Environment variables (unattended mode):
- `MOLTIS_PASSWORD`: Initial password
- `MOLTIS_PROVIDER`: Default provider (e.g., `openai`)
- `MOLTIS_API_KEY`: Default API key
- `MOLTIS_VERSION`: Injected by build system

---

## Appendix A: File Structure

```
moltis/
├── README.md                          # Overview, crate map
├── Cargo.toml                         # Workspace config, lints, deps
├── CHANGELOG.md                       # Release notes (git-cliff)
├── CLAUDE.md                          # Development guidelines
├── crates/
│   ├── agents/                        # Agent loop, streaming, tools
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── runner.rs              # Main agent loop (600 LoC)
│   │   │   ├── model.rs               # Message types, LLM trait
│   │   │   ├── prompt.rs              # System prompt context
│   │   │   ├── tool_parsing.rs        # Text-based tool extraction
│   │   │   ├── tool_registry.rs       # Tool management
│   │   │   └── ... (10 more files)
│   │   └── Cargo.toml
│   ├── providers/                     # LLM providers (OpenAI, Anthropic, etc.)
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── openai.rs              # OpenAI + o-series reasoning
│   │   │   ├── anthropic.rs           # Claude family
│   │   │   ├── openai_compat.rs       # Mistral, Groq, etc.
│   │   │   ├── github_copilot.rs      # OAuth provider
│   │   │   ├── local_llm/             # GGUF models
│   │   │   ├── local_gguf/            # llama.cpp wrapper
│   │   │   └── ... (more)
│   │   └── Cargo.toml
│   ├── gateway/                       # HTTP/WS server, RPC
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── server.rs              # Axum setup
│   │   │   ├── rpc.rs                 # RPC method handlers
│   │   │   ├── auth.rs                # Password, passkey, API keys
│   │   │   └── ...
│   │   └── Cargo.toml
│   ├── chat/                          # Chat engine, turn orchestration
│   ├── tools/                         # Tool execution, sandbox
│   ├── config/                        # Schema, validation
│   ├── sessions/                      # JSONL persistence
│   ├── plugins/                       # Hook dispatch
│   ├── protocol/                      # Wire protocol types
│   ├── service-traits/                # Service interfaces
│   ├── common/                        # Shared types
│   ├── cli/                           # CLI entry point
│   ├── web/                           # Web UI server
│   ├── voice/                         # TTS/STT providers
│   ├── memory/                        # Embeddings, RAG
│   ├── [channels]/                    # Telegram, Discord, etc.
│   └── ...
├── docs/
│   ├── src/
│   │   ├── providers.md               # Provider setup guide
│   │   ├── comparison.md              # Moltis vs. competitors
│   │   ├── security.html              # Security architecture
│   │   └── ... (mdBook sources)
│   └── book.toml
├── scripts/
│   ├── prepare-release.sh
│   ├── local-validate.sh
│   └── ...
└── justfile                           # Build recipes
```

---

## Appendix B: Core Type Signatures

### Agent Loop

```rust
pub async fn run_agent(
    provider: Arc<dyn LlmProvider>,
    messages: Vec<ChatMessage>,
    tool_registry: &ToolRegistry,
    hook_registry: &HookRegistry,
    on_event: Option<OnEvent>,
    config: &ToolsConfig,
    max_tool_result_bytes: usize,
) -> Result<AgentRunResult, AgentRunError>;

pub struct AgentRunResult {
    pub text: String,
    pub iterations: usize,
    pub tool_calls_made: usize,
    pub usage: Usage,
    pub request_usage: Usage,
    pub raw_llm_responses: Vec<serde_json::Value>,
}
```

### LLM Provider

```rust
#[async_trait]
pub trait LlmProvider: Send + Sync {
    fn name(&self) -> &str;
    fn id(&self) -> &str;
    async fn complete(&self, messages: &[ChatMessage], tools: &[serde_json::Value])
        -> anyhow::Result<CompletionResponse>;
    fn supports_tools(&self) -> bool;
    fn context_window(&self) -> u32;
    fn supports_vision(&self) -> bool;
    fn stream(&self, messages: Vec<ChatMessage>, tools: Vec<serde_json::Value>)
        -> Pin<Box<dyn Stream<Item = StreamEvent> + Send>>;
}
```

### Chat Message

```rust
pub enum ChatMessage {
    System { content: String },
    User { content: UserContent },
    Assistant { content: Option<String>, tool_calls: Vec<ToolCall> },
    Tool { tool_call_id: String, content: String },
}

pub enum UserContent {
    Text(String),
    Multimodal(Vec<ContentPart>),
}

pub enum ContentPart {
    Text(String),
    Image { media_type: String, data: String },
}
```

---

## Conclusion

Moltis is a meticulously architected Rust system with:
- **Auditable agent loop** (5,000 LoC core) enabling transparent AI reasoning
- **Modular provider support** (17.6K LoC) spanning OpenAI, Anthropic, Gemini, local models
- **Robust protocol** (streaming, bidirectional RPC, multiplexing)
- **Production-grade features** (sandboxing, auth, memory, hooks)
- **Zero unsafe code** in core (memory safety by default)
- **Comprehensive testing** (2,300+ tests, E2E coverage)

The architecture prioritizes **correctness, auditability, and deployability** for local-first AI applications. Trade-offs favor simplicity over raw performance, transparency over black-box optimization.

