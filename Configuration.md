
Pagerunner configuration lives at `~/.pagerunner/config.toml`. Run `pagerunner init` to generate it automatically, or `pagerunner example-config` to print an annotated template.

---

## Chrome Profiles

```toml
[[profiles]]
name = "personal"
display_name = "Alice (alice@gmail.com)"
user_data_dir = "/Users/alice/Library/Application Support/Google/Chrome/Default"

[[profiles]]
name = "work"
display_name = "Alice Work (alice@corp.com)"
user_data_dir = "/Users/alice/Library/Application Support/Google/Chrome/Profile 1"
kind = "agent"
```

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Short identifier used in CLI and MCP calls |
| `display_name` | Yes | Human-readable label shown in UI and tool responses |
| `user_data_dir` | Yes | Absolute path to the Chrome profile directory |
| `kind` | No | `"personal"` (default) or `"agent"` — affects macOS menu bar display |

> **Chrome profile lock:** Chrome locks a profile directory while a browser window is open on it. Close the Chrome window for that profile before opening a Pagerunner session.

### Profile Kinds

The optional `kind` field distinguishes your own browsing profiles from dedicated agent profiles:

- `"personal"` (default when omitted) — displays with colorful Chrome-style icon in the menu bar
- `"agent"` — displays with a muted grey icon; grouped separately in the menu bar Overview

Typical setup: one or more `personal` profiles for your own accounts, and one or more `agent` profiles backed by isolated Chrome data directories (no personal cookies or history).

---

## Security Defaults

```toml
[security]
# Restrict all sessions to these domains by default
allowed_domains = ["github.com", "api.github.com"]

# Cap navigations per session (omit for unlimited)
max_navigations = 100

# Strip hidden elements and HTML from get_content (default: true)
sanitize_content = true

# Warn on prompt injection patterns (default: true)
scan_injections = true
```

Session-level params in `open_session` override these defaults. A session can only narrow the server-level allowlist, never expand it.

---

## Anonymization Profiles

Named profiles let you define per-domain anonymization rules reusable across sessions.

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

| Field | Description |
|-------|-------------|
| `name` | Profile identifier used in `anonymization_profile` param |
| `domains` | Domain patterns this profile applies to (glob supported) |
| `mode` | `"tokenize"` or `"redact"` |
| `entities` | Entity types to detect (see [[Anonymization]] for full list) |
| `custom_patterns` | Additional regex patterns — each requires `name` and `pattern` |

Use in `open_session`:

```json
{ "profile": "work", "anonymize": true, "anonymization_profile": "jira-work" }
```

---

## Checkpoints

Controls automatic session checkpointing. Checkpoints capture all open tab URLs and page state, and can be restored later.

```toml
[checkpoints]
enabled = true           # enable periodic auto-checkpoints (default: true)
interval_seconds = 300   # checkpoint interval in seconds (default: 300 = 5 min)
```

Auto-checkpoints are also saved on every `close_session` (named "Autosave · close"), regardless of this setting.

---

## Retention

Controls how long data is kept.

```toml
[retention]
max_snapshot_versions = 10     # per-origin snapshot history; 0 = unlimited (default: 10)
site_knowledge_ttl_days = 0    # days before site knowledge expires; 0 = never (default: 0)
```

---

## Video Recording

> **v0.8.0:** New configuration section

```toml
[recording]
fps = 10                # capture frame rate (default: 10)
output_fps = 30         # output frame rate after motion interpolation (default: 30)
format = "mp4"          # mp4 or webm (default: mp4)
auto_record = false     # start recording automatically on open_session (default: false)
storage_dir = "~/.pagerunner/recordings"  # override storage location
retention_days = 0      # auto-delete recordings older than N days; 0 = keep forever
max_size_mb = 0         # max recording size; 0 = unlimited
```

### Overlay Configuration

Controls the appearance of text overlays in rendered videos.

```toml
[overlay]
position = "bottom"     # top or bottom (default: bottom)
font = "Helvetica"      # ImageMagick font name
font_size = 36          # points (default: 36)
text_color = "white"    # any color name or hex
bg_color = "#000000AA"  # with alpha (default: semi-transparent black)
bar_height = 120        # pixels (default: 120, capped at 10% of video height)
```

### Requirements

Video recording requires **ffmpeg** on PATH. Rendered overlays and window chrome additionally require **ImageMagick** (`magick` command).

---

## NER Configuration

Controls the optional Named Entity Recognition feature (requires `--features ner` build).

```toml
[ner]
enabled = false          # set to false to disable NER even in --features ner builds
# model_path = "~/.pagerunner/models/ner.onnx"   # override model location
```

When NER is enabled and `anonymize: true` is set, PERSON and ORG names are detected in addition to the regex-based entities.

---

## File Locations

| Path | Description |
|------|-------------|
| `~/.pagerunner/config.toml` | Profile and security configuration |
| `~/.pagerunner/state.db` | Encrypted ReDB — sessions, KV, snapshots, site knowledge, audit copy |
| `~/.pagerunner/audit.log` | Append-only JSON-lines audit log (mode 0600) |
| `~/.pagerunner/daemon.sock` | Unix domain socket used by the daemon |
| `~/.pagerunner/daemon.log` | Daemon stdout/stderr when running as a service |
| `~/.pagerunner/recordings/` | Video recordings organized by profile and flow |
| `~/.pagerunner/models/ner.onnx` | NER model (downloaded via `pagerunner download-model`) |

---

## Full Annotated Example

```toml
# ~/.pagerunner/config.toml

# --- Chrome profiles ---

[[profiles]]
name = "personal"
display_name = "Alice (alice@gmail.com)"
user_data_dir = "/Users/alice/Library/Application Support/Google/Chrome/Default"
# kind = "personal"  # default — omit or set explicitly

[[profiles]]
name = "agent-1"
display_name = "Agent 1"
user_data_dir = "/Users/alice/Library/Application Support/Google/Chrome/Agent1"
kind = "agent"

# --- Security defaults ---

[security]
# allowed_domains = []         # leave empty to allow all domains (default)
sanitize_content = true        # strip hidden elements and HTML (default: true)
scan_injections = true         # warn on injection patterns (default: true)

# --- Anonymization profiles ---

[[anonymization.profiles]]
name = "jira-work"
domains = ["jira.acme.com", "*.atlassian.net"]
mode = "tokenize"
entities = ["EMAIL", "PHONE", "CREDIT_CARD"]
custom_patterns = [
  { name = "JIRA_CODE", pattern = "(?:PROJ|INFRA)-\\d+" },
]

# --- Checkpoints ---

[checkpoints]
enabled = true           # periodic auto-checkpoints (default: true)
interval_seconds = 300   # every 5 minutes (default)

# --- Retention ---

[retention]
max_snapshot_versions = 10     # per-origin snapshot history; 0 = unlimited (default: 10)
site_knowledge_ttl_days = 0    # 0 = never expire (default)

# --- Video Recording ---

[recording]
fps = 10
output_fps = 30
format = "mp4"
auto_record = false
retention_days = 30

[overlay]
position = "bottom"
font = "Helvetica"
font_size = 36
text_color = "white"
bg_color = "#000000AA"

# --- NER ---

[ner]
enabled = true   # true = use NER when --features ner build is present (default)
```
