
> This page has been superseded by [[MCP-Tools-Reference]], which covers all 38 tools for v0.5.0. The content below is preserved for reference.

---

All tools are available both as MCP tools (when Claude Code is connected) and as direct CLI subcommands.

For the complete reference including new tools added in v0.4.0 and v0.5.0 (site intelligence, session checkpoints, `close_tab`, `generate_adapter`), see [[MCP-Tools-Reference]].

## Session management

### `open_session` / `open-session`
Opens a Chrome browser session on a configured profile.

| Parameter | Type | Description |
|-----------|------|-------------|
| `profile` | string | Profile name from config |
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
Lists active sessions. Each entry includes `status`: `"alive"` or `"crashed"`.

### `list_profiles` / `list-profiles`
Lists configured profiles from `~/.pagerunner/config.toml`.

---

## Tab management

### `list_tabs` / `list-tabs`
### `new_tab` / `new-tab`

---

## Navigation

### `navigate`
Navigates a tab to a URL.

### `wait_for` / `wait-for`
Waits for a CSS selector, URL substring, or fixed delay. Returns `stability_ms` (elapsed time until condition met).

---

## Content

### `get_content` / `get-content`
Returns sanitized page text. PII is replaced in anonymization mode.

### `screenshot`
Captures a PNG screenshot. `--base64` returns inline JSON.

### `evaluate`
Executes JavaScript. Inline console errors and exceptions included in error responses.

---

## Diagnostics

### `get_network_log` / `get-network-log`
Returns captured HTTP requests/responses. Filter by URL pattern, method, status range, or time window.

### `get_console_log` / `get-console-log`
Returns `console.*` output and uncaught exceptions.

---

## Interactions

### `click`, `type_text`, `fill`, `select`, `scroll`
Standard DOM interactions. `fill` and `type_text` de-tokenize PII tokens in tokenize mode.

---

## KV Store

Persistent namespaced key-value store: `kv_set`, `kv_get`, `kv_delete`, `kv_list`, `kv_clear`.

---

## Snapshots

Save and restore browser state (cookies, localStorage) per origin: `save_snapshot`, `restore_snapshot`, `list_snapshots`, `delete_snapshot`.

---

## Tab State

`save_tab_state`, `restore_tab_state` — save/restore open tab URLs.

---

## Error responses

```json
{
  "ok": false,
  "error": "human-readable message",
  "error_type": "session_not_found",
  "recovery_hint": "Call open_session to start a new browser session, then retry."
}
```

See [[MCP-Tools-Reference#error-response-format]] for the full `error_type` list.
