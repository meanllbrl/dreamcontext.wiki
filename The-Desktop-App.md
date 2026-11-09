## The Desktop App

The localhost dashboard is great for one project. The moment you have five, "open a tab, find the port, remember which is which" becomes the friction the tool was supposed to remove. The desktop app (`dreamcontext-beta`, macOS, **Tauri 2**) is the answer — and the design decision that shaped everything is that it is *not a rewrite*. It wraps the exact same React dashboard and Node server the `dashboard` command already serves.

### Multi-vault is one window with a live chip strip

The Rust shell launches the bundled (or, preferentially, the globally-installed) CLI in `--launcher` mode — the dashboard server booted with no default vault. The launcher page lists every registered [vault](Federation), and the SPA injects an `X-Dreamcontext-Vault` header on every API call. The server resolves a per-request context root from that header through a strict, name-only resolver that rejects anything path-shaped or unknown with a 400 — a deliberate confused-deputy guard, so a window can never be tricked into reading a directory outside the registry.

**Through v0.23.1 this was multi-window**: clicking a project opened a *new native window* against the same server, and multi-vault was simply multi-window over one shared Node process. That model came from the v0.8 beta, and its cost was the friction the app existed to remove — switching projects meant hunting windows, and a background project's agent asking a question was invisible until you found the window it lived in.

**As of v0.24.0 it is one window with a centered chip strip.** Every open project mounts as a `ProjectInstance` in the same window, and switching HIDES the inactive one (`hidden` + `inert`, with a CSS rule making the attribute genuinely compute to `display: none`) rather than unmounting it. That distinction is the whole design: a background project's chat is bound to a live WebSocket and PTY, so unmounting it would kill the conversation. The red line, locked by a runtime check that greps the session modules for any visibility coupling, is that **visibility never touches a socket**.

Because instances now coexist, per-project state had to stop being module-global: settings, permissions and roster keys are scoped per vault, so enabling bypass mode in one project cannot leak into another. A ceiling of six live instances evicts idle projects to cold chips, which remount on click.

Each chip publishes a `ProjectRollup` derived from that project's live sessions by `rollupProject()` — asking / working / idle as a strict partition of `live`, with "something unseen" carried in a separate `flagged` field rather than folded into a bucket. Bucketing is a single `BUCKET_BY_KIND` table typed as a `Record` over `SessionStatusKind`, so the compiler enforces exhaustiveness. The ordering bug that shipped in between is regression-locked: the rule tested the sticky `attention` flag *before* the live working check, so a chat that had merely rung its bell earlier went magenta and stayed magenta through the whole of its next turn — two separate user reports, one cause. A blocked project bounces on a 1.6s Dock-style beat (thrown rather than eased: `easeOutQuad` up, a hang at the apex, `easeInQuad` down, no spring overshoot) and fires a native banner even when the window is focused, because a focused window says nothing about which project the human is actually looking at.

Picking a project is **⌥Tab** — hold to preview along the strip, release to commit, Escape to back out. It moved off ⌃Tab so Control chords reach the PTY: `⌃C`, `⌃D` and `⌃W` belong to the shell. ⇧-click still detaches a project into its own window, so multi-window survives as an escape hatch rather than as the model.

### In-app onboarding, terminal-free

A quiz-style wizard lets you create a brand-new project (native macOS folder picker), initialize an existing folder, or **clone one from GitHub** — all without ever touching a shell. Vault-agnostic server routes (`/api/launcher/scaffold`, `/detect`, `/defaults`, plus `/github/repos` and `/clone` for the clone path) back it. The load-bearing decision: the server **spawns the bundled CLI in a child process** (`execFile`, no shell, arg array) with `cwd` set to the target directory — the long-lived launcher never mutates its own working directory. The clone path is the same posture: after a device-flow/PAT GitHub sign-in you search your repos, and the chosen one is cloned as a **cancelable background job** — `git clone --progress` spawned with a hardened argv, stderr streamed as live "Receiving objects: N%" progress, SIGTERM-cancelable (git cleans the partial dest), with a concurrent-dest guard and a dest-conflict pre-check that offers to open the existing project instead of dead-ending. The wizard is deterministic and ships no LLM; quiz answers map 1:1 to `init`'s flags (a cloned repo's description and detected stack prefill the quiz). The rich, code-scanning enrichment is still Claude Code's job — the success screen hands you a prompt to paste.

### In-app Agent surface

The dashboard's older Sleepy "Search & Ask" page was replaced by a full **Agent surface**: a multi-session, split-pane terminal that drives a real Claude Code session inside any vault. Each pane carries its own tab bar, and ⌘D drag-to-split, ⌘T/⌘W, and a minimize-to-corner dock manage the layout. The hard-won detail: each session lives in a **detached DOM node** re-parented on view changes rather than unmounted, so the PTY/xterm/WebSocket never remount and a long-running `claude` process survives every navigation. A **⌘K command palette** searches the corpus over `/api/recall` (BM25, with an optional Haiku toggle) and jumps anywhere; dropping an image onto a pane injects it straight into the vault. Because a Finder-launched app may lack the Claude CLI or `node-pty`, a first-run **prerequisite installer** reports what's missing (`/api/agent/install`) and installs it in one click — with a per-theme ANSI ramp tuned to a 4.5 contrast ratio so the terminal stays readable in both light and dark mode. The dock was then made **screen-true**: status is classified from the visible buffer tail rather than byte-flow — a `❯`-numbered option list reads as *asking*, a lingering "esc to interrupt" holds *working* — which ends the ready-flap during silent tool calls. Six kinds rank by urgency, and the state that matters most, **asking**, is the one the UI shouts: the tile shakes, wears a "?" bubble, gets a synthesized two-note chime, and jumps the queue; the anchor mirrors the most urgent row. Status dots were removed entirely — the *figure* is the status (a per-state Sleepy face on agent tiles, a blinking prompt glyph on shells), with magenta reserved exclusively for "needs you". Guard: a sleep/brain-resolve re-issue never injects a prompt into an asking session.

### Sleepy — the notch companion

Sleepy is a global-hotkey quick-capture companion: a transparent, always-on-top notch panel (true transparency via `macOSPrivateApi`) with an animated mascot whose mood tracks your sleep debt. It captures into any registered vault and offers three modes — **Learn** (save to memory, then enrich), **Ask** (one-shot project Q&A, nothing saved), and **Sleep** (run a full consolidation from the notch). A few hard-won details are worth recording because they are the kind of thing you only learn by shipping:

- **The mascot is an animated WebP, not a `<video>`.** WKWebView hard-blocks `<video>` autoplay and Tauri exposes no override; an `<img>` with an animated WebP autoplays unconditionally.
- **The capture write is in-process, not a child CLI call.** Because a Finder-launched `.app` doesn't inherit your interactive-shell PATH, a spawned `dreamcontext memory remember` could resolve a stale global or none at all. Since the server *is* dreamcontext, it writes the CHANGELOG entry directly — failure-proof.
- **Enrichment spawns `claude` through an interactive login shell (`-ilc`).** Tools added to PATH in `~/.zshrc` are invisible to a non-interactive shell, so a Finder-launched app got "command not found: claude" until the interactive-login flag was used.

### The left drawer and the Team row (v0.41.9)

The project section of the left drawer is one calm list: **Super Agent**, **New window**, and a **Team** row that opens to the AI Team members, each with its own picture. A number marks the member that is waiting on you. Folded, the Team row shows one summed ring and count and draws no member rows; opened, it shows the members. A click on a member never paints a blank page. Super's own head menu keeps *New session* and *Turn off* in a ⋯ menu. Cards on the Super stage have captioned buttons (*Minimise*, *Add a card* in the ⋯ menu), answer cards become low chips that reopen a closed card, and a finished answer drops its hover steps link.

### Eco mode: long chats stay cheap (v0.41.9)

A long chat costs more with every message. **Eco mode** is now one setting for this whole Mac, **on by default**, in Settings, Chat. It nudges a chat to move to a fresh one at 300k tokens and asks harder at 650k. A chat's own switch changes only that chat. Super's child chats follow the same setting, hear the hand-off nudge on time, and hand off into their own task.

### Apps: a store, with sharing (v0.41.9)

**Apps** is a store with two tabs, *My apps* and *Shared Apps*, icon-led shelves, and a product page that reads the app's README. An app can be **shared, installed, updated, kept as your own copy, or trashed** across accounts, from the Apps page or the CLI. Publishing is handed to Claude: the *Share* click opens a one-hour grant and Claude publishes with it, so there is no publish form. A publish writes a tagline and a *What's new* line, no longer drops a native source file the app compiles, and refuses to read a file that stays private. Every agent knows the app tools installed on this Mac and takes the answer from the app. A tool name alone never raises an agent's authority and holds only for its exact query. The Apps page uses the full width of the window.

### Telegram bots for AI Team members (v0.41.9)

Each AI Team member has **its own Telegram bot**, bound through the server hub. A manager bot in Settings pairs after you send it */start*, and a hands-free session can be opened from Telegram. Your messages typed on Telegram show as normal bubbles under a small chip, run cards say why they closed, and the *auto* Telegram-only mode ends only when you type a message on the Mac. The earlier channel per routine is retired. For the way a run's result and questions reach a bot, see [Automations](Automations).

### Smaller changes in this release

- **Routines run on time.** The scheduler runs them at normal priority and no project waits on another; a routine starts within a minute of its slot, and no card calls today's owed run “tomorrow”. `schedule --catchup` edits a routine's catch-up window without a new approval.
- **Approval only for what comes from outside.** In the AI Team, only work that arrives from outside asks the owner for approval; the owner's own requests run straight through, and an AI Team approval is asked on the Super screen as an agenda row.
- **Leftover processes are swept.** A job's leftover processes are cleaned up when its leader lives on after the job ended.
- **Faster CLI start.** The CLI loads only the command it runs, and reuses compiled code on Node 22.8 and newer; the session snapshot and hook output are byte-for-byte the same.
- **Design is a core skill** installed in every project and tool, and the engineering pack was folded into the build and review agents (v0.41.0).

### Continuous updates without Apple notarization

The app updates continuously *without* an Apple Developer ID or the Tauri updater, because the entire delivery path is CLI/curl-driven — which never sets the `com.apple.quarantine` bit, so Gatekeeper's notarization check never fires (ad-hoc signing already satisfies Apple Silicon's must-be-signed rule). Two mechanisms make it work:

1. **The thin-shell pivot.** The app *prefers* your globally-installed, auto-upgrading CLI over its bundled copy. Since that global CLI carries the whole server/dashboard/route stack, ~95% of changes ride the normal `dreamcontext upgrade` with **no app rebuild**; the bundled copy is only a first-run fallback.
2. **`dreamcontext app install | update | status`.** Installs to `~/Applications` (no admin) via an atomic same-volume swap, tracks the installed version in `~/.dreamcontext/app.json`, and can fire a detached background update from the same ≤1×/24h hook tick the version nudge uses (opt out with `DREAMCONTEXT_APP_AUTO_UPDATE=0`). The security catch: a downloaded artifact **requires a matching per-asset `.sha256`** or the install refuses — ad-hoc signing proves integrity in transit at best, never origin, so it is not treated as a substitute.

A GitHub Actions workflow (`desktop-release.yml`) builds, ad-hoc-signs, packages the `.app.tar.gz` + checksum, and publishes to a GitHub Release on every `v*` tag — E2E-verified end to end at `v0.8.1`. A companion `ci.yml` runs the unit + integration suite (`vitest`) on every push to `main` and every PR, so the test suite finally gates the line — the gap that previously let a recall regression slip through a tag-only build.

> The desktop app is a working **beta**: not Apple-signed/notarized (local install only, first launch may need a right-click → Open), macOS only for now, and the Sleepy companion's visual design is shipped but not yet formally user-accepted.

---

_Part of the dreamcontext deep dive — [Home](Home) · [README](https://github.com/meanllbrl/dreamcontext#readme)_
