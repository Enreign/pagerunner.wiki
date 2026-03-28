
> This page has been superseded by [[Installation]], which covers all install options for v0.5.0. The content below is preserved for reference.

---

## Prerequisites

- **macOS** (Pagerunner uses macOS Keychain for DB encryption)
- **Rust 1.91+** — install via [rustup](https://rustup.rs) (only needed for source builds)
- **Google Chrome** installed at the default macOS path

## Install Options

See [[Installation]] for Homebrew, pre-built binary, Cargo, and source build instructions.

## Configure Chrome Profiles

Run `pagerunner init` to auto-detect profiles and write `~/.pagerunner/config.toml`.

Or manually:

```toml
[[profiles]]
name = "personal"
display_name = "Alice (alice@gmail.com)"
user_data_dir = "/Users/alice/Library/Application Support/Google/Chrome/Default"
```

> **Important:** Chrome locks profile directories while in use. Close the Chrome window for a profile before opening a Pagerunner session on it.

## Connect to Claude Code

```bash
claude mcp add pagerunner "$(which pagerunner)" mcp
```

The `mcp` subcommand is required — registering just the binary path will not work.

## Multi-Session Mode (Daemon)

```bash
pagerunner daemon &          # start shared daemon
pkill -f "pagerunner daemon" # stop daemon
```

See [[Installation#daemon-mode-multiple-claude-code-sessions]] for full details, including launchd service setup.

## Verify Installation

```bash
pagerunner list-profiles
pagerunner list-sessions
pagerunner status
```
