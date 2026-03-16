# Moltis Documentation

Comprehensive technical documentation for **Moltis** — a Rust-native AI assistant you can self-host.

> **Latest release**: v0.10.18 (2026-03-09)
> **Source**: [github.com/moltis-org/moltis](https://github.com/moltis-org/moltis)
> **Official docs**: [docs.moltis.org](https://docs.moltis.org)

---

## Overview

Moltis is a single Rust binary that runs an AI agent loop with full sandboxing, multi-channel messaging, voice, memory, scheduling, MCP support, and a web UI. No Node.js. No npm. No runtime dependencies.

Key properties:
- **~196K LoC** across 46 modular crates, zero `unsafe` in core
- **~5K LoC** agent loop (`runner.rs` + `model.rs`) — fully auditable
- **3,100+ tests** with CI coverage reporting
- **Single binary** (~44 MB) for macOS, Linux, Docker
- **Sandbox-first**: Docker, Apple Container, WASM, or restricted-host
- **Built-in channels**: Telegram, Discord, Slack, WhatsApp, MS Teams

---

## Documentation Index

### Getting Started

| Document | Description |
|----------|-------------|
| [Installation](installation.md) | All install methods: curl, Homebrew, deb/rpm, Snap, Docker, source build, cloud deploy |
| [Deployment](deployment.md) | Fly.io, Railway, Render, Docker Compose, Linux service, GraphQL API, metrics |

### Architecture

| Document | Description |
|----------|-------------|
| [Architecture](architecture.md) | Full crate map (51 crates), agent loop, provider model, wire protocol |
| [Changelog](changelog.md) | Release history for v0.9.x and v0.10.x |

### Features

| Document | Description |
|----------|-------------|
| [Features](features.md) | Voice (15+ providers), browser automation, MCP, skills, hooks, cron, sandbox, nodes |
| [Memory](memory.md) | SQLite + FTS + vector memory, RAG, QMD backend, mem0 integration |
| [Tools](tools.md) | Tool registry, session tools, system prompt, agent presets, multi-node |
| [Channels](channels.md) | Telegram, Discord, Slack, WhatsApp, MS Teams — config, streaming, routing |
| [Sessions](sessions.md) | Session model, branching, state management, per-channel scoping |

### Security & Operations

| Document | Description |
|----------|-------------|
| [Security](security.md) | Auth (password/passkey/API keys), vault encryption, sandbox isolation, TLS, SSRF |
| [API](api.md) | GraphQL schema, REST gateway, WebSocket streaming, metrics & tracing |

---

## Quick Install

```bash
# macOS / Linux (recommended)
curl -fsSL https://www.moltis.org/install.sh | sh

# Homebrew
brew install moltis-org/tap/moltis

# Docker
docker run -d -p 13131:13131 -p 13132:13132 \
  -v moltis-config:/home/moltis/.config/moltis \
  -v moltis-data:/home/moltis/.moltis \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/moltis-org/moltis:latest
```

See [Installation](installation.md) for all platforms, cloud deployments, and build-from-source instructions.

---

## Crate Map (Summary)

| Crate | LoC | Role |
|-------|-----|------|
| `moltis` (cli) | 4.0K | Entry point, CLI commands |
| `moltis-agents` | 9.6K | Agent loop, streaming, prompt assembly |
| `moltis-providers` | 17.6K | LLM provider implementations |
| `moltis-gateway` | 36.1K | HTTP/WS server, RPC, auth |
| `moltis-chat` | 11.5K | Chat engine, agent orchestration |
| `moltis-tools` | 21.9K | Tool execution, sandbox |
| `moltis-config` | 9.8K | Config parsing, validation |
| `moltis-sessions` | 13.8K | Session storage, SQLite |
| `moltis-memory` | 8.3K | Memory backends (FTS, vector) |
| `moltis-voice` | 7.1K | STT/TTS pipeline (15+ providers) |

Full crate map with all 51 crates in [Architecture](architecture.md).

---

## Supported LLM Providers

| Provider | Models | Reasoning | Vision | OAuth |
|----------|--------|-----------|--------|-------|
| Anthropic | Claude Opus/Sonnet/Haiku | Yes | Yes | No |
| OpenAI | GPT-4.x, GPT-5.x, o-series | Yes | Yes | No |
| OpenAI Codex | Codex models | Yes | No | Yes |
| Google Gemini | Gemini 2.5/3.x | Yes | Yes | No |
| xAI | Grok 4.x | Yes | No | No |
| DeepSeek | V3, R1 | Yes | No | No |
| Mistral | All models | No | No | No |
| Groq | Fast inference models | No | No | No |
| Ollama | Any local model | Varies | Varies | No |
| LM Studio | Any GGUF model | Varies | Varies | No |
| GitHub Copilot | — | No | No | Yes |

Full provider details in [Architecture](architecture.md#provider-model).

---

## Channels

| Channel | Streaming | DM Policy | Group Policy |
|---------|-----------|-----------|--------------|
| Telegram | Partial/Full | pairing/allowlist | allowlist |
| Discord | Off/Partial | pairing | allowlist |
| Slack | Off (Socket mode) | pairing | allowlist |
| WhatsApp | Off | allowlist | allowlist |
| MS Teams | Off | pairing | — |

Full channel setup in [Channels](channels.md).

---

## Security Highlights

- **Zero `unsafe`** in core (workspace-wide deny)
- **XChaCha20-Poly1305** vault encryption with Argon2id key derivation
- **Three-tier auth**: password, WebAuthn passkey, scoped API keys
- **Multi-backend sandbox**: Apple Container, Docker, Podman, WASM
- **Network isolation**: trusted-domain allowlist + audit log
- **SSRF protection**: blocks private ranges in web_fetch
- **Rate limiting**: per-IP, per-endpoint throttling

Full details in [Security](security.md).

---

## Release Timeline

| Version | Date | Highlights |
|---------|------|------------|
| v0.10.18 | 2026-03-09 | Multi-node support, memory reporting, iOS GraphQL schema, reasoning effort |
| v0.10.12 | 2026-03-04 | Browser container_host (DinD), iOS server discovery |
| v0.10.0 | 2026-02-28 | Major 0.10 release |
| v0.9.10 | 2026-02-21 | Final 0.9 patch |

Full release history in [Changelog](changelog.md).

---

## License

MIT — see [LICENSE](https://github.com/moltis-org/moltis/blob/main/LICENSE.md) in the upstream repo.

---

*Documentation generated from source code review of Moltis v0.10.18 on 2026-03-16.*
