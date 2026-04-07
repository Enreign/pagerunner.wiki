
All 46 tools are available both as MCP tools (when Claude Code is connected) and as matching CLI subcommands. Output is always a JSON object. On failure, the response includes `ok: false`, `error`, `error_type`, and `recovery_hint`.

---

## Sessions & Profiles

| Tool | CLI | Description |
|------|-----|-------------|
| `list_profiles` | `list-profiles` | List Chrome profiles from `config.toml` |
| `open_session` | `open-session <profile>` | Launch Chrome for a profile, returns `session_id` |
| `close_session` | `close-session <session-id>` | Kill a session and quit Chrome |
| `list_sessions` | `list-sessions` | List active sessions with status (`alive`/`crashed`) |

### `open_session` parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `profile` | string | **Required.** Profile name from `list_profiles` |
| `stealth` | bool | Hide automation signals, add human-like delays (default: false) |
| `anonymize` | bool | Strip PII from all content before it reaches the agent (default: false) |
| `anonymization_profile` | string | Named anonymization profile from `config.toml` |
| `anonymization_entities` | string[] | Entity types to detect inline, e.g. `["EMAIL","PHONE"]` |
| `anonymization_mode` | string | `"tokenize"` (default) or `"redact"` |
| `allowed_domains` | string[] | Restrict navigation to these domains only |
| `max_navigations` | integer | Cap on page loads for this session |
| `allowed_tools` | string[] | Only these tools are usable in this session |
| `blocked_tools` | string[] | Additional tools to block for this session |
| `sanitize_content` | bool | Strip hidden elements and HTML from `get_content` (default: true) |
| `scan_injections` | bool | Warn on prompt injection patterns (default: true) |

---

## Tab Management

| Tool | CLI | Description |
|------|-----|-------------|
| `list_tabs` | `list-tabs <session-id>` | List open tabs (returns `target_id`, URL, title per tab) |
| `new_tab` | `new-tab <session-id>` | Open a new tab; optional `url` param (default: `about:blank`) |
| `close_tab` | `close-tab <session-id> <target-id>` | Close a tab. Error if it is the session's last tab — use `close_session` instead |

---

## Navigation & Waiting

| Tool | CLI | Description |
|------|-----|-------------|
| `navigate` | `navigate <session-id> <target-id> <url>` | Navigate to a URL |
| `wait_for` | `wait-for <session-id> <target-id>` | Wait for a CSS selector, URL pattern, or fixed delay |

### `wait_for` parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `selector` | string | Wait until this CSS selector appears in the DOM |
| `url` | string | Wait until the tab URL contains this substring |
| `ms` | number | Wait this many milliseconds (use alone for a fixed delay) |
| `timeout_ms` | number | Max wait time in ms (default: 10000) |

Use `wait_for` after clicks that trigger navigation or async DOM updates in SPAs.

---

## Content & Evaluation

| Tool | CLI | Description |
|------|-----|-------------|
| `get_content` | `get-content <session-id> <target-id>` | Sanitized visible text of the page |
| `screenshot` | `screenshot <session-id> <target-id>` | PNG screenshot (temp file by default; `--base64` for inline) |
| `evaluate` | `evaluate <session-id> <target-id> <expression>` | Execute JavaScript, return result as JSON |

`get_content` output is wrapped in `<<<UNTRUSTED_WEB_CONTENT>>>` markers and has HTML, hidden elements, and zero-width characters stripped. In anonymization mode, PII is replaced before returning.

Screenshots are blocked in anonymization mode.

---

## Interactions

| Tool | CLI | Description |
|------|-----|-------------|
| `click` | `click <session-id> <target-id> <selector>` | Click element matching CSS selector |
| `type_text` | `type-text <session-id> <target-id> <text>` | Type text character-by-character; optional `--selector` to focus first |
| `fill` | `fill <session-id> <target-id> <selector> <value>` | Set input/textarea value with synthetic events (works on React/Vue/Angular) |
| `select` | `select <session-id> <target-id> <selector> <value>` | Choose a `<select>` option by value |
| `scroll` | `scroll <session-id> <target-id>` | Scroll by `--x`/`--y` pixels or scroll `--selector` into view |

`fill` and `type_text` automatically de-tokenize PII tokens (e.g. `[EMAIL:a3f9b2]`) in tokenize anonymization mode — the real value is written to the DOM, never logged.

`click`, `fill`, and `select` update selector reliability counters in site knowledge. When a selector has a >30% failure rate over at least 5 uses, the response includes a `_warning` field.

---

## Diagnostics

| Tool | CLI | Description |
|------|-----|-------------|
| `get_network_log` | `get-network-log <session-id> <target-id>` | HTTP requests/responses captured for a tab |
| `get_console_log` | `get-console-log <session-id> <target-id>` | `console.*` output and uncaught exceptions |

### `get_network_log` parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `session_id` | string | Required |
| `target_id` | string | Required unless `all_tabs: true` |
| `url_pattern` | string | Substring or glob match against request URL |
| `method` | string | Filter by HTTP method (GET, POST, etc.) |
| `status_min` | integer | Min HTTP status (inclusive, e.g. 400) |
| `status_max` | integer | Max HTTP status (inclusive, e.g. 499) |
| `lookback_ms` | integer | Only return events from the last N milliseconds |
| `limit` | integer | Max entries (default 50, max 500) |
| `include_request_body` | bool | Include request body (default false) |
| `full_response` | bool | Return full response body without 2KB truncation |
| `all_tabs` | bool | Return events across all tabs in session |

---

## Snapshots & Tab State

| Tool | CLI | Description |
|------|-----|-------------|
| `save_snapshot` | `save-snapshot <session-id> <target-id>` | Save cookies + localStorage for an origin to encrypted DB |
| `restore_snapshot` | `restore-snapshot <session-id> <target-id> <origin>` | Restore a snapshot into the current tab |
| `list_snapshots` | `list-snapshots` | List saved snapshots (filter by `--profile`, `--all`) |
| `delete_snapshot` | `delete-snapshot <profile> <origin>` | Delete snapshots for a profile+origin |
| `save_tab_state` | `save-tab-state <session-id>` | Save all open tab URLs to DB |
| `restore_tab_state` | `restore-tab-state <session-id>` | Re-open previously saved tabs |

`restore_snapshot` accepts `from_profile` to restore a snapshot saved by a different profile. `save_snapshot` omit `origin` to capture cookies from all domains in the session.

---

## Session Checkpoints

Session checkpoints bundle tab state + snapshots into a single named save point.

| Tool | CLI | Description |
|------|-----|-------------|
| `save_session_checkpoint` | `save-session-checkpoint <session-id>` | Save all tabs + snapshots as a named checkpoint |
| `restore_session_checkpoint` | `restore-session-checkpoint <session-id> <checkpoint-id>` | Restore a checkpoint (closes existing tabs, re-opens saved ones) |
| `list_session_checkpoints` | `list-session-checkpoints <profile>` | List saved checkpoints for a profile, newest first |
| `delete_session_checkpoint` | `delete-session-checkpoint <profile> <checkpoint-id>` | Delete a checkpoint record |

`save_session_checkpoint` accepts an optional `name` param; if omitted it auto-names with the date.

---

## Key-Value Store

A persistent namespaced KV store, encrypted in `state.db`. Useful for persisting agent state across MCP restarts.

| Tool | CLI | Description |
|------|-----|-------------|
| `kv_set` | `kv-set <namespace> <key> <value>` | Store a string value |
| `kv_get` | `kv-get <namespace> <key>` | Retrieve a value (returns `null` if missing) |
| `kv_delete` | `kv-delete <namespace> <key>` | Delete a key |
| `kv_list` | `kv-list <namespace>` | List keys (optional `--prefix` filter, `--keys-only`) |
| `kv_clear` | `kv-clear <namespace>` | Delete all keys in a namespace |

---

## Site Intelligence

| Tool | CLI | Description |
|------|-----|-------------|
| `get_site_knowledge` | `get-site-knowledge <origin>` | What Pagerunner knows about a site: adapters, selector reliability, auth token kinds |
| `register_adapter` | `register-adapter` | Store an agent-written JS adapter for direct API calls |
| `call_site_api` | `call-site-api` | Execute a stored adapter in a browser tab |
| `generate_adapter` | `generate-adapter` | Auto-generate an adapter using Claude API (requires `ANTHROPIC_API_KEY`) |

See [[Site-Intelligence]] for full details and adapter examples.

---

## Video Recording

> **v0.8.0:** New tool category

| Tool | CLI | Description |
|------|-----|-------------|
| `start_recording` | `start-recording <session> <target>` | Start recording a tab as video (requires ffmpeg) |
| `stop_recording` | `stop-recording <session>` | Stop active recording, finalize video |
| `add_marker` | `add-marker <session> <label>` | Add timestamped annotation to active recording |
| `list_recordings` | `list-recordings` | List saved recordings (filter by `--profile`, `--flow`, `--tag`) |
| `get_recording` | `get-recording <id>` | Get recording details, path, markers |
| `delete_recording` | `delete-recording <id>` | Delete recording files and DB entry |
| `render_recording` | `render-recording <id>` | Render annotated video with overlays, zoom, window chrome |

### `start_recording` parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `session_id` | string | **Required.** Session to record |
| `target_id` | string | **Required.** Tab to record |
| `name` | string | Recording name |
| `flow` | string | Flow label for organization (e.g. `deploy-v2.3.1`) |
| `tags` | string[] | Tags for filtering |

### `render_recording` parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `recording_id` | string | **Required.** Recording to render |
| `with_overlays` | bool | Burn text overlays into video (default: true) |
| `position` | string | Overlay position: `top` or `bottom` |
| `font` | string | Font name (default: `Helvetica`) |
| `font_size` | int | Font size in points (default: `36`) |
| `text_color` | string | Text color (default: `white`) |
| `bg_color` | string | Background color with alpha (default: `#000000AA`) |
| `bar_height` | int | Overlay bar height in pixels (default: `120`) |

### Render pipeline

1. **Motion interpolation**: 10fps capture → 30fps via ffmpeg minterpolate
2. **Auto-zoom**: crop+scale at zoom keyframe timestamps
3. **Text overlays**: ImageMagick-generated PNGs overlaid via ffmpeg
4. **Window chrome**: gradient background + rounded corners + padding

### Requirements

- **ffmpeg** on PATH (for video encoding and rendering)
- **ImageMagick** (`magick` command) for text overlays and window chrome

---

## Error Response Format

All tools return a JSON object. On failure:

```json
{
  "ok": false,
  "error": "human-readable message",
  "error_type": "session_not_found",
  "recovery_hint": "Call open_session to start a new browser session, then retry with the new session_id."
}
```

| `error_type` | Meaning |
|--------------|---------|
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

---

## Semantic Metadata

All tool responses include optional metadata fields to prevent hallucination when interpreting ambiguous results:

| Field | Purpose |
|-------|---------|
| `_tool` | Name of the tool that produced the response |
| `_result_type` | Shape description of the result |
| `_hint` | Guidance for interpreting the result |
| `_warning` | Alert for ambiguous or potentially misread data |

Example: `evaluate` returning an unlabeled array `[25, 2]` includes `_warning: "Result is an array — field meanings cannot be inferred"`. Return labeled objects instead: `{views: 25, likes: 2}`.
