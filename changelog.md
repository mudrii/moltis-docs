# Moltis Release History

## v0.10.18 - 2026-03-09

### Added
- Gateway provider discovery startup is now non-blocking
- Memory history tracking and improved local-llm memory reporting
- iOS local llama.cpp memory field in GraphQL schema
- Reasoning fields support for kimi models
- Chat tabs to filter between sessions and cron jobs
- OAuth callback URL fallback (pasted callback support)
- Reasoning effort support for models with extended thinking

### Changed
- Web/WASM assets externalised to reduce memory footprint
- Chat history hydration moved to paged HTTP (from WebSocket)
- Sessions pagination implemented with auto-load older history

### Removed
- Nested onboarding scroll removed
- Settings navigation icons restored
- Chat controls decluttered and dropdown positioning fixed

### Fixed
- Faster startup by deferring Tailscale and log scan
- Improved browser warmup integration
- Local nextest CI timeout profile fix
- macOS app arm64 built in fast path
- Session history moved off WebSocket with capped payload size
- Combo select added for session header selectors
- SVG icons externalised and empty-chat centering restored

---

## v0.10.17 - 2026-03-05

### Fixed
- Added tmux to default sandbox packages

---

## v0.10.16 - 2026-03-05

### Fixed
- Unblocked dependabot and wasmtime 36 support
- Forwarded host honoring for proxy session cookies

---

## v0.10.15 - 2026-03-05

### Fixed
- Rustls CryptoProvider installed before channel startup

---

## v0.10.14 - 2026-03-05

### Fixed
- CLI-relative web assets in cargo-deb packaging

---

## v0.10.13 - 2026-03-04

### Fixed
- WASM assets staged for cargo-deb packaging

---

## v0.10.12 - 2026-03-04

### Added
- Release dry-run mode in CI
- Container_host for Docker-in-Docker connectivity
- iOS auto-discovery of server identity and emoji display
- Website migration into monorepo

### Security
- Multi-node support with device pairing, remote exec, and UI

---

## v0.10.11 - 2026-03-02

(Release candidate)

---

## v0.10.10 - 2026-03-02

### Fixed
- Swift bridge stabilization and stream tests

---

## v0.10.9 - 2026-03-02

### Fixed
- Tailwindcss CLI downloads hardened

---

## v0.10.8 - 2026-03-02

### Changed
- Updates now fetched from releases manifest instead of GitHub API

### Fixed
- Tailwind CSS build step added to release workflow and Dockerfile
- E2E chat-abort waits for session history render before DOM injection

---

## v0.10.7 - 2026-03-02

### Added
- GitHub runner parity packages and corepack in sandbox
- LM Studio as first-class provider
- Agent spawn presets enriched with identity, policies, and memory
- Web now shows running version in identity settings
- Agent identity emoji picker expanded (🐰 🐹 🦀 🦞 🦝 🦭 🧠 🧭)

### Fixed
- Shiki highlighter init failures in E2E tests
- Stop button sized properly with left spacing
- Error surfaced when LLM returns empty response
- StreamEvent::Error emitted on non-success finish_reason

### Security
- Settings UI now wired to Rust config backend
- Shared channel webhook middleware pipeline

---

## v0.10.6 - 2026-03-01

### Fixed
- Shiki syntax highlighter lazy-loaded to prevent page blocking
- Chat welcome card hidden when thinking starts
- Onboarding summary loading state keeps modal stable
- Voice provider rows use dedicated needs-key badge
- OpenAI Codex OAuth token preservation across refreshes

---

## v0.10.5 - 2026-03-01

### Fixed
- Shiki lazy-loading prevents blocking page mount

---

## v0.10.4 - 2026-03-01

### Added
- Shiki syntax highlighting for code blocks

---

## v0.10.3 - 2026-03-01

### Added
- Channel-aware heartbeat delivery
- Send_message agent tool for channels
- Tree-sitter code splitter in memory
- RRF search merge in memory

### Fixed
- Apple container keepalive made portable
- Metal detection combined at compile and runtime
- WebAuthn auto-detect with passkey refresh prompt

---

## v0.10.2 - 2026-02-28

### Fixed
- Release packaging installs cross-compilation targets on active nightly
- Docker release builds copy apps/courier to image context

---

## v0.10.1 - 2026-02-28

(Minor release)

---

## v0.10.0 - 2026-02-28

### Major Release: Rust Rewrite, Providers, Sandbox, Discord, Swift Bridge, GraphQL, Voice

### Added
- **Gemini first-class provider** with native tool calling, vision support, streaming, and model discovery
- **Podman sandbox backend** as first-class option with auto-detection
- **Trusted network mode** with domain filtering, HTTP CONNECT proxy, and network audit log
- **Real WASM sandbox** with Wasmtime, WASI, filesystem isolation, fuel metering, and built-in coreutils
- **Restricted-host sandbox** for lightweight env clearing and ulimit constraints
- **Docker security hardening** with --cap-drop, security-opt, tmpfs, and read-only root
- **Discord channel integration** with serenity Gateway API, DM/group messaging, allowlist/OTP, mentions, reply-to, ack reactions, slash commands
- **GraphQL API** at /graphql with queries, mutations, subscriptions, and GraphiQL playground
- **Vault encryption-at-rest** for environment variables with XChaCha20-Poly1305 AEAD
- **Internationalization (i18n)** with English and French locales
- **Swift bridge** (POC) with persistent session storage via FFI
- **Real-time session sync** between macOS app and web UI via SessionEventBus
- **Multi-agent personas** with per-agent workspaces and session binding
- **OpenClaw import** with selective category importing and incremental session sync
- **Microsoft Teams** channel integration with webhook ingress and OAuth
- **Voice features** with TTS/STT provider selection and OpenAI/Whisper support
- **chat.peek** RPC for real-time session state inspection
- **Active tool call tracking** with stop/abort functionality
- **Web UI internationalization** with language switching
- New crates: `moltis-chat`, `moltis-auth`, `moltis-tls`, `moltis-service-traits`, `moltis-providers`, `moltis-graphql`, `moltis-discord`, `moltis-msteams`, `moltis-openclaw-import`, `moltis-swift-bridge`

### Changed
- **Crate restructure** reducing gateway from ~42K to ~29K lines
- Provider wiring through dedicated `moltis-providers` crate
- Local LLM feature flags resolved via providers (`local-llm`, `local-llm-cuda`, `local-llm-metal`)
- Voice auto-selects first configured TTS/STT provider
- Provider selection favors subscription-backed providers (OpenAI Codex, GitHub Copilot)
- GraphQL schema built once at startup and reused
- Channel persistence scoped by channel type + account_id
- Chat/system prompt resolution now agent-aware with workspace file loading
- Memory tool operations scoped per-agent
- Sandbox package set expanded (golang-go, gogcli)
- Sandbox persistence strategies (/home/sandbox: off/session/shared)

### Fixed
- **OpenAI Codex OAuth in Docker** no longer overrides redirect_uri; OAuth callback port (1455) now reachable
- **Slow SQLite writes** eliminated via WAL journal_mode + synchronous=NORMAL
- Channel image delivery parses actual MIME type from data URIs
- Docker image installs Docker CLI from official Debian repository
- OpenAI TTS/Whisper STT correctly reuses credentials
- Voice provider parsing accepts openai-tts and google-tts aliases
- Onboarding/provider setup surfaces subscription OAuth providers when tokens present
- GraphQL WebSocket upgrade detection accepts clients without Connection header
- Provider errors with insufficient_quota surface as explicit billing failures
- Linux aarch64 builds skip jemalloc (16KB page kernel support)
- Gateway blocks reverse-proxy TLS mismatch; allows opt-in for HTTPS upstreams
- WebSocket same-origin checks accept proxy deployments with Host rewriting

---

## v0.9.10 - 2026-02-21

(Release candidate)

---

## v0.9.9 - 2026-02-21

(Release candidate)

---

## v0.9.8 - 2026-02-21

(Release candidate)

---

## v0.9.7 - 2026-02-20

(Release candidate)

---

## v0.9.6 - 2026-02-20

### Added
- Cron jobs can deliver agent output to Telegram channels via deliver/channel/to fields

### Fixed
- HTTP on HTTPS port now returns 301 redirect (not garbled TLS)
- SQLite metrics store uses WAL mode + synchronous=NORMAL (fixes 1-3s INSERT times)

---

## v0.9.5 - 2026-02-20

### Fixed
- jemalloc skipped on Windows

---

## v0.9.4 - 2026-02-20

(Release candidate)

---

## v0.9.3 - 2026-02-20

(Release candidate)

---

## v0.9.2 - 2026-02-20

### Added
- Event-driven heartbeat wake system with wakeMode field
- System events queue for exec completions and cron triggers
- Exec completion callback enqueues summaries to heartbeat

---

## v0.9.1 - 2026-02-19

### Added
- `lightweight` feature profile for memory-constrained devices (Raspberry Pi)

---

## v0.9.0 - 2026-02-17

### Added
- Settings > Cron job editor with per-job LLM model selection
- Cron executions now report token usage
- Memory compaction with configurable target size
- Memory indexing with SQLite FTS and vector embeddings
- Memory search RPC with ranked result retrieval

