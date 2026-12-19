# OpenDeck Fork — Hardened Local Display Mirror & Signed Auto-Updater

A minimal-patch fork of [OpenDeck](https://github.com/nekename/opendeck) that isolates all custom functionality into a single Rust module (`src-tauri/src/fork_ext.rs`) and companion build/CI overlays. Designed to track upstream OpenDeck releases automatically while providing a secure, user-mode live web mirror of connected physical Stream Deck displays and cryptographically verified fork updates.

## Key Capabilities

### 1. Hardened Localhost Web Display Mirror
- **User-Mode Architecture:** Captures rendered key and touch-strip images directly inside OpenDeck's native device output pipeline—requiring no kernel-mode USB filter drivers and no Administrator elevation.
- **Real-Time Loopback Streaming:** Serves a transparent, responsive HTML/CSS/JS display over `127.0.0.1` HTTP and WebSockets suitable for embedded web views, transparent overlays, or secondary-monitor reference panels.
- **Defense-in-Depth Controls:**
  - Exact `Host` header allowlisting to mitigate DNS rebinding.
  - Exact `Origin` header validation on WebSocket upgrades to mitigate Cross-Site WebSocket Hijacking (CSWSH).
  - Persistent 256-bit OS-CSPRNG authentication token verified via constant-time comparison.
  - Strict Content Security Policy (zero inline scripts or styles) with static assets embedded at compile time.
  - Strict bounds on concurrent WebSocket clients, broadcast queues, image payload sizes, data-URI formats, and layout geometry.

### 2. Cryptographically Signed Fork Auto-Updater
- **Ed25519 / Minisign Verification:** Powered by Tauri v2's `tauri-plugin-updater` using a dedicated fork signing keypair embedded at compile time.
- **Upstream + Fork Revision Tracking:** Compares full `(major, minor, patch, fork_rev)` versions (`X.Y.Z+fork.N`) so both upstream upgrades and fork-specific patches are detected.
- **User-Controlled Update Prompt:** Displays a native 3-option dialog on update detection:
  - **Update Now:** Downloads, verifies the cryptographic signature, installs passively, and restarts the application.
  - **Postpone:** Defers the prompt until the next session.
  - **Decline Until Next Update:** Persists the declined version locally and suppresses further prompts until a strictly newer release is published.

### 3. Automated Upstream Sync & Build/Signing Isolation
- **Upstream Release Watcher (`sync-upstream.yml`):** Periodically checks `nekename/OpenDeck` for new release tags, rebases the minimal fork commit onto the latest upstream tag, and opens a repository issue if manual conflict resolution is needed.
- **Isolated CI Signing (`fork-release.yml`):** Separates secret-free Windows NSIS compilation (Job 1) from cryptographic signing and `latest.json` manifest publication (Job 2) inside a tag-restricted GitHub Actions Environment (`release-signing`).

## Architecture & Upstream Diff Footprint

All fork features are encapsulated in new files (`src-tauri/src/fork_ext.rs`, `fork/static/*`, `fork/tauri.updater.conf.json`, and `.github/workflows/*`) with minimal hook edits limited to `src-tauri/Cargo.toml`, `src-tauri/src/main.rs`, and `src-tauri/src/elgato.rs` to keep upstream rebases clean.

## AI Usage Disclaimer

Portions of this fork's extension code, static frontend assets, GitHub Actions workflows, and documentation—specifically the custom fork overlay (`src-tauri/src/fork_ext.rs`, `fork/static/*`, `fork/tauri.updater.conf.json`, and `.github/workflows/*`)—were authored with the assistance of generative AI tools.

While security hardening controls, bounded resource limits, and build/signing separation were incorporated into the design, AI-assisted code may contain logic defects, upstream API mismatches, or unverified edge cases. Maintainers and users should review the source code, audit security-sensitive paths (including loopback HTTP/WebSocket handlers, token validation, and CI signing workflows), and verify builds before deploying or distributing releases. Upstream OpenDeck source code remains the work of its respective authors and contributors.

## License

Inherits upstream OpenDeck's GPL-3.0 license terms.
