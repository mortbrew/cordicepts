# Agent notes

These rules are for **OpenCode Desktop + DeepSeek 1017**, and are compatible with Cursor Cloud Agents.

## Task Kickoff Prompt

Copy this into a **fresh** OpenCode session (one task only). Replace `<ID>` with the roadmap id (for example `M0.1`):

```
Work ONLY on task <ID> from ROADMAP.md in a fresh session: read STATUS.md, ROADMAP.md, docs/ARCHITECTURE.md, docs/DESIGN_TOKENS.md, SPEC.md, GLOSSARY.md, docs/PLUGIN_API.md, and the relevant docs/adr/ files first; touch only that task's listed Files; never auto-commit or auto-push; stop after pnpm test && pnpm typecheck pass (and the Visual Polish Gate on M1–M2 UI tasks) and wait for Toby's Omarchy smoke-test sign-off.
```

## Before you code

Read, in this order: `STATUS.md`, `ROADMAP.md`, `docs/ARCHITECTURE.md`, `docs/DESIGN_TOKENS.md`, `SPEC.md`, `GLOSSARY.md`, `docs/PLUGIN_API.md`, and the relevant files in `docs/adr/`. Use the exact glossary terms: `Host`, `Plugin`, `Core Plugin`, `Optional Plugin`, `Plugin Category`, `Plugin Metadata`, `Plugin Manager`, `Plugin Error Boundary`, `Page View`, `Page Service`, `Slot`, `Slot Bridge`, `PageScript Service`, `Chrome`, `Theme Tokens`, `Shared UI Stylesheet`, `cordicepts-ui.css`, `UI Density`, `Site Info`, `Overlay Slot`, `Command Service`, `Command Palette`, `Tab Groups`, `HTTPS-Only`, `Clean Link`, `Keybinding Engine`, `Network Hook`, `Notify Hook`, `Host Event Bus`, `Fail-Closed`, `Handler Picker`, `External Open Hook`, `Workspaces`, `Plugin Storage`, `Secrets API`, `Bangs`, `Plugin Schema`, `Profile Data`, `4-Edge Layout`, `Chrome Visibility`, `chrome.css`, and `Safe Mode`.

`ROADMAP.md` is the implementation plan (30 tasks, `M0`–`M5` to `v1.0.0`). `SPEC.md` is the product vision. Do not treat the spec as permission to enlarge the current task.

## Strict anti-drift workflow

- Work on **ONE** task at a time from `ROADMAP.md`. Use one fresh OpenCode session per task.
- Never bundle multiple tasks, never stub features, never build out-of-scope items, and never skip ahead.
- Touch only the **Files** listed for that task (plus its tests). Keep diffs small and readable.
- Do not invent Host services, folder layers, sizes, colors, or dependencies that the task and architecture docs do not name.

## Verification gate

- Run `pnpm test && pnpm typecheck` before finishing.
- **Visual Polish Gate (every M1–M2 UI task):** launch `pnpm dev` on Omarchy, verify the UI against `docs/DESIGN_TOKENS.md`, and fix any jank, misaligned bounds, or off-token styling before asking for sign-off.
- Summarize test results concisely — do not dump logs.
- Present that task's **Manual Omarchy smoke test** checklist to Toby and **wait for his sign-off** before checking off the task or starting the next one.

## Git discipline

- `dev` is the only working branch.
- Never create feature or task branches.
- Never force-push.
- **Never auto-commit or auto-push.** After `pnpm test && pnpm typecheck` pass (and the Visual Polish Gate on M1–M2 UI tasks), stop and wait for Toby's Omarchy smoke-test sign-off. He will commit, or tell you to.
- Never push or merge to `main` without Toby's explicit approval. The only planned merge is `M5.2`.

## Product rules (do not violate)

- **Thin Host / fail-closed switchboard:** One upstream Cordis runtime in the Electron main process. Browser features live in swappable Core Plugins. The Host defines zero keyboard shortcuts and ships no built-in URL-bar history, bookmarks, or search. Use upstream `cordis` directly — no custom loader, no React, no bundler, no abstract factory layers (see `docs/ARCHITECTURE.md`, ADR-006, ADR-009, ADR-010, ADR-011).
- **Host owns live tabs / Page Views.** UI Plugins stay stateless on hot-reload and must never close or reload open pages. The `tabs` Core Plugin includes Pin Tab, Mute Tab, and crisp full-title + URL hover tooltips on shrunk tabs; the Host wires Linux MPRIS hardware media keys (Play/Pause/Next). Live `ctx.tabs.moveToWindow` reattaches a Page View to another open window without reloading; `tab.setMeta` / `window.setMeta` store generic plugin metadata. v1.0.0 includes in-window drag-to-reorder and right-click Move Tab to Window; cross-window Wayland tab tear-off dragging is post-v1.0.0. A crashed Page View renders `cordicepts://error` with Reload Tab and never takes down the browser. Slot UI is plain HTML/CSS/TS via the Host-managed Slot Bridge. Chrome uses the **4-Edge Layout** (`top` / `bottom` / `left` / `right` / `hidden`, plus `visible` / `hidden` / `auto-hide`); the Host measures occupied edges and places the Page View in the remaining rectangle. Default layout is Chromium Refresh 2023 (`tabs` + `toolbar` on `top`). `cordicepts://` pages are claimed through the `ctx.pages` Internal Page Registry. The replaceable `settings` Core Plugin is itself the searchable Plugin Manager. Every plugin lifecycle and listener is wrapped in an error boundary; an `Error` plugin shows its stack trace plus Reload/Disable in Settings and never takes down the browser. The Host auto-injects `cordicepts-ui.css` and the SVG icon helper into every Slot and `cordicepts://` page. The `theme` plugin syncs dark/light mode to websites via `nativeTheme.themeSource` (`auto | dark | light`) and exposes `density: comfortable | compact` (default `comfortable`). The URL bar includes the Chromium **Site Info** icon and popover hook. `devtools` owns `Ctrl+U` View Page Source; `downloads` owns `Ctrl+S` Save Page. Removable `tab-groups` and `command-palette` (`Ctrl+K`) Core Plugins ship in v1.0.0; per-tab partitions, Sleeping Tabs, and Split-Screen do not.
- **Zero-Google / zero-phone-home** (ADR-008): no telemetry, crash uploads, Safe Browsing, sync, or background Google services. No default search engine. Built-in password manager and autofill stay disabled. The Widevine Plugin is **OFF by default**; call Castlabs ECS `components.whenReady()` only when it is explicitly enabled in `cordis.yml` (ADR-002).
- **`cordicepts://` parity:** `PageScript` (including two-way `send` / `onMessage`) and `ctx.keys` keybindings apply uniformly to web pages and internal pages — no Chrome-style dead zones.
- **Network Hook:** The Host owns the single Electron `webRequest` listener per hook and dispatches Plugins in deterministic `cordis.yml` order (first cancel/redirect wins; header edits chain).
- **Fail-closed hooks:** If no plugin handles downloads, permissions, popups, or external links (and the same pattern elsewhere), deny or block and emit a rate-limited `ctx.notify` error with a fix suggestion (plus `cordicepts.log`). If no Notification Plugin is loaded, fall back to the log.
- **Overlay Slots** size tightly to their visible bounding box, hide when closed, and dismiss on outside click (ADR-005). Never use a full-window transparent overlay. Hide all chrome slots on every edge during HTML5 fullscreen video.
- **Config:** `~/.config/cordicepts/cordis.yml` is the single source of truth (XDG split, explicit first-run starter that also lists bundled opt-in plugins `widevine`, `session-restore`, and `cli-control` with `enabled: false` and a 1-line comment, Plugin Schemas and Plugin Metadata, `enabled: false`, chrome `edge` / `order` / `visibility`, `ctx.externalOpen` routing, comment-preserving Settings writes, validated hot-reload with last-known-good rollback, `--safe-mode`). A single-instance lock per profile/config routes `cordicepts <url>` and external app links to the running instance. Later Plugins override earlier keybindings; Slot items follow `cordis.yml` order (optional `order`). Optional `~/.config/cordicepts/chrome.css` is live hot-reloaded. Plugins declare required vs. optional Cordis `inject`; a missing required peer pauses that plugin and emits an actionable toast. The Host exposes `ctx.secrets` (Electron `safeStorage` / Linux keyring) so plugins never put API keys in `cordis.yml`. The URL bar always treats `localhost`, IP addresses, `host:port`, and `.local` / `.lan` / `.ts.net` / `.home` as direct URLs. Optional `privacy` toggles include `httpsOnly` (upgrade public `http://` to `https://`, automatically skipping localhost / LAN / Tailscale) and `stripTrackingParams` plus right-click **Copy Clean Link**. An optional `search` plugin may define a `bangs:` map; there is still no default search engine.
- **v1 trust model:** Neovim/Hyprland style — plain readable local `.ts` Plugins, no plugin store or auto-downloads (ADR-003). Local names auto-resolve under `~/.config/cordicepts/plugins/`. The Host auto-maintains `cordicepts.d.ts` there. `docs/PLUGIN_API.md` is the hook cheat-sheet. `cordicepts plugin new <name>` scaffolds a starter; `cordicepts plugin install <git-url>` is an explicit, user-initiated clone; `cordicepts plugin remove <name>` keeps `plugin-data/<name>/` by default (`--purge` deletes it); `cordicepts hooks` prints live Host hooks and running plugin services.
- **UI measurements** come only from `docs/DESIGN_TOKENS.md`.
- **Tooling:** `pnpm`, TypeScript, and `Vitest` for headless unit tests of Host services, config validation/rollback, the `ctx.net` pipeline, and Plugin lifecycle.
- Linux / Omarchy first. Native Wayland default (`--ozone-platform-hint=auto`). Optional Plugins and packaging are after `v1.0.0`.

## Efficiency

- Use narrow searches and bounded reads.
- Prefer a small, correct diff over a speculative rewrite.
