# Anonymization Guide

Pagerunner can automatically strip PII from all content it returns to the AI agent — before any text ever leaves the browser. This lets you use AI agents on pages containing sensitive data without exposing that data to the model.

## Enabling anonymization

Pass `anonymize: true` when opening a session:

```bash
pagerunner open-session personal --anonymize
```

Or via MCP:

```json
{ "profile": "personal", "anonymize": true }
```

## Modes

### Tokenize (default)

Replaces PII with stable tokens like `[EMAIL:a3f9b2]`. Tokens are stored in an encrypted session vault. When you pass a token back to `fill` or `type_text`, Pagerunner automatically de-tokenizes it before writing to the DOM — so the AI can fill in a form with a user's email without ever seeing the actual address.

### Redact

Replaces PII with type labels like `[EMAIL]` (no vault, one-way). Useful when you only need to read content and don't need to write values back.

```json
{ "profile": "personal", "anonymize": true, "anonymization_mode": "redact" }
```

## Entity types

Default entities detected (regex-based, always available):

| Entity | Example |
|--------|---------|
| `EMAIL` | alice@example.com |
| `PHONE` | 555-867-5309 |
| `CREDIT_CARD` | 4111 1111 1111 1111 |
| `IBAN` | GB29 NWBK 6016 1331 9268 19 |
| `SSN` | 123-45-6789 |
| `IP` | 192.168.1.1 |

With `--features ner` build + model downloaded:

| Entity | Example |
|--------|---------|
| `PERSON` | Alice Smith |
| `ORG` | Acme Corporation |

## Inline entity selection

Override which entities to detect for a specific session:

```json
{
  "profile": "personal",
  "anonymize": true,
  "anonymization_entities": ["EMAIL", "PHONE"],
  "anonymization_mode": "tokenize"
}
```

## Named profiles (config.toml)

Define reusable anonymization profiles in your config:

```toml
[[anonymization.profiles]]
name = "jira-work"
domains = ["jira.acme.com", "*.atlassian.net"]
mode = "tokenize"
entities = ["EMAIL", "PHONE", "CREDIT_CARD"]
custom_patterns = [
  { name = "JIRA_CODE", pattern = "(?:PROJ|INFRA)-\\d+" },
]
```

Use by name:

```json
{ "profile": "work", "anonymize": true, "anonymization_profile": "jira-work" }
```

> Named profile and inline `anonymization_entities`/`anonymization_mode` are mutually exclusive.

## Screenshots in anonymization mode

Screenshots are blocked when `anonymize: true` — images can contain PII that can't be pattern-matched. If you need screenshots, open a separate non-anonymized session.

## Audit log

Every anonymization event records entity type counts (not values or tokens) to `~/.pagerunner/audit.log`:

```json
{"event":"ContentAnonymized","entities":{"EMAIL":2,"PHONE":1},"session_id":"..."}
```
