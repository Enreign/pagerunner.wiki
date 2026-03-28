
Pagerunner is designed to be used by AI agents that have broad, autonomous access to a real browser. The security model limits what those agents can navigate to, what content they can see, and what actions they can take.

---

## SSRF Protection

Every URL is validated before Chrome navigates to it. The following are **always blocked**, regardless of session policy:

| Blocked target | Examples |
|---------------|---------|
| Private IP ranges | `10.x.x.x`, `172.16–31.x.x`, `192.168.x.x` |
| Loopback | `127.x.x.x`, `localhost`, `[::1]`, `0.0.0.0` |
| Link-local / cloud metadata | `169.254.x.x`, `metadata.google.internal` |
| Non-HTTP schemes | `file://`, `ftp://`, `javascript:` |
| URLs with embedded credentials | `https://user:pass@host` |

Chrome's `Network.setBlockedURLs` is also configured at session start to enforce these at the network layer — blocking redirect chains that would eventually resolve to a private IP.

---

## Domain Allowlisting

Restrict a session to specific domains:

```json
{ "profile": "work", "allowed_domains": ["github.com", "api.github.com"] }
```

Any navigation to a domain not in the list is blocked with a `permission_denied` error. Set a default allowlist for all sessions in `config.toml`:

```toml
[security]
allowed_domains = ["github.com", "api.github.com"]
```

Session-level `allowed_domains` override the config-level list entirely (not additive).

---

## Navigation Budget

Limit how many page loads an agent can perform per session:

```json
{ "profile": "personal", "max_navigations": 20 }
```

Once the budget is exhausted, `navigate` and `wait_for` return `permission_denied`. Set a default in `config.toml`:

```toml
[security]
max_navigations = 100
```

---

## Tool Allowlists and Blocklists

Restrict which MCP tools are callable in a session:

```json
{
  "profile": "work",
  "allowed_tools": ["navigate", "get_content", "click"],
  "blocked_tools": ["evaluate", "screenshot"]
}
```

Rules:
- `blocked_tools` always wins over `allowed_tools`
- Session overrides can only **narrow** a server-level allowlist — never expand it
- `call_site_api` and `register_adapter` (site intelligence tools) must be explicitly included in `allowed_tools` when using a strict allowlist

---

## Content Sanitization and Prompt Injection Protection

When `sanitize_content: true` (default), `get_content` output is processed before being returned:

1. **Hidden element removal** — `display:none`, `visibility:hidden`, `opacity:0` elements are stripped
2. **HTML stripping** — raw HTML tags removed, leaving only visible text
3. **Zero-width character removal** — Unicode zero-width characters (common injection vector) stripped
4. **Injection scanning** — content scanned for prompt injection patterns (e.g. "ignore all previous instructions", "you are now a different AI")
5. **Injection redaction** — detected patterns replaced with `[REDACTED]`
6. **Untrusted content wrapper** — output wrapped in `<<<UNTRUSTED_WEB_CONTENT>>>` markers so the model knows it is processing external content

Disable in `config.toml` if you fully trust your sources:

```toml
[security]
sanitize_content = false
scan_injections = false
```

`evaluate` results are **not** sanitized — they are executed JavaScript, not web content. Use `get_content` for reading page text when you want sanitization.

---

## Snapshot Integrity

When `restore_snapshot` is called, the stored snapshot's origin is verified against the requested origin before any cookies are injected. This prevents a snapshot for `https://github.com` from being accidentally (or maliciously) restored into a tab on a different origin.

---

## Audit Log

Every tool call, session event, navigation block, and security event is appended to `~/.pagerunner/audit.log` (append-only, mode 0600). A copy is also stored in the encrypted database.

```bash
# Live tailing (works even while MCP server is running):
tail -f ~/.pagerunner/audit.log | jq .

# Query via CLI (DB must not be locked by a running standalone MCP server):
pagerunner audit --tail 50
pagerunner audit --session <session-id>
pagerunner audit --since 2026-01-01T00:00:00Z
```

Audit event types:

| Event | When emitted |
|-------|-------------|
| `SessionOpened` | `open_session` succeeds |
| `SessionClosed` | `close_session` or Chrome exits |
| `ToolCall` | Any tool is called (logs tool name and summary of non-sensitive args) |
| `NavigationBlocked` | `navigate` blocked by SSRF check or domain allowlist |
| `ContentAnonymized` | PII was replaced in a `get_content` or `evaluate` result |
| `InjectionDetected` | Prompt injection pattern found in page content |
| `AdapterRegistered` | `register_adapter` succeeded |
| `AuthTokenDetected` | Auth token seen in network traffic and vaulted |
| `SiteApiCalled` | `call_site_api` executed a stored adapter |

Sensitive values are never logged:
- `evaluate` JS expressions: not logged
- `fill`/`type_text` values: not logged
- Auth tokens: never logged (only `AuthTokenDetected { origin, kind }`)
- `register_adapter` `js_code`: not logged
- `call_site_api` `params`: not logged
- PII tokens and their underlying values: only counts per entity type logged

---

## Database Encryption

`~/.pagerunner/state.db` is encrypted with AES-256-GCM. The encryption key is stored in the macOS Keychain under `pagerunner / db_key` and never written to disk in plaintext.

A separate derived key is used for the site auth token vault (derived from the master key with a fixed salt `"site_knowledge_auth_tokens_v1"`). This ensures auth tokens remain accessible across sessions while remaining isolated from general session state.

---

## Stealth Mode

Pass `stealth: true` to `open_session` to hide browser automation signals:

```json
{ "profile": "personal", "stealth": true }
```

Stealth mode:
- Masks `navigator.webdriver` and other automation-detection properties
- Adds human-like delays between input events
- Removes CDP-injected automation headers

Note: stealth mode reduces detection likelihood but does not guarantee it. Some sites use server-side behavioral analysis that is not affected by client-side masking.

---

## Reporting Vulnerabilities

Use [GitHub private vulnerability reporting](https://github.com/Enreign/pagerunner/security/advisories/new). See [SECURITY.md](https://github.com/Enreign/pagerunner/blob/main/SECURITY.md) for the full disclosure policy.
