> See also [[MCP-Tools-Reference]] for the full v0.5.0 reference including all 38 tools.


All 33 tools are available both as MCP tools (when Claude Code is connected) and as direct CLI subcommands.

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
Lists all open sessions with their IDs, profiles, and live status.

Each session entry includes a `status` field:
- `"alive"` — Chrome process is running and responsive
- `"dead"` — Chrome process has exited (session can be closed and recreated)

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

On success, the response includes `stability_ms` — the elapsed time in milliseconds from when `wait_for` was called to when the condition became true. Useful for measuring page load and SPA transition times.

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

When JavaScript execution fails, the error response includes recent console output and uncaught exceptions from the tab, giving you immediate visibility into what went wrong:

```json
{
  "ok": false,
  "error": "...",
  "error_type": "cdp_error",
  "recovery_hint": "...",
  "console_errors": [
    { "level": "error", "text": "Uncaught TypeError: ...", "url": "...", "line": 42, "timestamp_ms": 1234567890 }
  ],
  "exceptions": [
    { "text": "...", "url": "...", "line": 10, "timestamp_ms": 1234567891 }
  ]
}
```

---

## Diagnostics

### `get_network_log` / `get-network-log`
Returns recent network requests and responses for a tab, captured via CDP events.

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| `session_id` | string | Session ID |
| `target_id` | string | Tab target ID |
| `limit` | number | Max entries to return (default: 50) |

Each entry includes the request URL, method, HTTP status, content type, and timing. Use this to debug API calls, inspect auth headers, or diagnose failed requests without opening DevTools.

```bash
pagerunner get-network-log <session-id> <target-id>
pagerunner get-network-log <session-id> <target-id> --limit 20
```

### `get_console_log` / `get-console-log`
Returns recent `console.*` output and uncaught exceptions for a tab.

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| `session_id` | string | Session ID |
| `target_id` | string | Tab target ID |
| `limit` | number | Max entries to return (default: 50) |

Entries include the log level (`log`, `warn`, `error`, `debug`, `info`), message text, source URL, and line number. Exceptions include the error text and stack location.

```bash
pagerunner get-console-log <session-id> <target-id>
```

---

## Interactions

### `click` / `click`
Clicks an element by CSS selector. When the selector matches nothing, automatically tries fallback strategies before giving up (v0.5.0+):

1. `[data-testid*="hint"]` — where hint is derived from the selector name
2. `[aria-label*="hint"]`
3. Button and link text content containing the hint

```bash
pagerunner click <session-id> <target-id> ".create-issue-btn"
```

### `type_text` / `type-text`
Types text character-by-character (simulates keyboard input). Accepts a `--selector` to focus first. In tokenize mode, token-shaped values are de-tokenized before typing.

### `fill` / `fill`
Sets an input or textarea's value directly (faster than `type_text` for long values). De-tokenizes PII tokens in tokenize mode. Applies the same selector fallback chain as `click` (v0.5.0+).

### `select` / `select`
Selects an option in a `<select>` element by value. Applies the selector fallback chain (v0.5.0+).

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

## Site intelligence

See [Site Intelligence](Site-Intelligence) for a full guide. These four tools form the site intelligence API.

### `get_site_knowledge` / `get-site-knowledge`
Returns the accumulated knowledge for a site origin: adapters, selectors, auth token kinds, and (v0.5.0+) discovered endpoints with schema information.

```bash
pagerunner get-site-knowledge https://linear.app
```

Returns `null` if no knowledge has been collected for this origin yet.

### `register_adapter` / `register-adapter`
Stores a named JavaScript adapter for a site. The adapter runs inside the browser session with access to `fetch()` and the session's cookies and auth headers.

```bash
pagerunner register-adapter <origin> <name> <description> <js-code>
```

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| `origin` | string | Site origin, e.g. `https://linear.app` |
| `name` | string | Adapter name, unique per origin |
| `description` | string | Human-readable description shown to the agent |
| `js_code` | string | JS function body (max 64 KB) |

The JS body receives `params` (caller-supplied object) and `session` (`{ origin }`). Use `return` or `await` to return a value. Throw an `Error` to signal failure.

### `generate_adapter` / `generate-adapter` _(v0.5.0)_
Generates a JavaScript adapter for a site using the Claude API (`claude-sonnet-4-6`), based on observed network traffic and endpoint knowledge. Requires `ANTHROPIC_API_KEY`.

```bash
pagerunner generate-adapter <origin> <name> [--description <desc>]
```

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| `origin` | string | Site origin |
| `name` | string | Adapter name |
| `description` | string | Optional description — helps Claude understand intent |

The generated adapter is stored immediately and is callable via `call_site_api`. The more network traffic pagerunner has observed for the origin before calling this, the better the generated adapter.

### `call_site_api` / `call-site-api`
Executes a stored adapter in the browser session.

```bash
pagerunner call-site-api <session-id> <target-id> <origin> <name> [--params <json>]
```

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| `session_id` | string | Active session ID |
| `target_id` | string | Tab target ID |
| `origin` | string | Site origin |
| `name` | string | Adapter name |
| `params` | object | Passed to the adapter as `params` |

If the adapter has been marked stale (3+ consecutive failures), the response is:

```json
{
  "error": "Adapter 'name' is stale...",
  "adapter_status": "stale_using_dom_fallback",
  "site_changed": null
}
```

Background regeneration is triggered automatically if `ANTHROPIC_API_KEY` is set.

---

## CLI-only commands

These are available as CLI subcommands but not exposed as MCP tools:

| Command | Description |
|---------|-------------|
| `pagerunner mcp` | Start as MCP server (stdio transport) |
| `pagerunner daemon` | Start shared daemon process |
| `pagerunner audit` | Query the audit log |
| `pagerunner init` | Create a starter `~/.pagerunner/config.toml` |
| `pagerunner detect-profiles` | Discover Chrome profiles |
| `pagerunner example-config` | Print example config.toml |
| `pagerunner download-model` | Download NER model (requires `--features ner` build) |

---

## Error responses

All tools return a JSON envelope. On failure:

```json
{
  "ok": false,
  "error": "human-readable message",
  "error_type": "session_not_found",
  "recovery_hint": "Call open_session to start a new browser session, then retry with the new session_id."
}
```

**`error_type` values:**

| Value | Meaning |
|-------|---------|
| `session_not_found` | No session with that ID exists |
| `session_dead` | Session exists but Chrome has exited |
| `chrome_unreachable` | Could not connect to Chrome |
| `selector_not_found` | CSS selector matched no element |
| `navigation_timeout` | Page load or wait condition timed out |
| `permission_denied` | Action blocked by session security policy |
| `validation_error` | Invalid or missing parameter |
| `cdp_error` | Chrome DevTools Protocol error |
| `io_error` | Filesystem error |
| `internal_error` | Unexpected internal error |
