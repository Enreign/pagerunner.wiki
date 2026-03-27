Site intelligence is pagerunner's persistent learning layer — it remembers what works on a given site across sessions and lets agents interact with site APIs directly, bypassing the DOM entirely for fast, reliable automation.

Introduced in **v0.4.0** (site intelligence tier) and extended in **v0.5.0** (auto-expansion pipeline).

---

## Overview

Traditional browser automation drives every action through the DOM: find an element, click it, read the result. This is fragile — selectors break when UIs change — and slow compared to calling a site's own API directly.

Site intelligence adds three capabilities:

1. **Adapters** — reusable JavaScript functions that call a site's API using the browser session's credentials. Write once, call many times.
2. **Passive endpoint discovery** (v0.5.0) — every completed network request is observed and classified. pagerunner builds a map of the site's API shape automatically.
3. **Selector resilience** (v0.5.0) — when a CSS selector fails, `click`/`fill`/`select` automatically try `data-testid`, `aria-label`, and text-content alternatives before giving up.

---

## Site knowledge store

pagerunner maintains a per-origin knowledge store in the encrypted `~/.pagerunner/state.db`. Data is keyed by origin (e.g. `https://linear.app`) and persists across sessions.

Each entry holds:
- **Adapters** — named JS function bodies with descriptions, schemas, and usage stats
- **Selectors** — cumulative success/failure counts per CSS selector
- **Auth tokens** — vault references to detected auth tokens (never raw values)
- **Endpoints** (v0.5.0) — observed API endpoints with path patterns, API kind, CRUD classification, and inferred JSON Schema

View the current knowledge for a site:

```bash
pagerunner get-site-knowledge https://linear.app
```

---

## Adapters

### What an adapter is

An adapter is a named JavaScript function body that runs inside the browser session. It has access to `fetch()` with the session's full cookie jar and auth headers — so it can call authenticated APIs as the logged-in user.

```javascript
// Example adapter: "list_issues"
const resp = await fetch('/api/issues?' + new URLSearchParams({ teamId: params.team_id }));
if (!resp.ok) throw new Error('HTTP ' + resp.status);
const data = await resp.json();
return data.nodes ?? data;
```

Adapters receive two arguments:
- `params` — the object passed by the caller
- `session` — `{ origin: "https://..." }` (the site origin)

### Seed adapters

Some sites ship with built-in ("seed") adapters. Seed adapters are loaded automatically when you first call `get_site_knowledge` or `call_site_api` for a known origin. They are marked `trusted: true` and cannot be overwritten by `register_adapter`.

### Registering adapters manually (v0.4.0+)

Use `register_adapter` to store an adapter you wrote yourself:

```bash
pagerunner register-adapter https://linear.app list_issues \
  "List issues for a team" \
  'const resp = await fetch("/api/issues?teamId=" + params.team_id);
   if (!resp.ok) throw new Error("HTTP " + resp.status);
   return (await resp.json()).nodes;'
```

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| `origin` | string | Site origin, e.g. `https://linear.app` |
| `name` | string | Adapter name, unique per origin |
| `description` | string | Human-readable description shown to the agent |
| `js_code` | string | JS function body (max 64 KB) |

### Generating adapters automatically (v0.5.0+)

With `ANTHROPIC_API_KEY` set, pagerunner can generate an adapter for you using observed endpoint knowledge:

```bash
# Browse normally first — let pagerunner observe network traffic
pagerunner navigate $SESSION $TAB https://linear.app/team/ENG/issues
pagerunner wait-for $SESSION $TAB --selector ".issue-list"

# Generate an adapter from what was observed
pagerunner generate-adapter https://linear.app list_issues \
  --description "List issues for a team"
```

The generated adapter is stored immediately and is callable via `call_site_api`. Under the hood:
1. pagerunner builds a prompt containing the origin, all observed endpoints (with API kind, CRUD classification, and schema), and existing adapters
2. Sends to `claude-sonnet-4-6`
3. Stores the returned function body as a new adapter

The more the site is used before calling `generate-adapter`, the better the endpoint map and the higher-quality the generated adapter.

### Calling adapters

```bash
pagerunner call-site-api <session-id> <target-id> https://linear.app list_issues \
  --params '{"team_id": "ENG"}'
```

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| `session_id` | string | Active session ID |
| `target_id` | string | Tab target ID |
| `origin` | string | Site origin |
| `name` | string | Adapter name |
| `params` | object | Passed to the adapter as `params` |

The adapter executes in the tab's JavaScript context, with the session's credentials available via `fetch()`.

---

## Passive endpoint discovery (v0.5.0)

Every network request completed in a pagerunner session is automatically observed and classified:

| What's captured | Details |
|----------------|---------|
| **Path pattern** | `/users/42` → `/users/{id}` — numeric IDs, UUIDs, hex IDs, project codes (e.g. `ABC-123`) all normalized |
| **API kind** | REST (default), GraphQL (body has `query`/`mutation`), tRPC (`/trpc/` in path) |
| **CRUD operation** | `GET /users` → GetList, `GET /users/{id}` → GetItem, `POST` → Create, `PUT`/`PATCH` → Update, `DELETE` → Delete |
| **JSON Schema** | Inferred from response bodies; merged across observations with confidence tracking |
| **Schema confidence** | Provisional (1–2 observations) → Likely (3–5) → Confirmed (6+) |

Static assets (`.js`, `.css`, images, fonts) and known CDN paths are skipped automatically.

View what was discovered:

```bash
pagerunner get-site-knowledge https://linear.app | jq '.endpoints[] | {key, observations, has_schema}'
```

---

## Selector resilience (v0.5.0)

`click`, `fill`, and `select` now try multiple strategies when `document.querySelector` returns nothing:

1. Try the original selector exactly
2. Extract a semantic hint from the selector (e.g. `.create-issue-btn` → `"create issue btn"`)
3. Try `[data-testid*="hint"]`
4. Try `[aria-label*="hint"]`
5. Try button/link text content contains hint (`click` only)

If any fallback matches, the action succeeds. The response includes `_fallback: true` when a fallback strategy was used. This means automation keeps working through minor UI changes without manual selector updates.

---

## Adapter staleness detection (v0.5.0)

pagerunner tracks how many times an adapter fails consecutively:

| Consecutive failures | Behaviour |
|---------------------|-----------|
| 1–2 | Adapter executes normally; failure recorded |
| 3+ | Adapter is marked `is_stale: true` |
| Stale on next call | Returns `adapter_status: "stale_using_dom_fallback"` immediately; triggers background regeneration if `ANTHROPIC_API_KEY` is set |

When more than 50% of a site's adapters are stale, the response also includes a `site_changed` warning — a signal to the agent that the site's API may have changed significantly.

Background regeneration happens in a `tokio::spawn` task: pagerunner calls `generate_adapter` using the current endpoint map and replaces the stale code once Claude responds. The next `call_site_api` call uses the fresh adapter.

---

## Fragility warnings

pagerunner tracks selector success/failure rates across sessions. When a selector has a high failure rate, `click`, `fill`, and `select` include a `_warning` in their response:

```json
{
  "ok": true,
  "selector": ".submit-button",
  "_warning": "Selector has 73% failure rate (8 failures, 3 successes). Consider using a more stable selector.",
  "_stability_score": 0.27
}
```

This warning also appears in error responses — if a selector fails on a site where it has a history of failures, the error message includes the warning text as a hint.

---

## Complete workflow example

```bash
export SESSION=$(pagerunner open-session personal | jq -r '.session_id')
export TAB=$(pagerunner list-tabs $SESSION | jq -r '.[0].target_id')

# 1. Navigate to the site — let pagerunner observe network traffic passively
pagerunner navigate $SESSION $TAB https://myapp.example.com
pagerunner wait-for $SESSION $TAB --selector ".dashboard" --ms 5000

# Browse around to build up endpoint knowledge
pagerunner click $SESSION $TAB ".issues-nav"
pagerunner wait-for $SESSION $TAB --selector ".issue-list"

# 2. See what was discovered
pagerunner get-site-knowledge https://myapp.example.com | jq '{adapters: (.adapters | keys), endpoints: [.endpoints[] | .key]}'

# 3. Generate an adapter
export ANTHROPIC_API_KEY=sk-ant-...
pagerunner generate-adapter https://myapp.example.com get_issues \
  --description "Fetch all open issues"

# 4. Use it directly — no DOM interaction needed
pagerunner call-site-api $SESSION $TAB https://myapp.example.com get_issues \
  --params '{"status": "open"}'

# 5. Site changes — adapter fails 3 times, gets flagged stale, regenerated in background
# Next call uses the regenerated adapter automatically
```
