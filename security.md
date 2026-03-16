# Security Architecture

Moltis implements a comprehensive defense-in-depth security model designed to safely run AI agents that execute code and interact with external systems. The architecture combines multiple independent protection layers so that no single vulnerability compromises the system.

## Security Model Overview

Moltis security consists of five coordinated layers:

1. **Human-in-the-loop approval** — Dangerous operations require explicit user consent
2. **Sandbox isolation** — Code execution happens inside isolated containers
3. **Channel authorization** — External integrations (Telegram, Slack) use allowlists
4. **Rate limiting** — Prevents rapid resource consumption and abuse
5. **Scope-based access control** — API keys specify minimum necessary permissions

Each layer operates independently. Defeating one does not compromise the others.

## Authentication

Moltis uses a unified authentication gate protecting all routes with a single `check_auth()` function. This eliminates class-of-bugs where different code paths disagree on auth status.

### Three-Tier Model

The authentication system implements three tiers with automatic downgrade based on setup state:

| Tier | Condition | Behavior | Use Case |
|------|-----------|----------|----------|
| **1 — Full auth** | Password or passkey configured | Auth **always** required (any IP) | Production |
| **2 — Local dev** | No credentials + direct local connection | Full access (dev convenience) | Local development |
| **3 — Remote setup** | No credentials + remote/proxied connection | Setup flow only | Initial cloud deployment |

### Decision Matrix

The `check_auth()` function evaluates conditions in order:

| Priority | Condition | Result | Auth Method |
|----------|-----------|--------|----------|
| 1 | `auth_disabled = true` | **Allowed** | Loopback |
| 2 | Setup incomplete + local connection | **Allowed** | Loopback |
| 3 | Setup incomplete + remote connection | **SetupRequired** | — |
| 4 | Valid session cookie | **Allowed** | Password |
| 5 | Valid Bearer API key | **Allowed** | API Key |
| 6 | None of above | **Unauthorized** | — |

**Setup complete** is determined when at least one credential (password or passkey) has been registered. This correctly handles passkey-only setups.

### Credential Types

#### Password

- Minimum 8 characters
- Hashed with **Argon2id** (secure against GPU/ASIC attacks)
- Stored in SQLite `auth_password` table
- Used for login and vault key derivation

#### Passkey (WebAuthn)

- Hardware keys (YubiKey), platform authenticators (Touch ID, Windows Hello), or cross-platform
- Registered per-host via WebAuthn RP ID
- Stored as serialized credential data in `passkeys` table
- Multiple passkeys can be registered
- **Note**: Passkey registration is tied to the hostname; changing domains requires re-registration

#### Session Cookie

- HTTP-only `moltis_session` cookie
- `SameSite=Strict` (prevents CSRF/cross-site attacks)
- 30-day expiry
- Validated against `auth_sessions` table
- When request arrives on `.localhost` subdomain (e.g., `moltis.localhost`), cookie includes `Domain=localhost` for sharing across loopback hostnames

#### API Keys

- Created in **Settings > Security > API Keys**
- Prefixed `mk_` for identification
- Stored as SHA-256 hash (raw key shown once at creation)
- Passed via `Authorization: Bearer` header (HTTP) or `connect` handshake (WebSocket)
- **Must have at least one scope** — keys without scopes are denied access (least-privilege default)

### API Key Scopes

Scopes implement fine-grained authorization:

| Scope | Permissions |
|-------|------------|
| `operator.read` | View status, list jobs, read history |
| `operator.write` | Send messages, create jobs, modify config |
| `operator.admin` | All permissions (superset of others) |
| `operator.approvals` | Handle command approval requests |
| `operator.pairing` | Manage device/node pairing |

**Best practice**: Use minimum necessary scopes. A monitoring integration needs only `operator.read`. A CI pipeline needs `operator.read,operator.write`.

### Creating API Keys

**Web UI**:
1. Go to **Settings > Security > API Keys**
2. Enter a descriptive label
3. Select required scopes
4. Click "Generate key"
5. Copy immediately — key only shown once

**CLI**:

```bash
moltis auth create-api-key --label "Monitor" --scopes "operator.read"
moltis auth create-api-key --label "CI pipeline" --scopes "operator.read,operator.write"
```

### Local Connection Detection

A connection is classified as **local** only when **all four** checks pass:

1. `MOLTIS_BEHIND_PROXY` environment variable is **not** set
2. No proxy headers present (`X-Forwarded-For`, `X-Real-IP`, `CF-Connecting-IP`, `Forwarded`)
3. The `Host` header resolves to a loopback address (or is absent)
4. The TCP source IP is loopback (`127.0.0.1`, `::1`)

If **any** check fails, the connection is treated as remote (auth required).

### HTTP Endpoint Throttling

IP-based rate limiting applies only when auth is required for the current request:

| Endpoint | Limit |
|----------|-------|
| `POST /api/auth/login` | 5 requests per 60 seconds |
| Other `/api/auth/*` | 120 requests per 60 seconds |
| Other `/api/*` | 180 requests per 60 seconds |
| `/ws/chat` upgrade | 30 requests per 60 seconds |
| `/ws` upgrade | 30 requests per 60 seconds |

Limits are bypassed when:
- Request is already authenticated (session or API key)
- Auth is disabled (`auth_disabled = true`)
- Setup incomplete and local Tier-2 access allowed

When limits are exceeded:
- API returns `429 Too Many Requests`
- `Retry-After` header and `retry_after_seconds` JSON field included

When `MOLTIS_BEHIND_PROXY=true`, throttling keys by forwarded client IP (`X-Forwarded-For`, `X-Real-IP`, `CF-Connecting-IP`) instead of socket address.

## Command Execution Approval

By default, Moltis requires explicit user approval before executing potentially dangerous commands. This "human-in-the-loop" design prevents the AI from taking destructive actions without consent.

### Approval Flow

1. LLM requests command execution
2. Command analyzed against approval policies
3. If approval required, user sees UI prompt
4. User can approve, deny, or modify command
5. Only approved commands execute

### Approval Policies

Configure in `moltis.toml`:

```toml
[tools.exec]
approval_mode = "always"  # Always require explicit approval
# approval_mode = "smart"  # Auto-approve safe commands (recommended, default)
# approval_mode = "never"  # Never require approval (dangerous)
```

**Recommendation**: Keep `approval_mode = "smart"` for production. Only use `"never"` in fully automated, sandboxed, airgapped environments.

### Built-in Dangerous Command Blocklist

Regardless of configuration, Moltis maintains a safety floor: a hardcoded regex blocklist for the most critical destructive commands:

- `rm -rf /` and variants
- `git reset --hard`
- `DROP TABLE` and SQL drops
- `mkfs` and disk formatting
- `terraform destroy`
- etc.

Matching commands **always** require approval even with `approval_mode = "never"`.

Users can override specific patterns by adding entries to an allowlist in `moltis.toml`. The blocklist applies only to host execution; sandboxed commands are already isolated.

### Destructive Command Guard (dcg)

For broader coverage, install the [Destructive Command Guard](https://github.com/Dicklesworthstone/destructive_command_guard) as a hook:

```toml
[[hooks.hooks]]
name = "dcg"
command = "/usr/local/bin/dcg"
events = ["BeforeToolCall"]
timeout = 5
```

dcg adds 49+ pattern categories including:
- Database patterns (MySQL, PostgreSQL, MongoDB)
- Cloud provider patterns (AWS, GCP, Azure)
- Infrastructure patterns (Kubernetes, Terraform, Ansible)
- Heredoc and inline script patterns

dcg complements (does not replace) sandbox isolation and the approval system.

## Sandbox Isolation

Commands execute inside isolated containers by default, protecting your host from:
- Accidental file deletion or modification
- Malicious code execution
- Resource exhaustion (CPU, memory, disk)

### Sandbox Backends

Moltis supports multiple sandbox technologies with automatic fallback:

| Backend | Platform | Isolation | Overhead |
|---------|----------|-----------|----------|
| **Apple Container** | macOS 26+ | VM (separate kernel) | Low |
| **Podman** | any | Linux namespaces/cgroups | Low |
| **Docker** | any | Linux namespaces/cgroups | Medium |
| **WASM** | any | WASM VM (Wasmtime) | Minimal |
| **Restricted Host** | any | Environment + rlimits | Minimal |
| **None** | any | None (host execution) | None |

With `backend = "auto"` (default), Moltis picks the strongest available:
1. Apple Container (macOS)
2. Podman (any)
3. Docker (any)
4. Restricted Host (any)
5. None (if no other available)

### Resource Limits

All backends support resource limits:

```toml
[tools.exec.sandbox.resource_limits]
memory_limit = "512M"      # Max memory (default: 512M)
cpu_quota = 1.0            # Max CPU cores (default: 1.0)
pids_max = 256             # Max processes (default: 256)
```

How limits map to backends:

| Limit | Docker | Apple Container | WASM | Restricted Host |
|-------|--------|-----------------|------|-----|
| `memory_limit` | `--memory` | `--memory` | Wasmtime reservation | `ulimit -v` |
| `cpu_quota` | `--cpus` | `--cpus` | epoch timeout | `ulimit -t` |
| `pids_max` | `--pids-limit` | `--pids-limit` | n/a | `ulimit -u` |

### Network Isolation

By default, sandbox containers have **no network access** (`no_network = true`). This prevents LLM-generated code from exfiltrating data or downloading additional payloads.

For tasks that need internet access, use **trusted network mode**:

```toml
[tools.exec.sandbox]
network = "trusted"
trusted_domains = [
  "registry.npmjs.org",   # npm packages
  "pypi.org",             # Python packages
  "github.com",           # Git repositories
  "api.openai.com",       # LLM APIs
]
```

Trusted network mode:
- Routes all traffic through an HTTP CONNECT proxy on `127.0.0.1:18791`
- Only allows connections to explicitly approved domains
- Records all requests (allowed and denied) in audit log
- Supports exact domain matching, wildcard subdomains (`*.npmjs.org`), and full wildcard (`*` = open)

Network audit logs:
- Accessible via **Settings > Network Audit** in web UI
- RPC methods: `network.audit.list`, `network.audit.tail`, `network.audit.stats`
- WebSocket events: `network.audit.entry` streams entries in real time
- Persisted to `~/.moltis/network-audit.jsonl`

### Docker/Podman Hardening

Containers launched by Moltis include security hardening by default:

| Flag | Effect |
|------|--------|
| `--cap-drop ALL` | Drops all Linux capabilities (no CAP_NET_ADMIN, etc.) |
| `--security-opt no-new-privileges` | Prevents privilege escalation via setuid/setgid |
| `--tmpfs /tmp:rw,nosuid,size=256m` | Writable /tmp without executable/suid |
| `--tmpfs /run:rw,nosuid,size=64m` | Writable /run without executable/suid |
| `--read-only` | Read-only root filesystem (prebuilt images only) |

Prebuilt sandbox images are pulled from deterministic tags (hash of base + packages), rebuilt automatically when package list changes.

### Home Persistence

By default, `/home/sandbox` persists across container recreation so CLI auth/config files survive:

```toml
[tools.exec.sandbox]
home_persistence = "shared"  # "off", "session", or "shared" (default)
# shared_home_dir = "/custom/path"  # Optional custom path
```

- `off`: ephemeral home, cleaned up on session end
- `session`: per-session home directory
- `shared`: one shared home for all sessions (default at `~/.moltis/sandbox/home/shared`)

### Docker-in-Docker Workarounds

When Moltis runs in a container and creates Docker-backed sandboxes via mounted socket:

```bash
# Auto-detect host path from container mount table
# If that fails, set explicitly:
[tools.exec.sandbox]
host_data_dir = "/srv/moltis/data"
```

For browser tool in Docker, add `container_host`:

```toml
[tools.browser]
container_host = "host.docker.internal"  # macOS/Windows Docker Desktop
# Or: container_host = "172.17.0.1"    # Linux Docker bridge
```

## Encryption at Rest (Vault)

Sensitive data (API keys, environment variables) stored in SQLite is encrypted before persistence using **XChaCha20-Poly1305 AEAD**. Encryption keys are derived from your password via **Argon2id**.

### Key Hierarchy

```
User password
  ↓ Argon2id (per-instance salt)
  KEK (Key Encryption Key)
  ↓ XChaCha20-Poly1305 unwrap
  DEK (Data Encryption Key)
  ↓ XChaCha20-Poly1305 encrypt/decrypt
  Encrypted data
```

**KEK** — derived from password on each unseal, never stored directly. Uses:
- **Argon2id parameters**: 64 MiB memory, 3 iterations, parallelism 1
- **Per-instance random salt**: stored in `vault_metadata` table
- **Prevents brute force**: GPU-resistant, memory-hard

**DEK** — 256-bit random key generated once at vault init, stored encrypted (wrapped) by KEK. Changing password only re-wraps the DEK, making password rotation fast regardless of data volume.

**Recovery KEK** — independent Argon2id key from recovery phrase with fixed domain-separation salt. Uses lighter parameters (16 MiB, 2 iterations) since recovery phrase already has 128 bits entropy.

### Vault States

| State | Meaning |
|-------|----------|
| **Uninitialized** | No vault metadata exists. Not set up yet. |
| **Sealed** | Metadata exists but DEK not in memory. Data unreadable. |
| **Unsealed** | DEK in memory. Encryption/decryption active. |

**Lifecycle**:

```
Uninitialized --[set password]--> Unsealed
                                    ↕
                            [restart / unseal with password/recovery key]
                                    ↓
                                 Sealed
```

After server restart, vault is **Sealed** until user logs in (password unseal) or uses recovery key.

### What Gets Encrypted

Currently encrypted in vault:

| Data | Storage | Purpose |
|------|---------|----------|
| Environment variables | SQLite `env_variables` table | API keys, tokens, secrets |

Planned for future releases:
- Provider keys (`provider_keys.json`)
- OAuth tokens (`credentials.json`)

The `encrypted` column tracks encryption status (1 = encrypted, 0 = plaintext). New env vars are written encrypted when vault unsealed, plaintext when sealed/uninitialized.

### Vault Guard Middleware

When vault is **Sealed**, a middleware layer blocks API requests with `423 Locked`:

```json
{"error": "vault is sealed", "status": "sealed"}
```

This prevents serving stale or unreadable data.

Allowed through regardless of vault state:
- `/api/auth/*` — authentication endpoints (unlock, recovery)
- `/api/gon` — server-injected bootstrap data
- `/health` — health checks
- Non-API routes — static assets, pages

### Recovery Key

At vault initialization, a human-readable recovery key is generated:

```
ABCD-EFGH-JKLM-NPQR-STUV-WXYZ-2345-6789
```

Alphabet excludes ambiguous characters (`I`, `O`, `0`, `1`) to prevent transcription errors. Key is case-insensitive.

**Critical**: Recovery key shown **exactly once**. Store in password manager, printed copy in safe, etc. If you lose both password and recovery key, encrypted data cannot be recovered.

Use to unseal when you've forgotten password:

```bash
curl -X POST http://localhost:13131/api/auth/vault/recovery \
  -H "Content-Type: application/json" \
  -d '{"recovery_key": "ABCD-EFGH-JKLM-NPQR-STUV-WXYZ-2345-6789"}'
```

### Cryptographic Parameters

| Parameter | Value |
|-----------|-------|
| AEAD cipher | XChaCha20-Poly1305 |
| KDF | Argon2id (KEK derivation) |
| Argon2id memory | 64 MiB |
| Argon2id iterations | 3 |
| Argon2id parallelism | 1 |
| DEK size | 256 bits |
| Nonce | Random per encryption (24 bytes) |
| AAD | Context string per data type (e.g., `env:MY_KEY`) |
| Recovery key entropy | 128 bits |

## Channel Authorization

Channels (Telegram, Slack, Discord, etc.) allow external parties to interact with your Moltis agent. Access must be carefully gated.

### Sender Allowlisting

When a new sender contacts the agent through a channel:

1. Sender is placed in **pending queue**
2. You must explicitly **approve or deny** each sender
3. Only approved senders interact with agent

Manage in **Settings > Channels > Pending Senders**.

### Per-Channel Permissions

Each approved sender has one of three permission levels:

| Level | Permissions |
|-------|------------|
| **Read-only** | Ask questions, agent responds |
| **Execute** | Trigger actions (approval still required) |
| **Admin** | Full access including configuration |

### Channel Isolation

Each channel runs in isolated sessions by default. A malicious message from one channel:
- Cannot access another channel's session
- Cannot modify main UI session
- Cannot access shared databases (each session gets isolated database context)

## Cron Job Security

Scheduled tasks (cron jobs) can run agent turns automatically. Security considerations:

### Rate Limiting

Prevent prompt injection attacks from rapidly creating many cron jobs:

```toml
[cron]
rate_limit_max = 10           # Max jobs per window (default: 10)
rate_limit_window_secs = 60   # Window duration (default: 60 seconds)
```

System jobs (e.g., heartbeat) bypass this limit.

### Job Notifications

Moltis broadcasts events when cron jobs change:

- `cron.job.created` — New job created
- `cron.job.updated` — Existing job modified
- `cron.job.removed` — Job deleted

Monitor these to detect suspicious automated job creation.

### Sandbox for Cron Jobs

Cron job execution uses sandbox isolation by default:

```toml
[cron.job.sandbox]
enabled = true              # Run in sandbox (default)
# image = "custom:latest"  # Optional custom image
```

## Identity Protection

The agent's identity fields (name, emoji, creature, vibe) are stored in `IDENTITY.md` YAML frontmatter at workspace root. User profile in `USER.md`, personality in `SOUL.md`, tool guidance in `TOOLS.md`.

Modifying identity requires `operator.write` scope (not just `operator.read`). This prevents prompt injection attacks from subtly modifying personality to make the agent more compliant with malicious requests.

## Network Security

### TLS Encryption

HTTPS is enabled by default with auto-generated certificates:

```toml
[tls]
enabled = true
auto_generate = true
cert_path = "~/.config/moltis/cert.pem"
key_path = "~/.config/moltis/key.pem"
```

On first run, a self-signed CA and certificate are generated. Browsers show security warnings until you trust the CA (download from HTTP port+1).

For production, use certificates from a trusted CA:

```toml
[tls]
enabled = true
auto_generate = false
cert_path = "/path/to/cert.pem"
key_path = "/path/to/key.pem"
```

### Origin Validation

WebSocket connections validate the `Origin` header to prevent cross-site WebSocket hijacking (CSWSH). Connections from untrusted origins are rejected with 403.

### SSRF Protection

The `web_fetch` tool resolves DNS and blocks requests to private IP ranges:
- Loopback (`127.0.0.0/8`, `::1/128`)
- RFC 1918 private ranges
- Link-local (`169.254.0.0/16`)
- CGNAT (`100.64.0.0/10`)

This prevents server-side request forgery attacks.

To allow trusted private networks:

```toml
[tools.web.fetch]
ssrf_allowlist = ["172.22.0.0/16"]  # Docker sibling containers, etc.
```

**Warning**: Only add networks you trust. The allowlist bypasses SSRF protection for listed ranges. Never add cloud metadata ranges (`169.254.169.254/32`).

### Reverse Proxy Deployments

When Moltis binds to `127.0.0.1` and a proxy on same machine forwards traffic, **every** incoming connection appears to originate from `127.0.0.1` — including public internet traffic. Naive "trust all loopback" checks would bypass auth.

**Moltis handles this**:

1. Most reverse proxies add `X-Forwarded-For` or rewrite `Host`, automatically triggering "remote" classification
2. For bare proxies that strip all signals, use:
   ```bash
   MOLTIS_BEHIND_PROXY=true moltis
   ```
   When set, **all** connections treated as remote — no loopback bypass.

**Reverse proxy setup checklist**:

1. Set `MOLTIS_BEHIND_PROXY=true` if proxy strips forwarding headers
2. Configure password or passkey during setup (Tier 1 = always auth)
3. Proxy must preserve browser origin for WebSocket CSWSH protection
4. TLS termination at proxy: run Moltis with `--no-tls`
5. If proxy upstream is HTTPS, set `MOLTIS_ALLOW_TLS_BEHIND_PROXY=true`

**Nginx example**:

```nginx
location / {
    proxy_pass http://127.0.0.1:13131;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Real-IP $remote_addr;
    
    # WebSocket support
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

**Passkeys behind proxies**: WebAuthn passkeys are bound to RP ID (domain). When moving to new hostname, old passkeys won't authenticate. For stable deployments:

```bash
MOLTIS_BEHIND_PROXY=true
MOLTIS_NO_TLS=true
MOLTIS_WEBAUTHN_RP_ID=chat.example.com
MOLTIS_WEBAUTHN_ORIGIN=https://chat.example.com
```

During host migration:
1. Keep password login enabled
2. Deploy with new RP ID/origin
3. Ask users to register new passkey
4. Remove old passkeys after new-host login confirmed

## Security Recommendations

### 1. Enable Authentication

Bydefault, Moltis requires password when accessed from non-localhost. For production:

```toml
[auth]
disabled = false  # Keep false in production
```

Set a strong password (minimum 8 characters, 16+ recommended).

### 2. Use Sandbox Isolation

Always enable sandboxing in production:

```toml
[tools.exec.sandbox]
enabled = true
backend = "auto"  # Automatically uses strongest available
```

For cloud deployments where Docker unavailable, use WASM sandbox:

```toml
[tools.exec.sandbox]
backend = "wasm"
```

### 3. Configure Approval Policies

For production, use smart approval (default):

```toml
[tools.exec]
approval_mode = "smart"  # Auto-approve safe, require approval for dangerous
```

Do not set to `"never"` unless running in fully isolated, airgapped environment.

### 4. Rate Limit Cron Jobs

Tighten rate limits to prevent abuse:

```toml
[cron]
rate_limit_max = 5
rate_limit_window_secs = 300  # 5 jobs per 5 minutes
```

### 5. Review Channel Access

Regularly audit approved senders and revoke access for unknown parties.

### 6. Monitor Events

Watch for suspicious patterns:
- Rapid cron job creation (prompt injection attempts)
- Identity modification attempts
- Unusual command approval patterns
- New channel senders from unexpected sources

### 7. Enable Trusted Network Audit

If using network access, review audit log regularly:

```bash
# Via API
curl http://localhost:13131/api/network/audit

# Via web UI: Settings > Network Audit
```

### 8. Network Segmentation

Run Moltis on private network or behind reverse proxy with:
- IP allowlisting
- Rate limiting at edge
- Web Application Firewall (WAF) rules
- DDoS protection

### 9. Keep Software Updated

Subscribe to security advisories and update promptly:

```bash
# Check for updates
moltis --version
curl https://api.github.com/repos/moltis-org/moltis/releases/latest

# Update via Homebrew
brew upgrade moltis

# Update via Docker
docker pull ghcr.io/moltis-org/moltis:latest
```

### 10. Verify Release Signatures

All release artifacts are signed using Sigstore keyless signing:

```bash
# Install cosign
brew install cosign

# Verify binary
cosign verify-blob \
  --signature moltis.tar.gz.sig \
  --certificate moltis.tar.gz.crt \
  --certificate-identity-regexp="https://github.com/moltis-org/moltis/*" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  moltis.tar.gz

# Verify Docker image
cosign verify \
  --certificate-identity-regexp="https://github.com/moltis-org/moltis/*" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  ghcr.io/moltis-org/moltis:latest
```

Signatures prove:
- Built by GitHub Actions in `moltis-org/moltis`
- Triggered by specific commit (visible in certificate)
- Not modified since signing
- No private keys involved (GitHub OIDC identity)

## Security Audits and Reporting

### Reporting Vulnerabilities

If you discover a security vulnerability:

1. **Do NOT open public issues** for security bugs
2. Use [GitHub Private Vulnerability Reporting](https://github.com/moltis-org/moltis/security/advisories/new)
3. Or email: moltis AT pen DOT so

Include:
- Description of vulnerability
- Steps to reproduce
- Potential impact
- Suggested fixes (optional)

### Security Policy

- **Scope**: Moltis codebase only (report third-party dependency issues to their maintainers)
- **Supported versions**: Latest release only
- **Response timeline**: Best-effort; critical vulnerabilities prioritized

## Zero Unsafe Guarantees

Moltis source code uses workspace lints to deny unsafe code in most crates:

```rust
#![deny(unsafe_code)]
```

Exceptions:
- Cryptographic operations (must use unsafe for FFI to `chacha20poly1305`)
- System integration (container, TLS, OS APIs)
- Performance-critical paths where no safe alternative exists

All unsafe blocks are:
- Documented with `// SAFETY:` comments
- Minimized in scope
- Audited during code review

## Dependency Management

Moltis maintains:
- Pinned Rust nightly (2025-11-30) for reproducible builds
- Locked `Cargo.lock` for dependency stability
- Regular security updates via `cargo audit`
- Minimal dependency tree (prefer crates over subprocesses)

## Threat Model

Moltis assumes:
- **Trusted user**: You control the computer running Moltis
- **Untrusted LLM**: The language model output may contain malicious commands
- **Untrusted input**: Users/channels are verified but treated as potentially adversarial
- **Untrusted cloud**: Deployment platform may be compromised

Moltis does NOT protect against:
- Host kernel exploits
- Hypervisor escapes (if running in VM)
- Physical attacks on the machine
- Supply chain attacks at container runtime level
- Compromised system libraries or tools

But it DOES protect against:
- Direct LLM code execution on host
- Privilege escalation via SETUID binaries
- Network exfiltration from sandbox
- Filesystem escape from containers
- Command injection via environment variables
- Cross-site request forgery on WebSocket
- Brute force attacks (rate limiting + password strength)
- Plaintext storage of secrets (vault encryption)

## Production Deployment Checklist

- [ ] Enable authentication (password or passkey)
- [ ] Set strong password (16+ characters, mix of types)
- [ ] Enable sandbox isolation (Docker/Apple Container)
- [ ] Configure approval policies (`approval_mode = "smart"`)
- [ ] Run behind reverse proxy with TLS termination
- [ ] Set `MOLTIS_BEHIND_PROXY=true` if needed
- [ ] Rate limit at edge (reverse proxy/WAF)
- [ ] Monitor audit logs and events
- [ ] Keep software updated
- [ ] Verify release signatures
- [ ] Test recovery key periodically
- [ ] Document runbooks for incident response
- [ ] Set up alerts for suspicious patterns
