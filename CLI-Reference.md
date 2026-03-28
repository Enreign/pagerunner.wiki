
Every MCP tool has a matching CLI subcommand. All commands output JSON to stdout. Errors go to stderr with exit code 1.

CLI invocations try the daemon socket first (`~/.pagerunner/daemon.sock`) then fall back to opening the DB directly.

---

## Session & Profile Commands

```bash
pagerunner list-profiles
```
Lists configured Chrome profiles from `~/.pagerunner/config.toml`.

```bash
pagerunner open-session <profile> [--stealth] [--anonymize] [--allowed-domains d1,d2] \
  [--max-navigations N] [--allowed-tools t1,t2] [--blocked-tools t1,t2]
```
Launches Chrome for the named profile. Returns `{"ok":true,"session_id":"..."}`.

```bash
pagerunner close-session <session-id>
pagerunner list-sessions
```

---

## Tab Commands

```bash
pagerunner list-tabs <session-id>
pagerunner new-tab <session-id> [--url <url>]
pagerunner close-tab <session-id> <target-id>
```

---

## Navigation

```bash
pagerunner navigate <session-id> <target-id> <url>

pagerunner wait-for <session-id> <target-id> \
  [--selector <css-selector>] \
  [--url <url-substring>] \
  [--ms <milliseconds>] \
  [--timeout-ms <max-ms>]
```

Examples:

```bash
pagerunner navigate $SESSION $TAB https://github.com
pagerunner wait-for $SESSION $TAB --selector "#main-content"
pagerunner wait-for $SESSION $TAB --url "/dashboard"
pagerunner wait-for $SESSION $TAB --ms 2000
```

---

## Content & Evaluation

```bash
pagerunner get-content <session-id> <target-id>

# Screenshot — saves PNG to a temp file, prints the path
pagerunner screenshot <session-id> <target-id>

# Screenshot — returns base64 inline in JSON
pagerunner screenshot <session-id> <target-id> --base64

pagerunner evaluate <session-id> <target-id> <js-expression>
```

Examples:

```bash
pagerunner get-content $SESSION $TAB
pagerunner evaluate $SESSION $TAB "document.title"
pagerunner evaluate $SESSION $TAB "Array.from(document.querySelectorAll('h2')).map(e => e.textContent)"
```

---

## Interactions

```bash
pagerunner click <session-id> <target-id> <css-selector>

pagerunner type-text <session-id> <target-id> <text> [--selector <css-selector>]

pagerunner fill <session-id> <target-id> <css-selector> <value>

pagerunner select <session-id> <target-id> <css-selector> <value>

pagerunner scroll <session-id> <target-id> \
  [--selector <css-selector>] \
  [--x <pixels>] \
  [--y <pixels>]
```

Examples:

```bash
pagerunner click $SESSION $TAB "button.submit"
pagerunner type-text $SESSION $TAB "hello world" --selector "#search-input"
pagerunner fill $SESSION $TAB "#email" "user@example.com"
pagerunner select $SESSION $TAB "#country" "US"
pagerunner scroll $SESSION $TAB --y 500
pagerunner scroll $SESSION $TAB --selector "#results-table"
```

---

## Diagnostics

```bash
pagerunner get-network-log <session-id> <target-id> \
  [--url-pattern <pattern>] \
  [--method GET|POST|...] \
  [--status-min N] \
  [--status-max N] \
  [--lookback-ms N] \
  [--limit N] \
  [--include-request-body] \
  [--full-response] \
  [--all-tabs]

pagerunner get-console-log <session-id> <target-id> [--limit N]
```

Examples:

```bash
pagerunner get-network-log $SESSION $TAB --url-pattern "/api/" --method POST
pagerunner get-network-log $SESSION $TAB --status-min 400 --status-max 499
pagerunner get-console-log $SESSION $TAB
```

---

## Snapshots

```bash
pagerunner save-snapshot <session-id> <target-id> [--origin <url>]
pagerunner restore-snapshot <session-id> <target-id> <origin> [--from-profile <name>]
pagerunner list-snapshots [--profile <name>] [--all]
pagerunner delete-snapshot <profile> <origin> [--saved-at <unix-microseconds>]
```

Examples:

```bash
pagerunner save-snapshot $SESSION $TAB --origin https://github.com
pagerunner restore-snapshot $SESSION $TAB https://github.com
pagerunner list-snapshots --profile personal
pagerunner delete-snapshot personal https://github.com
```

---

## Session Checkpoints

```bash
pagerunner save-session-checkpoint <session-id> [--name <name>]
pagerunner restore-session-checkpoint <session-id> <checkpoint-id>
pagerunner list-session-checkpoints <profile>
pagerunner delete-session-checkpoint <profile> <checkpoint-id>
```

---

## Tab State

```bash
pagerunner save-tab-state <session-id>
pagerunner restore-tab-state <session-id>
```

---

## Key-Value Store

```bash
pagerunner kv-set <namespace> <key> <value>
pagerunner kv-get <namespace> <key>
pagerunner kv-delete <namespace> <key>
pagerunner kv-list <namespace> [--prefix <prefix>] [--keys-only]
pagerunner kv-clear <namespace>
```

Examples:

```bash
pagerunner kv-set scraper last_url "https://example.com/page/42"
pagerunner kv-get scraper last_url
pagerunner kv-list scraper --prefix "last_"
pagerunner kv-clear scraper
```

---

## Site Intelligence

```bash
pagerunner get-site-knowledge <origin>
pagerunner register-adapter --origin <origin> --name <name> --description <desc> --js-code <code>
pagerunner call-site-api <session-id> <target-id> --origin <origin> --name <name> [--params <json>]
pagerunner generate-adapter --origin <origin> --name <name> [--description <desc>]
```

---

## Daemon & Server

```bash
# Start as MCP server (stdio transport) — used by Claude Code
pagerunner mcp

# Start the shared daemon (holds DB lock, proxies tool calls over Unix socket)
pagerunner daemon

# Kill the daemon
pkill -f "pagerunner daemon"
```

---

## Configuration & Utilities

```bash
# Auto-detect Chrome profiles and write config.toml; optionally update CLAUDE.md/AGENTS.md
pagerunner init
pagerunner init --json           # return snippets as JSON, no interactive prompts

# Print annotated example config.toml
pagerunner example-config

# Show current config and active sessions
pagerunner status

# Download NER model (requires --features ner build)
pagerunner download-model
```

---

## Audit Log

The audit DB is locked while the MCP server is running standalone. Use the log file for live tailing:

```bash
tail -f ~/.pagerunner/audit.log | jq .
```

Query via CLI (works when server is not holding the DB lock):

```bash
pagerunner audit --tail 50
pagerunner audit --session <session-id>
pagerunner audit --since 2026-01-01T00:00:00Z
```

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `PAGERUNNER_DB_PATH` | Override the state DB path (used in tests) |
| `ANTHROPIC_API_KEY` | Required for `generate-adapter` |
