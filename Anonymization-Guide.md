
> This page has been superseded by [[Anonymization]], which covers all anonymization features for v0.5.0. The content below is preserved for reference.

---

Pagerunner can automatically strip PII from all content returned to the AI agent. See [[Anonymization]] for the full guide including named profiles, custom patterns, NER setup, and de-tokenization.

## Quick Start

```bash
pagerunner open-session personal --anonymize
```

```json
{ "profile": "personal", "anonymize": true }
```

## Modes

- **tokenize** (default) — replaces PII with reversible tokens like `[EMAIL:a3f9b2]`; pass tokens back to `fill`/`type_text` for automatic de-tokenization
- **redact** — one-way replacement with `[EMAIL]`; no vault, no de-tokenization

## Entity Types

Default: EMAIL, PHONE, CREDIT_CARD, IBAN, SSN, IP

With `--features ner` build + model: also PERSON, ORG

## Named Profiles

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

```json
{ "profile": "work", "anonymize": true, "anonymization_profile": "jira-work" }
```

## Screenshots

Screenshots are blocked in anonymization mode.

## Audit Log

`ContentAnonymized` events log entity type counts only — no values, no tokens.
