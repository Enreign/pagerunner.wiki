
> This page has been superseded by [[Security]], which covers the full security model for v0.5.0. The content below is preserved for reference.

---

See [[Security]] for the complete security model including SSRF protection, audit log events, site intelligence threat model, and stealth mode.

## Network Guard

Private IPs, loopback, `file://`, `javascript:`, and embedded-credential URLs are always blocked. Chrome's `Network.setBlockedURLs` enforces this at the network layer too.

## Domain Allowlist

```json
{ "profile": "work", "allowed_domains": ["github.com", "api.github.com"] }
```

## Navigation Budget

```json
{ "profile": "personal", "max_navigations": 20 }
```

## Tool Allowlists and Blocklists

```json
{
  "allowed_tools": ["navigate", "get_content", "click"],
  "blocked_tools": ["evaluate"]
}
```

`blocked_tools` always wins. Session overrides can only narrow the server-level allowlist.

## Content Sanitization and Prompt Injection

`get_content` strips hidden elements, HTML, zero-width chars, and scans for injection patterns. Output wrapped in `<<<UNTRUSTED_WEB_CONTENT>>>` markers.

## Audit Log

```bash
tail -f ~/.pagerunner/audit.log | jq .
pagerunner audit --tail 50
```

## Database Encryption

AES-256-GCM. Key in macOS Keychain under `pagerunner / db_key`.

## Reporting Vulnerabilities

[GitHub private vulnerability reporting](https://github.com/Enreign/pagerunner/security/advisories/new)
