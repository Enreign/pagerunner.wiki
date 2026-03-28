
The site intelligence tier adds a persistent learning layer on top of raw browser automation. Pagerunner remembers which CSS selectors work reliably, vaults auth tokens it sees in network traffic, and lets agents store JavaScript adapters that call site APIs directly — bypassing the DOM entirely for faster, more stable interactions.

All site knowledge is stored in the encrypted `site_knowledge` table in `~/.pagerunner/state.db`, keyed by origin (e.g. `https://linear.app`). Entries expire 90 days after the last write.

---

## Overview

| Capability | What it does |
|-----------|--------------|
| **JS adapters** | Store `fetch()`-based functions that call a site's API directly, without DOM interaction |
| **Seed adapters** | Built-in trusted adapters for GitHub, Linear, Jira, Notion, Gmail |
| **Auth token detection** | Automatically vaults Bearer/API-key tokens seen in network traffic |
| **Selector stability** | Tracks success/failure rates for CSS selectors; warns when one becomes fragile |
| **Schema inference** | `get_site_knowledge` returns what Pagerunner has learned about any origin |

---

## JS Adapters

### Why adapters?

DOM-based interactions break when UIs change. Many sites have stable internal APIs that can be called directly from the browser tab using `fetch()`. Adapters capture these API calls once, store them, and let agents reuse them reliably.

### How adapters work

An adapter is a JavaScript function body that receives two arguments:
- `params` — a JSON object passed by the agent at call time
- `session` — read-only context: `{ origin: string }`

The adapter runs inside the browser tab via `AsyncFunction`, which means it inherits the tab's cookies and auth tokens automatically — no credentials need to be passed.

Example adapter body (stored as `js_code`):

```js
const res = await fetch('https://api.linear.app/graphql', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    query: `mutation CreateComment($issueId: String!, $body: String!) {
      commentCreate(input: { issueId: $issueId, body: $body }) {
        success comment { id createdAt }
      }
    }`,
    variables: { issueId: params.issue_id, body: params.body }
  })
});
return res.json();
```

---

## `get_site_knowledge`

Returns everything Pagerunner knows about an origin: adapters, selector reliability scores, and detected auth token kinds.

```bash
pagerunner get-site-knowledge https://linear.app
```

Returns:
- **Adapters** — name, description, `js_code` (wrapped in `<<<ADAPTER_CODE>>>` markers), `trusted`, usage stats
- **Selectors** — sorted by reliability score (`successes / total`) descending, with failure counts
- **Auth tokens** — token kinds detected (e.g. `bearer`) and vault refs — never raw values

Returns `null` (not an error) if no entry exists for the origin.

---

## `register_adapter`

Store an agent-written adapter for an origin.

```bash
pagerunner register-adapter \
  --origin https://linear.app \
  --name create-comment \
  --description "Create a comment on a Linear issue" \
  --js-code "$(cat adapter.js)"
```

Via MCP:

```json
{
  "origin": "https://linear.app",
  "name": "create-comment",
  "description": "Create a comment on a Linear issue",
  "js_code": "const res = await fetch(...); return res.json();",
  "params_schema": {
    "type": "object",
    "properties": {
      "issue_id": { "type": "string" },
      "body": { "type": "string" }
    },
    "required": ["issue_id", "body"]
  }
}
```

Limits: `js_code` max 64 KB, `name` max 128 characters, `description` max 1 KB.

`params_schema` is stored as documentation — it is not validated at runtime.

Trusted seed adapters cannot be overwritten. Use a different name to register a custom variant.

---

## `call_site_api`

Execute a stored adapter in a browser tab.

```bash
pagerunner call-site-api $SESSION $TAB \
  --origin https://linear.app \
  --name create-comment \
  --params '{"issue_id":"LNY-42","body":"Looks good!"}'
```

Security checks (all must pass before execution):

1. **Tool permission** — `call_site_api` must be permitted in this session
2. **Origin match** — the tab's current origin must match the adapter's registered origin
3. **Allowed domains** — if the session has `allowed_domains`, the adapter's origin must match
4. **Timeout** — 30-second hard cap
5. **Anonymization** — if enabled, result passes through the PII pipeline
6. **Prompt injection** — result is wrapped in `<<<UNTRUSTED_WEB_CONTENT>>>` markers

---

## `generate_adapter`

Automatically generate an adapter using Claude, based on observed network traffic.

```bash
ANTHROPIC_API_KEY=sk-... pagerunner generate-adapter \
  --origin https://linear.app \
  --name create-issue \
  --description "Create a new Linear issue with title and description"
```

Requires:
- `ANTHROPIC_API_KEY` environment variable
- An active session on the origin with recent network traffic (use `get_network_log` to confirm)

The generated adapter is stored immediately and available via `call_site_api`.

**Workflow:** navigate to the site, perform the action manually once while Pagerunner captures the network log, then call `generate_adapter` to produce a reusable adapter from the observed API call.

---

## Seed Adapters

Seed adapters are compiled into the binary (`src/adapters/`), marked `trusted: true`, and cannot be overwritten. They are loaded on first use for their origin.

| Site | Adapters |
|------|----------|
| GitHub | `list-issues`, `create-issue`, `search-issues` |
| Linear | `create-issue`, `create-comment`, `update-status` |
| Jira | `create-issue`, `transition-issue` |
| Notion | `create-page`, `append-block` |
| Gmail | `list-messages`, `get-message` |

Use `get_site_knowledge` to inspect the full adapter list and their schemas for any of these origins.

---

## Auth Token Detection

Pagerunner automatically detects auth tokens in network traffic and vaults them — before the event is written to the network log ring buffer.

| Detected pattern | Kind stored |
|-----------------|-------------|
| `Authorization: Bearer <token>` | `bearer` |
| `Authorization: Basic <base64>` | `basic` |
| `X-API-Key: <value>` or `X-Auth-Token: <value>` | `api_key` |
| `Cookie:` containing `session=`, `token=`, or `auth=` | `session_cookie` |

Raw token values are never stored in the ring buffer, audit log, or tool responses. `get_site_knowledge` returns only vault refs (e.g. `"site_vault:a3f9b2"`).

If a token for the same `(origin, kind)` already exists, it is overwritten — handling token rotation automatically.

Audit event: `AuthTokenDetected { origin, kind }` — no value, no ref.

---

## Selector Stability Tracking

Every `click`, `fill`, and `select` call updates per-selector success/failure counters in site knowledge, keyed by the tab's current origin.

- **On success:** `successes += 1`, `last_seen = now`
- **On failure** (element not found, timeout): `failures += 1`, `last_seen = now`

When a selector has a failure rate above 30% and has been used at least 5 times, the tool response includes:

```json
{
  "_warning": "Selector '.submit-btn' has a 40% failure rate (8/20 uses) on https://linear.app — consider finding a more stable selector",
  "_hint": "Use get_site_knowledge('https://linear.app') to see alternative selectors with better reliability"
}
```

`get_site_knowledge` returns selectors sorted by reliability score (highest first), so agents can pick the most reliable option for a site.

---

## TTL and Pruning

| Rule | Deadline |
|------|---------|
| Entire site knowledge entry | 90 days after `last_updated` |
| Adapter never called (`last_used == 0`) | 30 days from registration |

Pruning is lazy — expired entries are removed when read (`get_site_knowledge`, `call_site_api`), not by a background task.

---

## Threat Model

| Threat | Mitigation |
|--------|-----------|
| Raw auth tokens in logs | Encrypted at network ingestion; vault refs only in DB and responses |
| Adapter running on wrong origin | Origin-vs-tab check before execution |
| Adapter bypassing allowed_domains | Allowed-domains check on adapter origin |
| Arbitrary outbound fetches from adapter | Same trust level as `evaluate()` — explicitly documented |
| Prompt injection via adapter result | `<<<UNTRUSTED_WEB_CONTENT>>>` wrapping |
| Prompt injection via adapter code | `js_code` individually wrapped in `<<<ADAPTER_CODE>>>` in `get_site_knowledge` |
| Seed adapter tampering | Compiled into binary; `trusted: true` blocks `register_adapter` overwrite |
| Hung adapter | 30-second hard timeout |
| Oversized entries | Selector cap 2 KB; adapter code cap 64 KB; name cap 128 chars |
| Sensitive data in audit log | `js_code` and `params` never logged |
