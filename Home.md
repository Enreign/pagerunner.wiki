Pagerunner is a Chrome browser automation MCP server for AI agents. It drives a real Chrome instance via the Chrome DevTools Protocol (CDP), using your existing Chrome profiles — complete with cookies, saved passwords, and browsing history.

Connect it to Claude Code (or any MCP-compatible client) and your agent can navigate, click, fill forms, take screenshots, run JavaScript, and interact with authenticated web apps without manual login.

**Current version: v0.8.0**

---

## Key Features

| Feature | Description |
|---------|-------------|
| **46 MCP tools** | Session management, navigation, interactions, snapshots, KV store, network log, site intelligence, video recording |
| **Real Chrome profiles** | Uses your actual cookies and saved passwords — no re-authentication needed |
| **PII anonymization** | Tokenize or redact EMAIL, PHONE, CREDIT_CARD, SSN, IBAN, IP — plus PERSON/ORG via NER |
| **Security layer** | SSRF protection, domain allowlisting, prompt injection sanitization, audit log |
| **Session persistence** | Chrome survives daemon restarts — auto-reattach via TCP transport, periodic auto-checkpoints |
| **Crash recovery** | Auto-respawn Chrome on crash, restore checkpoint, preserve session ID |
| **Sleep/wake resilience** | Pre-sleep checkpoints, post-wake CDP reconnection (macOS IOKit) |
| **Daemon mode** | Share one browser state across multiple Claude Code windows |
| **Site intelligence** | JS adapters for direct API calls, auth token detection, selector stability tracking |
| **Session checkpoints** | Save and restore complete browser state (tabs + cookies + localStorage) |
| **Network + console log** | Inspect HTTP requests and JS console output in any tab |
| **Video recording** | Record browser sessions as MP4 with auto-zoom, cursor tracking, markers, and polished rendering |
| **macOS menu bar app** | Native Swift companion — manage sessions without touching the terminal |

---

## Quick Start

```bash
# Install (Homebrew — easiest)
brew tap enreign/pagerunner && brew install pagerunner

# Auto-detect Chrome profiles and write config
pagerunner init

# Register with Claude Code
claude mcp add pagerunner "$(which pagerunner)" mcp
```

See [[Installation]] for all install options and full setup instructions.

---

## Wiki Pages

| Page | What it covers |
|------|---------------|
| [[Installation]] | Prerequisites, install options, config setup, Claude Code integration, daemon service |
| [[MCP-Tools-Reference]] | All 38 MCP tools with descriptions and key parameters |
| [[CLI-Reference]] | All CLI subcommands with usage examples |
| [[Configuration]] | `config.toml` format, Chrome profiles (personal + agent kinds), anonymization profiles, NER config |
| [[Site-Intelligence]] | Adapters, `call_site_api`, `register_adapter`, `generate_adapter`, auth token detection, selector stability |
| [[macOS-Menu-Bar]] | Native menu bar app — install, features, session control, checkpoint management |
| [[Anonymization]] | PII tokenize/redact modes, entities, named profiles, NER, de-tokenization |
| [[Security]] | SSRF protection, domain allowlisting, audit log, prompt injection protection |

---

## Architecture at a Glance

```
Claude Code / MCP client
        │  stdio (JSON-RPC)
        ▼
  pagerunner mcp
        │
        ├── state.db (encrypted ReDB) — sessions, KV, snapshots, site knowledge
        ├── audit.log — append-only JSON-lines (mode 0600)
        │
        └── Chrome (CDP over WebSocket)
               └── your real profile — cookies, passwords, history
```

The binary exposes the same functionality via both the MCP protocol and direct CLI subcommands. Every MCP tool has a matching CLI equivalent — useful for scripting, testing, and debugging outside an agent session.

---

## Quick Links

- [README](https://github.com/Enreign/pagerunner#readme) — overview, features, example session
- [CHANGELOG](https://github.com/Enreign/pagerunner/blob/main/CHANGELOG.md) — release history
- [Issues](https://github.com/Enreign/pagerunner/issues) — bug reports and feature requests
- [SECURITY.md](https://github.com/Enreign/pagerunner/blob/main/SECURITY.md) — vulnerability reporting

---

## Legal & Responsible Use

Pagerunner automates a browser you own, using your own credentials. You are responsible for complying with the Terms of Service of any website you automate, applicable data protection laws (GDPR, CCPA), and authorized-access requirements.

Use `anonymize: true` for any workflow that processes personal data belonging to other people. See [DISCLAIMER.md](https://github.com/Enreign/pagerunner/blob/main/DISCLAIMER.md) for the full legal disclaimer.
