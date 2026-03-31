
## Prerequisites

- **macOS** (Pagerunner uses macOS Keychain for DB encryption; Linux is supported for CI but the Keychain integration is macOS-only)
- **Google Chrome** installed at the default path
- **Rust 1.91+** only if building from source — install via [rustup](https://rustup.rs)

---

## Install Options

### Option A — Homebrew (recommended for macOS)

```bash
brew tap enreign/pagerunner
brew install pagerunner
```

### Option B — Pre-built binary

```bash
# macOS Apple Silicon:
curl -L https://github.com/Enreign/pagerunner/releases/latest/download/pagerunner-macos-arm64 \
  -o pagerunner && chmod +x pagerunner && sudo mv pagerunner /usr/local/bin/

# macOS Intel:
curl -L https://github.com/Enreign/pagerunner/releases/latest/download/pagerunner-macos-x86_64 \
  -o pagerunner && chmod +x pagerunner && sudo mv pagerunner /usr/local/bin/

# Linux x86_64:
curl -L https://github.com/Enreign/pagerunner/releases/latest/download/pagerunner-linux-x86_64 \
  -o pagerunner && chmod +x pagerunner && sudo mv pagerunner /usr/local/bin/
```

If macOS Gatekeeper blocks the binary on first run:

```bash
xattr -d com.apple.quarantine pagerunner
```

### Option C — Cargo install

```bash
cargo install pagerunner
```

### Option D — Build from source

```bash
git clone https://github.com/Enreign/pagerunner.git
cd pagerunner
cargo build --release
cp target/release/pagerunner /usr/local/bin/
```

---

## Configure Chrome Profiles

### Automatic setup (recommended)

```bash
pagerunner init
```

This reads Chrome's profile list, writes `~/.pagerunner/config.toml` automatically, and prints a usage snippet you can paste into your `CLAUDE.md`.

For scripting: `pagerunner init --json` returns JSON with the CLAUDE.md and AGENTS.md snippets.

### Manual setup

Create `~/.pagerunner/config.toml`:

```toml
[[profiles]]
name = "personal"
display_name = "Alice (alice@gmail.com)"
user_data_dir = "/Users/alice/Library/Application Support/Google/Chrome/Default"

[[profiles]]
name = "work"
display_name = "Alice Work (alice@corp.com)"
user_data_dir = "/Users/alice/Library/Application Support/Google/Chrome/Profile 1"
```

Run `pagerunner example-config` for an annotated template.

> **Important:** Chrome locks profile directories while in use. Close any Chrome window using a profile before opening a Pagerunner session on it.

---

## Register with Claude Code

The `mcp` subcommand is required — registering just the binary path will not work.

```bash
# If pagerunner is in PATH (Homebrew or Cargo install):
claude mcp add pagerunner "$(which pagerunner)" mcp

# If built locally:
claude mcp add pagerunner "$(pwd)/target/release/pagerunner" mcp
```

For Claude Desktop, add to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "pagerunner": {
      "command": "/usr/local/bin/pagerunner",
      "args": ["mcp"]
    }
  }
}
```

Verify in Claude Code with `/mcp` — you should see 38 tools listed under `pagerunner`.

---

## Add Usage Instructions to Your Project

Run `pagerunner init` in any project with a `CLAUDE.md` or `AGENTS.md`. Pagerunner offers to append a ready-to-use agent instructions snippet automatically.

Or download example instruction files directly:

```bash
# Claude Code projects:
curl -sL https://raw.githubusercontent.com/Enreign/pagerunner/main/docs/examples/CLAUDE.md -o CLAUDE.md

# Other agents (Gemini, Codex, etc.):
curl -sL https://raw.githubusercontent.com/Enreign/pagerunner/main/docs/examples/AGENTS.md -o AGENTS.md
```

---

## Daemon Mode (Multiple Claude Code Sessions)

By default, each `pagerunner mcp` process opens the database directly — only one can run at a time. To share Pagerunner across multiple Claude Code windows, start the daemon first:

```bash
pagerunner daemon &
```

Each `pagerunner mcp` instance automatically detects the daemon over `~/.pagerunner/daemon.sock` and proxies all tool calls through it. All windows share the same open browsers, KV store, and snapshots.

Stop the daemon:

```bash
pkill -f "pagerunner daemon"
```

### Install as a background service (starts at login, restarts on crash)

```bash
./scripts/install-launchd.sh
```

The script auto-detects the `pagerunner` binary via `which pagerunner` — works with Homebrew, Cargo, or pre-built binary installs. To use a specific path:

```bash
BINARY=/path/to/pagerunner ./scripts/install-launchd.sh
```

> **Note:** After installing the LaunchAgent, run `launchctl unload …` + `launchctl load …` *twice* if the daemon doesn't start immediately — the first load registers it, the second starts it. See the log at `~/.pagerunner/daemon.log` if the daemon appears not to start.

Logs at `~/.pagerunner/daemon.log`.

---

## Optional: NER Model (PERSON/ORG Detection)

NER (Named Entity Recognition) requires a special build and a model download:

```bash
# Build with NER support:
cargo build --release --features ner

# Download the model (~65 MB):
pagerunner download-model
```

The model is stored at `~/.pagerunner/models/ner.onnx`. When compiled with `--features ner`, enabling `anonymize: true` also detects PERSON and ORG names by default.

Disable NER globally without recompiling:

```toml
# ~/.pagerunner/config.toml
[ner]
enabled = false
```

---

## Verify Installation

```bash
pagerunner list-profiles     # lists your configured Chrome profiles
pagerunner list-sessions     # returns [] if no sessions are open
pagerunner status            # shows config summary and active sessions
```
