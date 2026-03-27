Pagerunner is an agent-first browser orchestration MCP server — giving AI agents full control of a real Chrome browser using your existing profiles, with all their cookies, saved passwords, and history.

## Contents

### [Installation & Setup](Installation-and-Setup)

- [Prerequisites](Installation-and-Setup#prerequisites)
- [Build from source](Installation-and-Setup#build-from-source)
  - [NER anonymization build (PERSON/ORG detection)](Installation-and-Setup#optional-ner-anonymization-personorg-detection)
- [Configure Chrome profiles](Installation-and-Setup#configure-chrome-profiles)
- [Connect to Claude Code](Installation-and-Setup#connect-to-claude-code)
- [Multi-session mode (daemon)](Installation-and-Setup#multi-session-mode-daemon)
- [Verify installation](Installation-and-Setup#verify-installation)

### [Tools Reference](Tools-Reference)

- [Session management](Tools-Reference#session-management) — `open_session`, `close_session`, `list_sessions`, `list_profiles`
- [Tab management](Tools-Reference#tab-management) — `list_tabs`, `new_tab`
- [Navigation](Tools-Reference#navigation) — `navigate`, `wait_for`
- [Content](Tools-Reference#content) — `get_content`, `screenshot`, `evaluate`
- [Diagnostics](Tools-Reference#diagnostics) — `get_network_log`, `get_console_log`
- [Interactions](Tools-Reference#interactions) — `click`, `type_text`, `fill`, `select`, `scroll`
- [KV store](Tools-Reference#kv-store) — `kv_set`, `kv_get`, `kv_delete`, `kv_list`, `kv_clear`
- [Snapshots](Tools-Reference#snapshots) — `save_snapshot`, `restore_snapshot`, `list_snapshots`, `delete_snapshot`
- [Tab state](Tools-Reference#tab-state) — `save_tab_state`, `restore_tab_state`
- [CLI-only commands](Tools-Reference#cli-only-commands)

### [Site Intelligence](Site-Intelligence)

- [What are adapters?](Site-Intelligence#adapters) — reusable JS functions that call site APIs using your session credentials
- [Registering adapters manually](Site-Intelligence#registering-adapters-manually-v040) — `register_adapter`
- [Generating adapters automatically](Site-Intelligence#generating-adapters-automatically-v050) — `generate_adapter` (requires `ANTHROPIC_API_KEY`)
- [Calling adapters](Site-Intelligence#calling-adapters) — `call_site_api`
- [Passive endpoint discovery](Site-Intelligence#passive-endpoint-discovery-v050) — network traffic → endpoint map with schema inference
- [Selector resilience](Site-Intelligence#selector-resilience-v050) — fallback to data-testid / aria-label / text
- [Adapter staleness detection](Site-Intelligence#adapter-staleness-detection-v050) — auto-regeneration when adapters break
- [Fragility warnings](Site-Intelligence#fragility-warnings) — selector health tracking

### [Anonymization Guide](Anonymization-Guide)

- [Enabling anonymization](Anonymization-Guide#enabling-anonymization)
- [Tokenize mode](Anonymization-Guide#tokenize-default) — replaces PII with reversible tokens
- [Redact mode](Anonymization-Guide#redact) — one-way replacement, no vault
- [Entity types](Anonymization-Guide#entity-types) — EMAIL, PHONE, CREDIT\_CARD, IBAN, SSN, IP, PERSON, ORG
- [Inline entity selection](Anonymization-Guide#inline-entity-selection)
- [Named profiles](Anonymization-Guide#named-profiles-configtoml) — per-domain config in config.toml
- [Screenshots in anonymization mode](Anonymization-Guide#screenshots-in-anonymization-mode)
- [Audit log](Anonymization-Guide#audit-log)

### [Security Model](Security-Model)

- [Network guard](Security-Model#network-guard) — allowed-domains per session
- [Navigation budget](Security-Model#navigation-budget)
- [Tool allowlists and blocklists](Security-Model#tool-allowlists-and-blocklists)
- [Content sanitization and prompt injection](Security-Model#content-sanitization-and-prompt-injection)
- [Audit log](Security-Model#audit-log)
- [Database encryption](Security-Model#database-encryption)
- [Reporting vulnerabilities](Security-Model#reporting-vulnerabilities)

## Quick links

- [README](https://github.com/Enreign/pagerunner#readme) — overview, features, architecture
- [CHANGELOG](https://github.com/Enreign/pagerunner/blob/main/CHANGELOG.md) — release history
- [CONTRIBUTING](https://github.com/Enreign/pagerunner/blob/main/CONTRIBUTING.md) — how to contribute
- [SECURITY](https://github.com/Enreign/pagerunner/blob/main/SECURITY.md) — reporting vulnerabilities
- [Issues](https://github.com/Enreign/pagerunner/issues) — bug reports and feature requests
