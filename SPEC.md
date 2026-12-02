# Cordicepts — Starter Spec (Weekend PoC & v1 Direction)

## Goal
Build **Cordicepts**, a Chromium-in-Electron web browser modeled on DeepSeek Harness's Cordis "everything is a plugin" architecture, configured in plain text, where the built-in Host is as small as possible and browser features live in swappable Cordis TypeScript plugins.

## Weekend PoC Scope
- **Target OS:** Linux / Omarchy first.
- **Engine:** Chromium via a Widevine-enabled Electron build (for DRM streaming like Netflix and Spotify).
- **Plugin runtime:** Upstream/existing Cordis package directly (no custom loader).
- **Plain-text config:** `~/.config/cordicepts/cordis.yml` with a `--config` override flag.
- **Hot reload:** Watch `cordis.yml` and plugin files; reload plugins live with clean teardown via `ctx.effect()`.
- **Host responsibilities:**
  - Window lifecycle and layout **Slots** (top bar, status bar, sidebar).
  - Sandboxed **Page Views** (`WebContentsView`) for web content.
  - Plain-text `cordis.yml` loader + hot-reload watcher.
  - Scoped **PageScript Service** (`ctx.pageScript`) so plugins can inject and cleanly tear down scripts in Page Views.
- **UI rendering:** Plain HTML/CSS/TS inside Slots (no React or bundler step).
- **Mandatory Core Plugins (bare skeleton only for PoC):**
  1. URL bar plugin (mounted in top Slot)
  2. Tabs plugin (mounted in top Slot)
  3. Navigation controls plugin (back, forward, reload)
- **Explicitly out of scope for the PoC:**
  - Optional/personal plugins (Vimium-style hints, ad blocker, SponsorBlock, Bitwarden, history/bookmarks).
  - Chrome Web Store extensions (dropped permanently; see ADR-001).
  - Sandboxing for untrusted community plugins (deferred; see ADR-003).

## Open Risks to Validate in the PoC
1. Widevine-enabled Electron (e.g., Castlabs ECS) behavior on Omarchy / Wayland.
2. Keeping `WebContentsView` bounds aligned when Slot plugins resize or hot-reload.
3. Clean teardown of `PageScript` listeners on plugin hot-reload so nothing leaks into open tabs.
