# Security Model

Pagerunner is designed to be used by AI agents that have broad, autonomous access to a real browser. The security model limits what those agents can do and what they can see.

## Network guard

Every URL is validated before Chrome navigates to it. The following are always blocked regardless of policy:

- Private IP ranges: `10.x.x.x`, `172.16-31.x.x`, `192.168.x.x`
- Loopback: `127.x.x.x`, `localhost`, `[::1]`, `0.0.0.0`
- Link-local / cloud metadata: `169.254.x.x`, `metadata.google.internal`
- Non-HTTP schemes: `file://`, `ftp://`, etc.
- URLs with embedded credentials: `https://user:pass@host`

Chrome's `Network.setBlockedURLs` is configured at session start to enforce these at the network layer too, blocking redirect chains to private IPs.

### Domain allowlist

Restrict a session to specific domains:

```json
{ "profile": "work", "allowed_domains": ["github.com", "api.github.com"] }
```

You can also set a default allowlist in `config.toml`:

```toml
[security]
allowed_domains = ["github.com"]
```

## Navigation budget

Limit how many page loads an agent can perform in a session:

```json
{ "profile": "personal", "max_navigations": 20 }
```

## Tool allowlists and blocklists

Restrict which MCP tools are available in a session:

```json
{
  "profile": "work",
  "allowed_tools": ["navigate", "get_content", "click"],
  "blocked_tools": ["evaluate"]
}
```

Rules:
- `blocked_tools` always wins over `allowed_tools`
- Session overrides can only **narrow** the server-level allowlist, never expand it
- Global defaults can be set in `config.toml` under `[security]`

## Content sanitization and prompt injection

When `sanitize_content: true` (default), `get_content` output is cleaned:

1. **HTML stripping** — hidden elements, scripts, styles are removed
2. **Injection scanning** — content is scanned for prompt injection patterns (e.g. "ignore all previous instructions")
3. **Redaction** — detected injection text is replaced with `[REDACTED]`
4. **Untrusted wrapper** — output is wrapped with `--- UNTRUSTED_WEB_CONTENT ---` markers

Disable in config if you trust your sources:

```toml
[security]
sanitize_content = false
scan_injections = false
```

## Audit log

Every tool call, session open/close, navigation, and security event is appended to `~/.pagerunner/audit.log` (append-only, mode 0600):

```bash
tail -f ~/.pagerunner/audit.log | jq .
```

Query via CLI:

```bash
pagerunner audit --tail 50
pagerunner audit --session <id>
pagerunner audit --since 2026-01-01T00:00:00Z
```

Audit events include: `SessionOpened`, `SessionClosed`, `ToolCall`, `NavigationBlocked`, `ContentAnonymized`, `InjectionDetected`.

## Database encryption

`~/.pagerunner/state.db` is encrypted with AES-256-GCM. The encryption key is stored in the macOS Keychain and never written to disk in plaintext.

## Reporting vulnerabilities

Use [GitHub private vulnerability reporting](https://github.com/Enreign/pagerunner/security/advisories/new). See [SECURITY.md](https://github.com/Enreign/pagerunner/blob/main/SECURITY.md) for the full policy.
