# Messaging Channels and Integrations

Moltis connects to messaging platforms through **channels**. Each channel type has a distinct inbound mode, determining how it receives messages, and a set of capabilities that control what features are available. This comprehensive guide covers all supported channels, their configuration, streaming modes, and advanced features.

## Overview

A **channel** in Moltis represents a configured connection to a messaging platform (Telegram, Discord, Slack, WhatsApp, or Microsoft Teams). Channels are the primary integration point where end users interact with AI agents. Multiple agents can be bound to different channels, groups, or individual peers, creating a flexible routing system where different conversations are handled by different AI personalities or specialized agents.

## Supported Channels

Moltis supports five primary messaging platforms:

| Channel | Inbound Mode | Public URL Required | Key Capabilities |
|---------|-------------|--------------------|--------------------||
| Telegram | Polling | No | Streaming, voice ingest, reactions, OTP, location |
| Discord | Gateway (WebSocket) | No | Streaming, interactive messages, threads, reactions |
| Microsoft Teams | Webhook | Yes | Streaming, interactive messages, threads |
| WhatsApp | Gateway (WebSocket) | No | Streaming, voice ingest, OTP, pairing, location |
| Slack | Socket Mode | No | Streaming, interactive messages, threads, reactions |

## Inbound Modes Explained

### Polling

The bot periodically fetches new messages from the platform API. No public URL or open port is needed. Used by Telegram.

- **Advantage**: Works behind NAT, no firewall configuration needed
- **Drawback**: Messages have latency (30-60 second polling intervals typical)
- **Implementation**: Telegram bot API's `getUpdates` endpoint

### Gateway / WebSocket

The bot opens a persistent outbound WebSocket connection to the platform and receives events in real time. No public URL needed. Used by Discord and WhatsApp.

- **Advantage**: Real-time message delivery, minimal latency
- **Drawback**: Requires stable outbound connection, reconnection logic needed
- **Implementation**: Discord Gateway API, WhatsApp Linked Devices protocol

### Socket Mode

Similar to a gateway connection, but uses the platform's Socket Mode protocol. No public URL needed. Used by Slack.

- **Advantage**: Real-time, no webhook infrastructure needed
- **Drawback**: Slack-specific implementation
- **Implementation**: Slack Socket Mode API with `xapp-` token

### Webhook

The platform sends HTTP POST requests to a publicly reachable endpoint on your server. You must configure the messaging endpoint URL in the platform's settings. Used by Microsoft Teams.

- **Advantage**: Stateless, platform-driven delivery
- **Drawback**: Requires public URL, TLS certificate, proper HMAC signature validation
- **Implementation**: Microsoft Bot Framework activity schema

## Capabilities Reference

| Capability | Description |
|-----------|-------------||
| `supports_outbound` | Can send messages to users |
| `supports_streaming` | Can stream partial responses (typing/editing) |
| `supports_interactive` | Can send interactive components (buttons, menus) |
| `supports_threads` | Can reply in threads |
| `supports_voice_ingest` | Can receive and transcribe voice messages |
| `supports_pairing` | Requires device pairing (QR code) |
| `supports_otp` | Supports OTP-based sender approval |
| `supports_reactions` | Can add/remove emoji reactions |
| `supports_location` | Can receive and process location data |

## Global Access Control Model

All channels share the same unified access control system with three key settings:

### DM Policy

Controls who can send direct messages to the bot.

| Value | Behavior |
|-------|----------|
| `"allowlist"` | Only users listed in `allowlist` can DM (**default for all channels except WhatsApp**) |
| `"open"` | Anyone can DM the bot |
| `"disabled"` | DMs are silently ignored |

**Important**: When `dm_policy = "allowlist"` with an empty `allowlist`, **all DMs are blocked**. This is a security feature — removing all entries from an allowlist never silently switches to open access. Add user IDs/usernames to `allowlist` or set `dm_policy = "open"`.

### Group Policy

Controls who can interact with the bot in group chats / channels / guilds.

| Value | Behavior |
|-------|----------|
| `"open"` | Bot responds in all groups (default) |
| `"allowlist"` | Only groups on the allowlist are allowed |
| `"disabled"` | Group messages are silently ignored |

The group allowlist field name varies by channel:
- `group_allowlist` (Telegram, WhatsApp, MS Teams)
- `guild_allowlist` (Discord)
- `channel_allowlist` (Slack)

### Mention Mode

Controls when the bot responds in groups (does not apply to DMs).

| Value | Behavior |
|-------|----------|
| `"mention"` | Bot only responds when @mentioned (default) |
| `"always"` | Bot responds to every message |
| `"none"` | Bot never responds in groups (DM-only) |

### Allowlist Matching

All allowlist fields across all channels share the same matching behavior:

- **Values are strings** — even for numeric IDs, use `"123456789"` not `123456789`
- **Case-insensitive** — `"Alice"` matches `"alice"`
- **Glob wildcards** — `"admin_*"`, `"*@example.com"`, `"user_*_vip"`
- **Multiple identifiers** — both the user's numeric ID and username are checked (where applicable)

### OTP Self-Approval

Channels that support OTP (Telegram, Discord, WhatsApp) allow non-allowlisted users to self-approve by entering a 6-digit code. The code appears in the web UI under **Channels > Senders**.

| Field | Default | Description |
|-------|---------|-------------||
| `otp_self_approval` | `true` | Enable OTP challenges for non-allowlisted DM users |
| `otp_cooldown_secs` | `300` | Lockout duration after 3 failed attempts |

## Channel Routing and Agent Binding

When a message arrives from a channel, Moltis routes it to an agent using a precedence-based cascade:

1. **Peer binding** — exact peer ID match (e.g., a specific user)
2. **Guild binding** (Discord) / **Team binding** (Slack) — by server/team ID
3. **Account binding** — channel + account ID match
4. **Channel binding** — channel + wildcard account
5. **Default agent** — agents.defaults.id

This allows different agents to handle different contexts. For example:
- A bot could have a "strict" agent for public guilds and a "friendly" agent for DMs
- Multiple Telegram bots under one Moltis instance, each with its own agent
- WhatsApp groups handled by a different agent than personal chats

Agent ID and agent provider can be overridden per-channel or per-peer.

## Proactive Outbound Messaging

Agents are not limited to replying in the current chat. Moltis supports three main outbound patterns:

### Direct Message Tool

The `send_message` tool allows agents to send proactive messages:

```json
{
  "account_id": "my-telegram-bot",
  "to": "123456789",
  "text": "Deployment finished successfully."
}
```

- `account_id` is the configured channel account name from `moltis.toml`
- `to` is the destination chat, peer, or room identifier for that platform

### Cron Job Delivery

Background jobs that should post their final output to a channel:

```json
{
  "account_id": "my-slack-bot",
  "to": "C0123456789",
  "text": "Nightly backup completed. Stored 2.4 GB."
}
```

### Heartbeat Delivery

Periodic heartbeat acknowledgements sent to a chosen chat for monitoring and alerting.

## Session Scoping Per Channel

Sessions are scoped per **channel + peer** combination. When a user messages a bot from Telegram, they get a separate session history than if they message the same agent via Discord. This allows:

- Parallel conversations across platforms
- Per-channel context and history isolation
- Channel-specific configuration (model overrides, streaming settings)

## Streaming Behavior

Moltis supports multiple streaming modes, configurable per channel:

### Edit-in-Place (Default)

The bot sends an initial message after reaching a minimum character threshold, then edits it in place as tokens arrive. Useful for:
- **Telegram**: Avoids spam, shows progress
- **Discord**: Respects 2,000 character limit with smart chunking
- **Slack**: Available with `edit_throttle_ms` to avoid rate limits

**Configuration**:
```toml
stream_mode = "edit_in_place"
stream_min_initial_chars = 30  # Telegram default
edit_throttle_ms = 300         # Telegram default
edit_throttle_ms = 500         # Slack default
```

### Native Streaming

Uses the platform's native streaming API (e.g., Slack's `chat.startStream`):

```toml
stream_mode = "native"  # Slack only
```

### Off

Disables streaming — sends the full response as a single message:

```toml
stream_mode = "off"
```

## Telegram Integration

Moltis connects to Telegram using the Bot API with long polling.

### Prerequisites

1. Open Telegram and message [@BotFather](https://t.me/BotFather)
2. Send `/newbot` and follow the prompts
3. Copy the bot token (e.g. `123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`)

### Configuration

```toml
[channels.telegram.my-bot]
token = "123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11"
```

### Full Configuration Fields

| Field | Required | Default | Description |
|-------|----------|---------|-------------||
| `token` | **yes** | — | Bot token from @BotFather |
| `dm_policy` | no | `"allowlist"` | Who can DM the bot |
| `group_policy` | no | `"open"` | Who can talk in groups |
| `mention_mode` | no | `"mention"` | When bot responds in groups |
| `allowlist` | no | `[]` | User IDs/usernames allowed to DM |
| `group_allowlist` | no | `[]` | Group/chat IDs allowed |
| `model` | no | — | Override default model for this channel |
| `model_provider` | no | — | Provider for overridden model |
| `reply_to_message` | no | `false` | Send responses as Telegram replies |
| `otp_self_approval` | no | `true` | Enable OTP self-approval |
| `otp_cooldown_secs` | no | `300` | Cooldown after 3 failed OTP attempts |
| `stream_mode` | no | `"edit_in_place"` | Streaming mode: `"edit_in_place"` or `"off"` |
| `edit_throttle_ms` | no | `300` | Min milliseconds between streaming edits |
| `stream_notify_on_complete` | no | `false` | Send completion notification after streaming |
| `stream_min_initial_chars` | no | `30` | Min characters before sending first streamed message |

### Per-User and Per-Channel Model Overrides

```toml
[channels.telegram.my-bot]
token = "..."
model = "claude-sonnet-4-20250514"
model_provider = "anthropic"

[channels.telegram.my-bot.channel_overrides."-1001234567890"]
model = "gpt-4o"
model_provider = "openai"

[channels.telegram.my-bot.user_overrides."123456789"]
model = "claude-opus-4-20250514"
model_provider = "anthropic"
```

User overrides take priority over channel overrides, which take priority over the account default.

### OTP Self-Approval Flow

When `dm_policy = "allowlist"` and `otp_self_approval = true` (the default):

1. Unknown user sends a DM to the bot
2. Bot responds with a challenge prompt (the 6-digit code is **not** shown to the user)
3. The code appears in the Moltis web UI under **Channels > Senders**
4. Bot owner shares the code with the user out-of-band
5. User replies with the 6-digit code
6. On success, the user is automatically added to the allowlist

After 3 failed attempts, the user is locked out for `otp_cooldown_secs` seconds (default: 300). Codes expire after 5 minutes.

## Discord Integration

Moltis connects to Discord using the Gateway API via persistent WebSocket.

### Prerequisites

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Click **New Application** and give it a name
3. Navigate to **Bot** in the left sidebar
4. Click **Reset Token** and copy the bot token
5. Enable **Message Content Intent** under Privileged Gateway Intents
6. Navigate to **OAuth2 → URL Generator**
   - Scopes: `bot`
   - Permissions: `Send Messages`, `Attach Files`, `Read Message History`, `Add Reactions`
7. Copy generated URL and invite the bot to your server

### Configuration

```toml
[channels.discord.my-bot]
token = "MTIzNDU2Nzg5.example.bot-token"
```

### Full Configuration Fields

| Field | Required | Default | Description |
|-------|----------|---------|-------------||
| `token` | **yes** | — | Discord bot token |
| `dm_policy` | no | `"allowlist"` | Who can DM the bot |
| `group_policy` | no | `"open"` | Who can talk in guild channels |
| `mention_mode` | no | `"mention"` | When bot responds in guilds |
| `allowlist` | no | `[]` | Discord usernames allowed to DM |
| `guild_allowlist` | no | `[]` | Guild (server) IDs allowed |
| `model` | no | — | Override default model |
| `model_provider` | no | — | Provider for overridden model |
| `reply_to_message` | no | `false` | Send responses as Discord replies |
| `ack_reaction` | no | — | Emoji reaction added while processing (e.g. `"👀"`) |
| `activity` | no | — | Bot activity status text |
| `activity_type` | no | `"custom"` | Activity type: `"playing"`, `"listening"`, `"watching"`, `"competing"` |
| `status` | no | `"online"` | Bot status: `"online"`, `"idle"`, `"dnd"`, `"invisible"` |
| `otp_self_approval` | no | `true` | Enable OTP self-approval |
| `otp_cooldown_secs` | no | `300` | Cooldown after failed attempts |

### Slash Commands

The bot automatically registers native Discord slash commands:

| Command | Description |
|---------|-------------||
| `/new` | Start a new chat session |
| `/clear` | Clear the current session history |
| `/compact` | Summarize the current session |
| `/context` | Show session info (model, tokens, plugins) |
| `/model` | List or switch the AI model |
| `/sessions` | List or switch chat sessions |
| `/agent` | List or switch agents |
| `/help` | Show available commands |

Responses are ephemeral — only visible to the user who invoked the command.

### Message Handling

**Inbound Messages**: Bot's own messages ignored → guild allowlist checked → DM/group policy evaluated → mention mode checked → bot mention prefix stripped → message dispatched.

**Outbound Messages**: Discord enforces a **2,000-character limit** per message. Moltis automatically splits long responses into multiple messages, preferring to break at newline boundaries and avoiding splits inside fenced code blocks.

### Reply-to-Message

Set `reply_to_message = true` to have responses sent as Discord replies (threaded to the user's original message). The first chunk carries the reply reference; follow-up chunks are regular messages.

### Ack Reactions

Set `ack_reaction = "👀"` (or any Unicode emoji) to have the bot react to the user's message when processing starts. The reaction is removed once the response is complete.

## Microsoft Teams Integration

Moltis connects to Microsoft Teams via webhook (Bot Framework).

### Prerequisites

1. Register a bot app at [Azure Bot Service](https://portal.azure.com)
2. Create a bot registration and get:
   - **App ID** (client ID)
   - **App Password** (client secret)
3. Set **Messaging Endpoint** to: `https://your-moltis-domain.com/api/channels/msteams/<account_id>/webhook`
4. In Teams app, add the bot to teams/chats

### Configuration

```toml
[channels.msteams.my-bot]
app_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
app_password = "..."
```

### Full Configuration Fields

| Field | Required | Default | Description |
|-------|----------|---------|-------------||
| `app_id` | **yes** | — | Microsoft App ID |
| `app_password` | **yes** | — | Microsoft App Password |
| `oauth_tenant` | no | `"botframework.com"` | OAuth tenant for token issuance |
| `oauth_scope` | no | `"https://api.botframework.com/.default"` | OAuth scope |
| `dm_policy` | no | `"allowlist"` | Who can DM the bot |
| `group_policy` | no | `"open"` | Who can talk in groups |
| `mention_mode` | no | `"mention"` | When bot responds in groups |
| `allowlist` | no | `[]` | AAD object IDs or channel user IDs |
| `group_allowlist` | no | `[]` | Group/team IDs |
| `webhook_secret` | no | — | Optional shared secret for webhook verification |
| `model` | no | — | Override default model |
| `model_provider` | no | — | Provider for overridden model |

### Webhook Verification

Microsoft Teams sends POST requests signed with a Bearer token. Moltis validates:
1. HMAC signature (if `webhook_secret` is configured)
2. Token issuance time (must be recent)
3. Token signature against Microsoft's public key

### Message Handling

Teams messages include rich metadata (user ID, team ID, channel ID). Moltis uses this for:
- Access control (allowlist matching)
- Session routing (team-scoped sessions)
- Reply context (threaded responses)

## Slack Integration

Moltis connects to Slack via **Socket Mode** (default) or Events API (webhook).

### Prerequisites

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and click **Create New App**
2. Choose **From scratch**, name the app, select your workspace
3. Navigate to **OAuth & Permissions** and add Bot Token Scopes:
   - `app_mentions:read` — read @mentions
   - `chat:write` — send messages
   - `im:history` — read DM history
   - `im:read` — view DM metadata
   - `channels:history` — read channel messages (for `mention_mode = "always"`)
4. Click **Install to Workspace** and copy the **Bot User OAuth Token** (`xoxb-...`)
5. For Socket Mode:
   - Go to **Socket Mode** and enable it
   - Generate an **App-Level Token** (`xapp-...`) with `connections:write` scope
6. For Events API:
   - Go to **Event Subscriptions** and enable it
   - Set Request URL and copy the **Signing Secret**
   - Subscribe to bot events: `app_mention`, `message.im`

### Configuration

```toml
[channels.slack.my-bot]
bot_token = "xoxb-your-bot-token"
app_token = "xapp-your-app-token"
connection_mode = "socket_mode"
```

### Full Configuration Fields

| Field | Required | Default | Description |
|-------|----------|---------|-------------||
| `bot_token` | **yes** | — | Bot user OAuth token (`xoxb-...`) |
| `app_token` | **yes**\* | — | App-level token for Socket Mode (`xapp-...`) |
| `connection_mode` | no | `"socket_mode"` | `"socket_mode"` or `"events_api"` |
| `signing_secret` | no\* | — | Signing secret for Events API (required for `events_api`) |
| `dm_policy` | no | `"allowlist"` | Who can DM the bot |
| `group_policy` | no | `"open"` | Who can talk in channels |
| `mention_mode` | no | `"mention"` | When bot responds in channels |
| `allowlist` | no | `[]` | Slack user IDs allowed to DM |
| `channel_allowlist` | no | `[]` | Slack channel IDs allowed |
| `model` | no | — | Override default model |
| `model_provider` | no | — | Provider for overridden model |
| `stream_mode` | no | `"edit_in_place"` | `"edit_in_place"`, `"native"`, or `"off"` |
| `edit_throttle_ms` | no | `500` | Min milliseconds between streaming edits |
| `thread_replies` | no | `true` | Reply in threads |

### Streaming Modes

| Mode | Behavior |
|------|----------|
| `"edit_in_place"` | Sends a placeholder and edits it as tokens arrive (default) |
| `"native"` | Uses Slack's native streaming API (`chat.startStream`/`chat.appendStream`/`chat.stopStream`) |
| `"off"` | No streaming — sends full response as single message |

### Thread Replies

By default (`thread_replies = true`), the bot replies in a thread attached to the user's message. Set `thread_replies = false` to reply directly in the channel.

## WhatsApp Integration

Moltis supports WhatsApp using the Linked Devices protocol (QR code pairing).

### How It Works

1. Moltis registers as a **linked device** on your WhatsApp account
2. Messages sent to your WhatsApp number arrive at both your phone and Moltis
3. Moltis processes inbound messages through the configured LLM
4. The LLM reply is sent back through your WhatsApp account

### Account Types

**Dedicated number (recommended)**: Use a separate phone with its own WhatsApp account. All messages go to the bot. Clean separation, no accidental replies to personal contacts.

**Personal number (self-chat)**: Use your own WhatsApp account and message yourself. Moltis detects self-chat and prevents reply loops. Note that Moltis sees all incoming messages — whether it responds is governed by access control.

### Quick Start (Web UI)

1. Start Moltis: `moltis serve`
2. Open web UI → **Settings > Channels**
3. Click **+ Add Channel** > **WhatsApp**
4. Enter **Account ID**, choose **DM Policy**, select optional **Model**
5. Click **Start Pairing** — QR code appears
6. On phone: **WhatsApp > Settings > Linked Devices > Link a Device**
7. Scan the QR code
8. Wait for "Connected" confirmation

That's it — messages to your WhatsApp are now processed by Moltis.

### Configuration

```toml
[channels.whatsapp."my-whatsapp"]
dm_policy = "open"
model = "anthropic/claude-sonnet-4-20250514"
model_provider = "anthropic"
```

After pairing, the config is updated with:

```toml
[channels.whatsapp."my-whatsapp"]
paired = true
display_name = "John's iPhone"
phone_number = "+15551234567"
dm_policy = "open"
model = "anthropic/claude-sonnet-4-20250514"
model_provider = "anthropic"
```

### Full Configuration Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------||
| `paired` | bool | `false` | Whether pairing is complete (auto-set) |
| `display_name` | string | — | Phone name after pairing (auto-populated) |
| `phone_number` | string | — | Phone number after pairing (auto-populated) |
| `store_path` | string | — | Custom path to sled store (defaults to `~/.moltis/whatsapp/<account_id>/`) |
| `model` | string | — | Default LLM model for this account |
| `model_provider` | string | — | Provider name for the model |
| `dm_policy` | string | `"open"` | `"open"`, `"allowlist"`, or `"disabled"` |
| `group_policy` | string | `"open"` | `"open"`, `"allowlist"`, or `"disabled"` |
| `allowlist` | array | `[]` | Users allowed to DM (usernames or phone numbers) |
| `group_allowlist` | array | `[]` | Group JIDs allowed for bot responses |
| `otp_self_approval` | bool | `true` | Allow non-allowlisted users to self-approve via OTP |
| `otp_cooldown_secs` | int | `300` | Cooldown after 3 failed OTP attempts |

### Access Control

**Default is Open**: The default `dm_policy` is `"open"`, meaning **everyone** who messages your WhatsApp gets a bot response. If you're using your personal number, change this to `"disabled"` or `"allowlist"` before pairing.

**Self-Chat Always Works**: Messages you send to yourself bypass access control entirely.

**Safe Personal Configuration**:

```toml
[channels.whatsapp."personal"]
dm_policy = "disabled"    # Ignore all DMs
group_policy = "disabled" # Ignore all groups
```

With this, the bot only responds when you message yourself.

### Session Persistence

WhatsApp encryption keys and session state are stored in a sled database at `~/.moltis/whatsapp/<account_id>/`:

- **No re-pairing after restart** — sessions survive restarts and upgrades
- **One store per account** — multiple accounts are isolated
- **Custom path** — set `store_path` for Docker volumes or shared storage

### Self-Chat Loop Prevention

When the bot replies to your self-chat, WhatsApp delivers it back as an incoming message (since it's your own chat). Moltis prevents infinite loops with two mechanisms:

1. **Message ID tracking**: Every bot-sent message is recorded. Incoming messages with matching IDs are skipped.
2. **Invisible watermark**: An invisible Unicode sequence is appended to bot messages. If incoming text contains it, the message is recognized as a bot echo.

Both are automatic — no configuration needed.

### Media Handling

| Message Type | Handling |
|--------------|----------|
| **Text** | Dispatched directly to LLM |
| **Image** | Downloaded, optimized for LLM consumption, sent as attachment |
| **Voice** | Downloaded and transcribed via STT (if configured) |
| **Audio** | Same as voice |
| **Video** | Thumbnail extracted and sent as image with caption |
| **Document** | Caption and metadata dispatched as text |
| **Location** | Resolves pending location tool requests or dispatches coordinates |

## Session Management and Scoping

### Session Creation

When a message arrives from a channel:

1. **Channel + Peer identified** — e.g., `telegram:my-bot` + user ID `123456789`
2. **Session key computed** — unique per (agent, channel, peer)
3. **Session created if not exists** — stored in SQLite
4. **Message added to session** — appended to JSONL file

### Session Metadata

Each session stores:
- **Key** — unique identifier
- **Agent ID** — which agent handles this session
- **Model overrides** — per-session LLM choice
- **Created/Updated timestamps** — for sorting and retention
- **Message count** — for UI display
- **Parent session** (for forks) — links to branched-from session
- **Fork point** — message index where fork occurred
- **Channel binding** — which channel this session belongs to
- **Project assignment** — optional project context

### Session Branching (Forking)

Session branching lets you create an independent copy at any point:

```json
{
  "at_message": 5,
  "label": "explore-alternative"
}
```

- **`at_message`** — message index to fork at (messages 0..N are copied)
- **`label`** — optional human-readable label

Inherited on fork:
- Messages (up to fork point)
- Model selection
- Project assignment
- MCP disabled flag

NOT inherited:
- Worktree branch
- Sandbox settings
- Channel binding

Forked sessions appear indented in the sidebar with a branch icon. Parent-child relationships are stored in the database and drive tree rendering.

## Message Flow

When a message arrives:

1. **Channel receives** inbound event (from polling, gateway, webhook, etc.)
2. **Access control** checked (allowlist, DM policy, group policy, mention mode)
3. **Agent route** resolved (peer → guild → account → channel → default)
4. **Session identified/created** — (agent, channel, peer)
5. **Message dispatched** to chat engine → LLM processes
6. **Response streamed** back to channel (edit-in-place, native, or atomic)
7. **Outbound** sent via channel's ChannelOutbound trait impl

## Proactive Messaging

Agents can send messages outside of request-reply cycles:

### Via `send_message` Tool

```json
{
  "account_id": "my-telegram-bot",
  "to": "123456789",
  "text": "Status update: Deployment complete."
}
```

### Via Cron Jobs

Background jobs with final output sent to a channel.

### Via Heartbeats

Periodic status messages for monitoring.

## Configuration Template

```toml
[channels]
offered = ["telegram", "discord", "slack", "whatsapp"]

[channels.telegram.my-telegram]
token = "123456:ABC-DEF..."
dm_policy = "allowlist"
allowlist = ["123456789", "alice_username"]
stream_mode = "edit_in_place"

[channels.discord.my-discord]
token = "MTIzNDU2Nzg5.example..."
dm_policy = "allowlist"
allowlist = ["alice", "bob"]
ack_reaction = "👀"
status = "online"

[channels.slack.my-slack]
bot_token = "xoxb-..."
app_token = "xapp-..."
connection_mode = "socket_mode"
stream_mode = "native"
thread_replies = true

[channels.whatsapp.my-wa]
dm_policy = "allowlist"
allowlist = ["alice", "bob"]
group_policy = "disabled"

[channels.msteams.my-teams]
app_id = "..."
app_password = "..."
dm_policy = "allowlist"
allowlist = ["user@company.com"]
```

## Troubleshooting

### Common Issues

**Bot doesn't respond**
- Verify credentials (token, app ID, etc.)
- Check access control: is the user/group in allowlist?
- If `dm_policy = "allowlist"` with empty allowlist, all DMs blocked
- Enable debug logging: `RUST_LOG=moltis_<channel>=debug`

**Gateway connection failed**
- Check network (outbound WebSocket must be allowed)
- Verify token is still valid (regenerate if needed)
- For Teams: confirm webhook URL is public and accessible

**Streaming not working**
- Verify `stream_mode != "off"`
- For Discord: check 2,000 char limit handling
- For Slack: verify native streaming API availability

**OTP not working**
- Ensure `otp_self_approval = true`
- Check web UI **Channels > Senders** for code
- Verify `otp_cooldown_secs` (default 300 = 5 min)

**WhatsApp not pairing**
- QR code refreshes every 20 seconds
- Ensure sled store directory is writable
- Check terminal output for errors

## Security Considerations

- **Secrets**: All tokens and passwords stored with `secrecy::Secret`, never logged
- **Webhook verification**: Microsoft Teams and Events API validate signatures
- **Access control**: Multiple layers (allowlist, DM policy, group policy, mention mode)
- **Message logs**: All messages logged with `message_log` table for audits
- **OTP**: 6-digit codes expire after 5 minutes, lockout after 3 failures

## Performance Tuning

- **Polling interval** (Telegram): Longer intervals reduce load but increase latency
- **Streaming throttle** (Telegram, Slack): Higher `edit_throttle_ms` reduces API calls
- **Edit-in-place threshold** (Telegram): Higher `stream_min_initial_chars` reduces early sends
- **Thread replies** (Slack): Disable if not needed to reduce API overhead

## Future Enhancements

- Signal/Messenger private messaging
- Matrix/Element integration
- SMS via Twilio
- Email with IMAP/SMTP
- Custom webhook channels
