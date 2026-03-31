
The Pagerunner macOS menu bar app is a native Swift companion that lets you manage Chrome profiles, sessions, open tabs, and the Pagerunner daemon — all without touching the terminal.

**Location:** `apps/menubar/` in the Pagerunner repo
**Tech stack:** Swift 6, SwiftUI + AppKit, macOS 14.0+ (Sonoma)
**Distribution:** Homebrew cask, or build from source with Swift Package Manager

> **v0.6.1:** Significant reliability improvements — sessions and tabs are now preserved through transient poll failures, and all user-initiated actions (close session/tab, new tab, checkpoint restore) update the UI immediately without waiting for the next poll cycle.

---

## What It Shows

The menu bar app lives in your macOS tray. Click the icon to open a popover panel (310pt wide, up to 560pt tall) with two levels of navigation.

### Overview (home screen)

The default view when you open the panel. Shows all configured Chrome profiles in two sections:

- **Your profiles** — `kind = "personal"` profiles, colorful Chrome-style icon
- **Agent profiles** — `kind = "agent"` profiles, muted grey icon

Each profile row shows:
- Profile name and icon
- Top active URL or "No open sessions"
- Session count badge (green if at least one alive session exists)
- A `>` chevron to drill into the profile detail

### Profile Detail

Tap a profile row (or a compact icon tab in the navigation strip) to see:

- **Session blocks** — one per session, with a status badge (active/idle/dead), a **Save** button, and a close `×`
  - **Tab rows** nested under each session — favicon + truncated URL + close `×` on hover
  - Tap a tab row to focus that tab in Chrome
- **+ Open new session** button (disabled when daemon is stopped)
- **Saved sessions** — collapsible list of named checkpoints with tab origin preview, **Restore**, and delete `×`

### Tray Icon

The icon auto-adapts to dark/light mode. A small status dot indicates daemon state:

| Dot color | Meaning |
|-----------|---------|
| Green | Daemon running, at least one alive session |
| Yellow | Stale — 3+ consecutive poll failures, showing last known data |
| Red | Daemon stopped or unreachable |

---

## Daemon Status Banner

A banner at the top of the panel shows daemon state:

| State | Color | Controls |
|-------|-------|---------|
| Running | Green tint | Session count, tab count, **Stop** button |
| Stopped | Red tint | **Start daemon** button; sessions show dead badge; + Open disabled |
| Stale | Yellow tint | "Last seen Xs ago" — after 3+ poll failures |

The app polls `list_sessions` every 2 seconds when the panel is open, 10 seconds when hidden.

---

## Focusing a Chrome Tab

Tapping a tab row calls `activate_tab` via the daemon, which uses CDP `Target.activateTarget` to focus both the tab and the Chrome window.

---

## Session Checkpoints

The **Save** button on a session block calls `save_session_checkpoint` — saving all open tab URLs and page cookies/localStorage as a named checkpoint. Auto-named with the current date if no name is given.

Saved checkpoints appear in the **Saved sessions** collapsible. Tapping **Restore** calls `restore_session_checkpoint`, which:

1. Closes all existing tabs in the session
2. Re-opens the saved tab URLs
3. Injects the saved cookies and localStorage for each origin

---

## Notifications

The app sends system notifications for key events (requires notification permission granted on first launch):

| Event | Title | Actions |
|-------|-------|---------|
| Session crashes | "Session crashed — `<profile>`" | **Restart**, Dismiss |
| Daemon stops unexpectedly | "Pagerunner daemon stopped" | **Restart daemon**, Dismiss |
| Agent session idle >30 min | "Agent `<name>` idle for 30 min" | **Close session**, Keep |
| Checkpoint saved | "Checkpoint saved" | (informational) |

Notifications respect macOS Focus modes automatically.

---

## Settings

| Setting | Description |
|---------|-------------|
| Launch at login | Uses `SMAppService.mainApp.register()` — no LaunchAgent plist required (macOS 13+) |
| Global hotkey | User-configurable via KeyboardShortcuts library; no default |
| Auto-update | Powered by Sparkle 2.x; disabled when installed via Homebrew |

---

## Installation

### Homebrew (recommended)

```bash
brew install --cask enreign/pagerunner/pagerunner-bar
```

### Build from source

Requires Xcode Command Line Tools and Swift 6+.

```bash
cd apps/menubar/scripts
./package.sh           # builds release, creates signed .app bundle
open Pagerunner.app    # launch from menu bar
```

> **Important:** Do not run `.build/release/PagerunnerBar` directly — the bare binary crashes. macOS requires the `.app` bundle for menu bar apps (notifications, proper lifecycle). Always use `package.sh`.

### Build scripts

```bash
apps/menubar/scripts/package.sh    # builds release, bundles .app, produces signed .zip
apps/menubar/scripts/notarize.sh   # submits to Apple notarization, staples ticket
```

Notarization requires `APPLE_TEAM_ID`, `APPLE_ID`, `NOTARIZE_PASSWORD`, and `CODE_SIGN_IDENTITY` environment variables.

---

## Architecture

The app is a two-module Swift Package under `apps/menubar/`:

```
PagerunnerCore/          — zero UI, fully testable in isolation
├── DaemonClient.swift   — Unix socket IPC (JSON-lines over daemon.sock)
├── Models.swift         — Profile, Session, Tab, Checkpoint (Codable)
└── PollingService.swift — async/await polling loop

PagerunnerBar/           — app, tray, all SwiftUI/AppKit
├── App.swift            — @main, LSUIElement (no Dock icon)
├── StatusItemController.swift  — NSStatusItem, NSPopover
├── AppState.swift       — @Observable, single source of truth
├── NotificationService.swift   — UNUserNotificationCenter
└── Views/               — PanelView, OverviewView, ProfileDetailView, ...
```

The app communicates with the Pagerunner daemon over `~/.pagerunner/daemon.sock` using the same JSON-lines protocol as the Rust `DaemonClient`. One fresh connection per call — no persistent connection.

No Dock icon — the app sets `LSUIElement = YES` in `Info.plist`.

---

## Reliability & Polling Behaviour

The app polls the daemon every **2 seconds** when the panel is visible and every **10 seconds** when hidden. A concurrent-poll guard ensures a second trigger (e.g. opening the panel mid-poll) never causes two polls to run simultaneously.

### Transient failure handling

The daemon occasionally returns an empty session list during a hiccup (startup, restart, transient socket error). The app distinguishes this from a true "no sessions" state:

- **Empty response when sessions exist** → sessions and their tabs are *preserved* in the UI — no flash of empty state
- **`list_tabs` failure** → existing tabs for that session are kept rather than cleared
- **5+ consecutive failures** → daemon is considered stopped; state is cleared and the status banner shows "stopped"

This means the UI remains stable during short daemon restarts or network blips, with the yellow "stale" state appearing only after 3–4 consecutive failures.

### Optimistic UI

User-triggered actions update the UI immediately without waiting for the next poll:

| Action | What happens immediately |
|--------|--------------------------|
| **Close session** (× button or confirm dialog) | Session removed from UI |
| **Close tab** (× button or context menu) | Tab removed from UI |
| **New tab** (+) | Placeholder "New Tab" added; replaced by real URL on next poll |
| **Restore checkpoint** | Stale tabs cleared; restored tabs appear on next poll |

---

## Out of Scope (MVP)

- Windows / Linux
- Drag-to-reorder profiles
- Inline tab URL editing
- Multiple daemon instances
- Live agent activity feed (planned for a future release)
