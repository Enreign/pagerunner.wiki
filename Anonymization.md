
Pagerunner can automatically strip PII from all content before it reaches the AI agent. This lets you use AI agents on pages containing sensitive data — employee records, customer information, financial data — without exposing that data to the model.

---

## Enabling Anonymization

Pass `anonymize: true` when opening a session:

```bash
pagerunner open-session personal --anonymize
```

Via MCP:

```json
{ "profile": "personal", "anonymize": true }
```

When anonymization is enabled:
- `get_content` and `evaluate` results have PII replaced before returning
- `fill` and `type_text` accept PII tokens and de-tokenize them before writing to the DOM
- Screenshots are **blocked** (images cannot be pattern-matched for PII)

---

## Modes

### Tokenize (default)

Replaces PII with stable, reversible tokens like `[EMAIL:a3f9b2]`. Tokens are stored in an encrypted session vault. When you pass a token back to `fill` or `type_text`, Pagerunner automatically writes the real value to the DOM — the agent never sees the raw PII.

```json
{ "profile": "personal", "anonymize": true }
// or explicitly:
{ "profile": "personal", "anonymize": true, "anonymization_mode": "tokenize" }
```

Example:

```
Page content returned to agent:
  "Contact [EMAIL:a3f9b2] for support."

Agent calls fill with the token:
  fill(session, target, "#reply-to", "[EMAIL:a3f9b2]")

Pagerunner writes the real address to the DOM:
  "#reply-to" now contains "alice@example.com"
```

### Redact

Replaces PII with type labels like `[EMAIL]` — one-way, no vault. Use this when you only need to read content and will never write values back.

```json
{ "profile": "personal", "anonymize": true, "anonymization_mode": "redact" }
```

Attempting to `fill` or `type_text` with a token-shaped value in redact mode returns an error.

---

## Entity Types

### Regex-based (always available)

| Entity | Example |
|--------|---------|
| `EMAIL` | alice@example.com |
| `PHONE` | +1 555-867-5309 |
| `CREDIT_CARD` | 4111 1111 1111 1111 |
| `IBAN` | GB29 NWBK 6016 1331 9268 19 |
| `SSN` | 123-45-6789 |
| `IP` | 192.168.1.1 |

### NER-based (requires `--features ner` build + model)

| Entity | Example |
|--------|---------|
| `PERSON` | Alice Smith |
| `ORG` | Acme Corporation |

When compiled with `--features ner` and the model is downloaded, enabling `anonymize: true` adds PERSON and ORG detection automatically.

---

## Three Ways to Configure Anonymization

### 1. Default (simplest)

```json
{ "profile": "personal", "anonymize": true }
```

Uses tokenize mode with all regex entities (plus PERSON/ORG if NER build).

### 2. Inline entity selection

Override which entities to detect for a specific session:

```json
{
  "profile": "personal",
  "anonymize": true,
  "anonymization_entities": ["EMAIL", "PHONE"],
  "anonymization_mode": "tokenize"
}
```

Inline params and named profile are mutually exclusive.

### 3. Named profile

Define reusable profiles in `~/.pagerunner/config.toml` and reference by name:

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

---

## Custom Patterns

Add your own regex-based patterns to a named anonymization profile:

```toml
custom_patterns = [
  { name = "JIRA_CODE", pattern = "(?:PROJ|INFRA)-\\d+" },
  { name = "EMPLOYEE_ID", pattern = "EMP-\\d{6}" },
]
```

Custom patterns are tokenized (in tokenize mode) or redacted (in redact mode) like built-in entities. The token format is `[JIRA_CODE:a3f9b2]`.

---

## NER Setup

NER detects PERSON and ORG names using a local ONNX model. It runs entirely on-device — no data is sent to external services.

```bash
# Build with NER support:
cargo build --release --features ner

# Download the model (~65 MB):
pagerunner download-model
```

The model is stored at `~/.pagerunner/models/ner.onnx`.

Disable NER globally without recompiling:

```toml
# ~/.pagerunner/config.toml
[ner]
enabled = false
```

---

## De-tokenization in fill and type_text

In tokenize mode, the session vault maps tokens to real values. When an agent passes a token to `fill` or `type_text`, Pagerunner:

1. Detects that the value is token-shaped (e.g. `[EMAIL:a3f9b2]`)
2. Looks up the real value in the encrypted session vault
3. Writes the real value to the DOM
4. Never logs the real value — only the token appears in the audit event

This allows agents to fill forms on behalf of users without the agent ever processing the raw PII.

---

## Screenshots in Anonymization Mode

Screenshots are blocked when `anonymize: true` is set. The `screenshot` tool returns an error:

```json
{
  "ok": false,
  "error": "Screenshots are blocked in anonymization mode",
  "error_type": "permission_denied"
}
```

If you need screenshots of a page without PII, open a separate non-anonymized session.

---

## Audit Log

Every anonymization event records entity type counts (not values or tokens) to `~/.pagerunner/audit.log`:

```json
{
  "event": "ContentAnonymized",
  "session_id": "abc123",
  "entities": { "EMAIL": 2, "PHONE": 1 },
  "timestamp": "2026-03-28T10:00:00Z"
}
```

No PII values are ever written to the audit log, and tokens are not recorded — only the count per entity type.
