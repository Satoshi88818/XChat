
# XChat — Secure End-to-End Encrypted Messenger over X (Twitter)

**XChat** is a command-line secure messaging application that uses the X platform (formerly Twitter) as its transport layer for **end-to-end encrypted** communication.

It implements modern cryptographic protocols including:

- **X3DH** (Extended Triple Diffie-Hellman) for secure initial key agreement
- **Double Ratchet** algorithm (inspired by Signal) for forward secrecy and post-compromise security
- **Ephemeral key rotation** every 5 minutes
- **AES-256-GCM** authenticated encryption
- **Ed25519** signatures for key authenticity

Messages are sent **preferentially via Direct Messages (DMs)** when permissions allow, falling back to public tweets (with automatic deletion after 5 minutes) otherwise.

## Features

- End-to-end encryption with forward secrecy
- X3DH key agreement using long-term + one-time prekeys
- Double Ratchet with DH ratchet every 10 messages
- Ephemeral keys rotated every 5 minutes and signed with Ed25519
- Long-term keys published in your X bio
- DM-first transport with public tweet fallback + auto-delete
- OAuth 2.0 PKCE login flow with refresh token persistence
- Secure credential storage using system keyring
- Terminal User Interface (TUI) built with Ratatui & Crossterm
- Background polling every 30 seconds
- Per-contact ratchet state persistence
- Message deduplication via UUID + timestamp

**Security Disclaimer**  
This is experimental / proof-of-concept software.  
X API behavior, rate limits, and account policies can change without notice.  
Do **not** rely on this for high-stakes or legally sensitive communication without independent security review.

## Requirements

### Software
- Rust 1.70+
- Cargo package manager
- Platform keyring backend:
  - macOS → `keyring` with `apple-keychain` feature
  - Windows → `keyring` with `windows` feature
  - Linux → `keyring` with `secret-service` feature + `libsecret` & `dbus`

### X Developer Account
1. Create an app at https://developer.twitter.com
2. Enable **OAuth 2.0**
3. Set **Redirect URI**: `http://localhost:6969/`
4. Required scopes:
   ```
   tweet.read tweet.write users.read offline.access tweet.delete users.write dm.read dm.write
   ```
5. Copy your **Client ID** and replace `YOUR_CLIENT_ID_HERE` in the source code

## Quick Start

```bash
# 1. Clone & enter directory
git clone <repository-url>
cd xchat-v6

# 2. Install dependencies (one-time)
cargo add anyhow base64 chrono crossterm curve25519-dalek ed25519-dalek hkdf rand ratatui reqwest ring serde sha2 tokio uuid zeroize urlencoding keyring dirs webbrowser

# For macOS example:
# cargo add keyring --features apple-keychain

# 3. Build & run
cargo run --release
```

**First run flow:**
- Browser opens → authorize the app
- Local server catches redirect
- Long-term keys generated & published to your bio (if not already present)
- Ephemeral keys published periodically

**Basic commands inside TUI:**
- `/to username` → set recipient (without @)
- Type message → Enter to send
- `q` → quit

## Architecture Overview

```
┌─────────────────────┐
│   TUI (Ratatui)     │
└──────────┬──────────┘
           │
   ┌───────┴───────┐
   │   App State   │  • Identity • Ratchet states • Ephemerals • Messages
   └───────┬───────┘
           │
   ┌───────┴───────┐
   │  Crypto Core  │  • X3DH • Double Ratchet • AES-256-GCM • Ed25519
   └───────┬───────┘
           │
   ┌───────┴───────┐
   │   X API       │  • OAuth2 PKCE • DM • Tweets • User lookup • Bio update
   └───────────────┘
```

## Important Limitations

- **Rate limiting heavy** — X enforces strict API quotas (especially DMs and tweets)
- **Polling-based** — no push notifications (30-second interval default)
- **Single active conversation** in current TUI
- **Public fallback mode** leaks metadata until deletion
- **No group chat** support
- **No message retraction** or read receipts
- **Bio space** — long-term keys consume ~80–100 characters
- **Key trust** relies on bio / tweet authenticity (no TOFU / OOB verification yet)

## Suggested Improvements

High priority:
- WebSocket / streaming API for real-time delivery (if X ever exposes it)
- Multi-conversation tabs or contact list
- Out-of-band key verification (fingerprint comparison / QR)
- Encrypted local message history
- Exponential backoff + better rate-limit handling
- Disappearing messages / self-destruct timer

Medium priority:
- File/image attachments (via X media upload)
- Desktop tray / notifications
- Mobile port (Tauri / Dioxus?)
- Message search
- Forward secrecy audit + formal verification of ratchet

Nice-to-have:
- Pinned tweet for long-term keys instead of bio
- Deniability (e.g., shared deniable encryption)
- Tor / proxy support for enhanced privacy

## License

MIT (or choose your preferred open-source license)

---
