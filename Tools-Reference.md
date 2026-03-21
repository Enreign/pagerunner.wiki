# Tools Reference

All 27 tools are available both as MCP tools (when Claude Code is connected) and as direct CLI subcommands.

## Session management

### `open_session` / `open-session`
Opens a Chrome browser session on a configured profile.

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| `profile` | string | Profile name from config (e.g. `"personal"`) |
| `stealth` | bool | Disable automation detection signals (default: false) |
| `anonymize` | bool | Enable PII anonymization on all content (default: false) |
| `allowed_domains` | string[] | Restrict navigation to these domains only |
| `max_navigations` | number | Cap on page loads this session |
| `allowed_tools` | string[] | Allowlist of tool names for this session |
| `blocked_tools` | string[] | Additional tools to block for this session |

```bash
pagerunner open-session personal
pagerunner open-session work --anonymize --allowed-domains github.com,api.github.com
```

### `close_session` / `close-session`
Closes the session and quits Chrome.

### `list_sessions` / `list-sessions`
Lists all open sessions with their IDs and profiles.

### `list_profiles` / `list-profiles`
Lists configured profiles from `~/.pagerunner/config.toml`.

---

## Tab management

### `list_tabs` / `list-tabs`
Lists all open tabs in a session.

### `new_tab` / `new-tab`
Opens a new tab, optionally navigating to a URL.

---

## Navigation

### `navigate` / `navigate`
Navigates a tab to a URL. Respects `allowed_domains` and `max_navigations` policy.

```bash
pagerunner navigate <session-id> <target-id> https://github.com
```

### `wait_for` / `wait-for`
Waits for a condition before proceeding:
- `--selector <css>` — element appears in DOM
- `--url <pattern>` — URL contains substring  
- `--ms <n>` — fixed delay in milliseconds

---

## Content

### `get_content` / `get-content`
Returns the page's text content. In anonymization mode, PII is replaced with tokens or redacted before returning.

### `screenshot` / `screenshot`
Captures a PNG screenshot.
- Default: saves to a temp file, returns the path
- `--base64`: returns image data inline as base64

### `evaluate` / `evaluate`
Executes JavaScript in the page context and returns the result as JSON.

```bash
pagerunner evaluate <session-id> <target-id> "document.title"
```

---

## Interactions

### `click` / `click`
Clicks an element by CSS selector.

### `type_text` / `type-text`
Types text character-by-character (simulates keyboard input). Accepts a `--selector` to focus first. In tokenize mode, token-shaped values are de-tokenized before typing.

### `fill` / `fill`
Sets an input or textarea's value directly (faster than `type_text` for long values). De-tokenizes PII tokens in tokenize mode.

### `select` / `select`
Selects an option in a `<select>` element by value.

### `scroll` / `scroll`
Scrolls the page or a specific element. Use `--x`/`--y` for pixel offsets, `--selector` to target a scrollable element.

---

## KV store

A persistent key-value store, scoped by namespace. Useful for storing state between sessions.

### `kv_set` / `kv-set`
### `kv_get` / `kv-get`
### `kv_delete` / `kv-delete`
### `kv_list` / `kv-list`
Lists keys (and optionally values) in a namespace. Use `--prefix` to filter, `--keys-only` to omit values.
### `kv_clear` / `kv-clear`
Deletes all keys in a namespace.

---

## Snapshots

Snapshots capture the full browser storage state (localStorage, cookies, IndexedDB) for a given origin, so it can be restored later or shared across profiles.

### `save_snapshot` / `save-snapshot`
### `restore_snapshot` / `restore-snapshot`
Restore from a snapshot. Use `--from-profile` to restore a snapshot saved under a different profile.
### `list_snapshots` / `list-snapshots`
### `delete_snapshot` / `delete-snapshot`

---

## Tab state

### `save_tab_state` / `save-tab-state`
Saves the list of open tabs and their URLs.

### `restore_tab_state` / `restore-tab-state`
Re-opens all saved tabs.

---

## CLI-only commands

These are available as CLI subcommands but not exposed as MCP tools:

| Command | Description |
|---------|-------------|
| `pagerunner mcp` | Start as MCP server (stdio transport) |
| `pagerunner daemon` | Start shared daemon process |
| `pagerunner audit` | Query the audit log |
| `pagerunner init` | Create a starter config |
| `pagerunner detect-profiles` | Discover Chrome profiles |
| `pagerunner example-config` | Print example config.toml |
| `pagerunner download-model` | Download NER model (requires `--features ner` build) |
