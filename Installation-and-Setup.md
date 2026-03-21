# Installation & Setup

## Prerequisites

- **macOS** (Pagerunner uses macOS-specific APIs for Chrome profile management and DB encryption)
- **Rust 1.91+** — install via [rustup](https://rustup.rs)
- **Google Chrome** — must be installed at the default macOS path

## Build from source

```bash
git clone https://github.com/Enreign/pagerunner.git
cd pagerunner
cargo build --release
```

The binary is at `target/release/pagerunner`. Copy it somewhere on your `$PATH`:

```bash
cp target/release/pagerunner /usr/local/bin/
```

### Optional: NER anonymization (PERSON/ORG detection)

Requires an extra build step and a model download (~431 MB):

```bash
cargo build --release --features ner
pagerunner download-model
```

## Configure Chrome profiles

Create `~/.pagerunner/config.toml` and add your Chrome profiles:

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

To discover your profile paths automatically:

```bash
pagerunner detect-profiles
```

> **Important:** Chrome locks profile directories while in use. Close the Chrome window for a profile before opening a Pagerunner session on it.

## Connect to Claude Code

Add Pagerunner as an MCP server (the `mcp` subcommand is required):

```bash
claude mcp add pagerunner -- /usr/local/bin/pagerunner mcp
```

Then in Claude Code, run `/mcp` to verify the connection. You should see 27 tools listed under `pagerunner`.

## Multi-session mode (daemon)

By default each `pagerunner mcp` process holds the DB lock directly — only one Claude Code window can connect at a time. To share Pagerunner across multiple windows, start the daemon:

```bash
pagerunner daemon &
```

Each `pagerunner mcp` instance will then proxy through the daemon. All sessions share the same browser state.

Stop the daemon with:

```bash
pkill -f "pagerunner daemon"
```

## Verify installation

```bash
pagerunner list-profiles     # should list your configured profiles
pagerunner list-sessions     # should return []
```
