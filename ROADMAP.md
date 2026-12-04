# Cordicepts Roadmap — v1.0.0

## How to use this roadmap

**One task at a time.** There are **30** tasks (`M0.1`–`M5.2`). Do not skip ahead, do not stub features, do not expand scope. Work only on the single open task from this file, in a fresh OpenCode session, using the Task Kickoff Prompt in `AGENTS.md`.

A task is done ONLY when:

1. `pnpm test && pnpm typecheck` pass
2. For every **M1–M2 UI task**, the **Visual Polish Gate** also passes: launch `pnpm dev` on Omarchy, verify the UI against `docs/DESIGN_TOKENS.md`, and fix any jank, misaligned bounds, or off-token styling
3. Toby signs off on that task's manual Omarchy smoke test

Do not check the box, start the next task, commit, push, or open a `dev` → `main` PR until those are true. Never auto-commit or auto-push. Implementation follows this roadmap (`M0`–`M5` to `v1.0.0`); `SPEC.md` is the product vision, not a license to enlarge a task.

Personal / Optional Plugins and packaging come **after** `v1.0.0`.

---

## M0 — Bootable Thin Host & Zero-Google Shell

**Gate:** A frameless native-Wayland window opens a real site on Omarchy, makes zero Google background calls, and hot-reloads a test plugin without dropping the page.

### M0.1 — Repo scaffold

- [ ] **M0.1** Repo scaffold (`pnpm`, TypeScript, `Vitest`, Castlabs ECS Electron, upstream `cordis`, `schemastery`, `yaml`) and scripts (`dev`, `test`, `typecheck`).

- **Goal:** A clean, installable TypeScript Electron repo that boots Castlabs ECS Electron, depends on upstream `cordis`, `schemastery`, and `yaml`, and has passing `pnpm dev`, `pnpm test`, and `pnpm typecheck` scripts.
- **Files:** `package.json`, `pnpm-lock.yaml`, `tsconfig.json`, `vitest.config.ts`, `.gitignore`, a minimal `src/host/main.ts` entry, and a placeholder test under `tests/`. No other source trees yet.
- **Out of Scope:** XDG paths, `cordis.yml`, the Cordis runtime, windows, Page Views, Plugins, and any UI.
- **Automated check:** `pnpm test && pnpm typecheck`. A unit test must pass, and `package.json` must expose `dev`, `test`, and `typecheck`.
- **Manual Omarchy smoke test:** `pnpm install` and `pnpm dev` launch without error on Omarchy (a bare Electron window is enough).

### M0.2 — XDG paths, starter config, validation, and Safe Mode

- [ ] **M0.2** Linux XDG paths, explicit commented first-run `cordis.yml` (active Core Plugins plus bundled opt-in plugins listed with `enabled: false` and a 1-line comment), `enabled: false` on every plugin, `schemastery` validation + last-known-good rollback, structured reload log, `--config` and `--safe-mode`.

- **Goal:** Config, Profile Data, and cache land in the standard XDG split. First run writes a commented starter `~/.config/cordicepts/cordis.yml` listing every active Core Plugin and the bundled opt-in plugins (`widevine`, `session-restore`, `cli-control`) with `enabled: false` and a 1-line comment each, so nothing is hidden and enabling one is a 1-word flip. Every plugin accepts `enabled: false` (pauses it without wiping its config or comments) as well as deleting the block. Invalid YAML/schema keeps the last-known-good config running and logs a clear error. `--config` overrides the config path; `--safe-mode` loads Core Plugins only.
- **Files:** `src/host/paths.ts`, `src/host/config.ts`, `src/host/log.ts`, `src/host/cli.ts`, a starter template (e.g. `src/host/templates/cordis.yml`), and tests under `tests/host/`.
- **Out of Scope:** Loading real Plugins, the Slot Bridge, windows, network hooks, Settings UI writes, and `cordicepts plugin install`.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover XDG path resolution, first-run generation (including `widevine`, `session-restore`, and `cli-control` listed with `enabled: false` and a 1-line comment), `enabled: false`, schema rejection, last-known-good rollback, `--config`, and `--safe-mode`.
- **Manual Omarchy smoke test:** First launch creates the three XDG dirs and a readable starter `cordis.yml` that lists those three opt-in plugins as disabled, each with a one-line comment. A broken save leaves the previous config running and appends a clear error to `~/.cache/cordicepts/cordicepts.log`. `--safe-mode` boots.

### M0.3 — Cordis runtime, TypeScript loader, and fault isolation

- [ ] **M0.3** Single-process Cordis runtime + invisible in-memory TypeScript loader + local plugin auto-discovery + file-watcher hot-reload + Plugin fault isolation.

- **Goal:** One Cordis runtime in the Electron main process loads local `.ts` Plugins with no build step, watches them, and hot-reloads via `ctx.effect()` teardown. Non-built-in names in `cordis.yml` resolve automatically to `~/.config/cordicepts/plugins/<name>.ts` (single-file, zero-dependency) or `~/.config/cordicepts/plugins/<name>/index.ts` (folder plugin; may carry its own `package.json` and `node_modules`). Plugins declare Cordis `inject` for peer services as required or optional; if a required peer is disabled or missing, the plugin pauses cleanly and is logged (the actionable `ctx.notify` toast lands in M2.5) without crashing the Host or other plugins. Every plugin lifecycle and listener is wrapped in an error boundary: a thrown Plugin error is isolated, the plugin is marked `Error`, a non-blocking banner appears, and the Host or open tabs never crash. The Plugin Manager's stack-trace + Reload/Disable UI lands in M4.1.
- **Files:** `src/host/runtime.ts`, `src/host/loader.ts`, `src/host/reload.ts`, a tiny test Plugin fixture (file and folder forms), and tests under `tests/host/`.
- **Out of Scope:** Slot Bridge UI, Theme/Tab Strip Plugins, `ctx.net`, window chrome, and `cordicepts plugin install` (M4.4).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover in-memory `.ts` loading, file vs. folder auto-discovery, hot-reload teardown, a broken Plugin whose lifecycle or listener throw cannot take down the runtime (it is marked `Error`), and a required `inject` peer missing (the dependent plugin pauses; the runtime stays up).
- **Manual Omarchy smoke test:** Load a trivial local test Plugin from `~/.config/cordicepts/plugins/`, edit it, and confirm it reloads. Break the Plugin on purpose: the Host stays up, a non-blocking error appears, and (once a page exists) the page is not dropped.

### M0.4 — Frameless window, Page Service, and zero-Google shell

- [ ] **M0.4** Frameless Omarchy/Wayland window (native Wayland default), Host Page Service + Internal Page Registry, strict zero-Google Chromium switches, clean Linux Chromium User-Agent, Host fallback for unclaimed `cordicepts://` pages, and single-instance lock + `ctx.externalOpen`.

- **Goal:** A frameless window (no OS titlebar or min/max/close buttons) opens a real site in a Host-owned `WebContentsView`, defaulting to native Wayland (`--ozone-platform-hint=auto`) for crisp HiDPI. Chromium starts with strict zero-Google / zero-phone-home flags and a clean Linux Chromium User-Agent (no `Electron/…`). `ctx.pages` owns live tabs and a thin Internal Page Registry; unclaimed `cordicepts://` addresses show a small Host fallback note with a fix suggestion. Temporary Host fallback HTML may serve `newtab` and `error` until those Core Plugins claim the addresses in later tasks. A single-instance lock per profile/config (`app.requestSingleInstanceLock()`) makes clicking a link in another app or running `cordicepts <url>` route to the running instance instead of spawning a conflicting process. The Host exposes `ctx.externalOpen`; routing is configurable in `cordis.yml` as `last-focused` (default), `new-window`, a specific named workspace (accepted in config now; honored once the post-v1 `workspaces` plugin exists), or `ask` (reuses the M2.6 Handler Picker; until that ships, `ask` may fall back to `last-focused`).
- **Files:** `src/host/window.ts`, `src/host/pages.ts`, `src/host/flags.ts`, `src/host/ua.ts`, `src/host/protocol.ts`, `src/host/single-instance.ts`, `src/host/external-open.ts`, a small Host fallback page under `src/renderer/`, and tests under `tests/host/`.
- **Out of Scope:** Tab Strip, Nav Controls, URL bar, Overlay Slots, Theme Plugin, menus, the `newtab` / `error` Core Plugins themselves, live `moveToWindow` (M1.4), and the `workspaces` plugin (post-v1.0.0).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover User-Agent stripping, zero-Google switch list, `ozone-platform-hint=auto`, `cordicepts://` protocol registration, unclaimed-address fallback, Page View lifecycle, single-instance lock, and `ctx.externalOpen` routing for `last-focused` and `new-window`.
- **Manual Omarchy smoke test:** On Omarchy/Hyprland, a frameless window is sharp on HiDPI, opens a real site, DevTools/`wireshark`/logs show no Google background calls, a second `cordicepts` process does not spawn, `cordicepts https://example.com` adds a tab in the existing window (`last-focused`), `new-window` opens a new window, and an unclaimed `cordicepts://` address shows the Host fallback note.

---

## M1 — Chromium Refresh 2023 Visual Chrome & Animations

**Gate:** First open on Omarchy looks and animates like opening Chromium for the first time, minus unused features. Follow `docs/DESIGN_TOKENS.md` exactly; do not invent sizes, radii, or colors. Every task in this milestone has a Visual Polish Gate.

### M1.1 — Slot Bridge, 4-edge Host layout, Theme Plugin, and shared UI stylesheet

- [ ] **M1.1** Host-managed Slot Bridge (`ctx.slots.register` + `ctx.effect()` teardown) + 4-edge Host layout (`top` / `bottom` / `left` / `right` / `hidden`, multi-edge, auto-computed Page View rectangle) + chrome visibility (`visible` / `hidden` / `auto-hide`) + optional hot-reloaded `chrome.css` + CSS Theme Tokens + auto-injected `cordicepts-ui.css` and SVG icon helper + Theme Core Plugin (Omarchy live theme default, Chromium Refresh 2023 auto light/dark fallback, `nativeTheme` site sync, `density: comfortable | compact`).

- **Goal:** Plugins register plain HTML/CSS/TS into named Slots through the Host-managed Slot Bridge with automatic teardown. Named slots include a compact `toolbar-widgets` Slot next to the URL bar (toolbar placement lands in M1.3) so plugins (Pomodoro, VPN status, live download speed) can mount small live badges/pills without touching the URL Bar plugin. The Host lays Chrome out on four edges (`top`, `bottom`, `left`, `right`) plus `hidden`; each chrome plugin's `edge` and `order` live in `cordis.yml`, and several edges can be active at once. The Host measures occupied edge thicknesses and places the `WebContentsView` at `x: left, y: top, width: winW - left - right, height: winH - top - bottom`. Default layout is Chromium Refresh 2023 (`tabs` + `toolbar` on `top`). Each chrome bar supports `visible`, `hidden`, and `auto-hide` (tucked bars contribute 0 thickness; a reveal command such as `Ctrl+L` is wired in M1.3 / M2.1). An optional `~/.config/cordicepts/chrome.css` is watched and live hot-reloaded. Theme Tokens from `docs/DESIGN_TOKENS.md` are applied by the Theme Core Plugin (Omarchy live theme when present, otherwise Chromium Refresh 2023 auto light/dark). The Host auto-injects `cordicepts-ui.css` (shared buttons, inputs, cards, badges, hover states) and a crisp single-stroke SVG icon helper (Chromium Refresh 2023 style, inherits `currentColor`) into every Slot and every `cordicepts://` page. The Theme plugin syncs dark/light mode to websites via Chromium's `nativeTheme.themeSource` (`prefers-color-scheme`) with an `auto | dark | light` override in `cordis.yml`, and exposes `density: comfortable | compact` (default `comfortable`, matching the Chromium `34px` / `40px` geometry in `docs/DESIGN_TOKENS.md`; lock exact compact sizes during the Visual Polish Gate).
- **Files:** `src/host/slots.ts`, `src/host/layout.ts` (or layout math in `src/host/window.ts` / `src/host/slots.ts`), `src/host/theme.ts`, `src/plugins/theme/`, `cordicepts-ui.css` and the SVG icon helper under `src/renderer/`, Slot CSS variable plumbing in `src/renderer/`, a `chrome.css` watcher, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** Tab Strip visuals (including vertical-tab adaptation, M1.2), URL bar, Overlay Slots, and menus.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover Slot register/teardown, token application, Omarchy vs. Chromium fallback selection, auto-injection of `cordicepts-ui.css` and the SVG icon helper into Slots and `cordicepts://` pages, `nativeTheme.themeSource` sync for `auto` / `dark` / `light`, the `density` option defaulting to `comfortable`, multi-edge Page View rectangle math, `hidden` / `auto-hide` contributing 0 thickness, and `chrome.css` hot-reload.
- **Visual Polish Gate:** Launch `pnpm dev` on Omarchy, verify tokens, Slot chrome, and Page View bounds against `docs/DESIGN_TOKENS.md`, and fix any jank or gaps before sign-off.
- **Manual Omarchy smoke test:** A throwaway Slot render uses the live Omarchy theme when available, and the Chromium light/dark fallback when not. A fixture Slot and a `cordicepts://` page both inherit `cordicepts-ui.css` buttons/cards and crisp SVG icons. Flip `auto` / `dark` / `light`: Chrome and a test website's `prefers-color-scheme` follow. Toggle `density` to `compact` and back. Move a fixture Slot to `left` or `bottom` (and use two edges at once): the page resizes into the remaining rectangle with no gaps. Toggle `hidden` and `auto-hide` (thickness goes to 0). Edit `~/.config/cordicepts/chrome.css` and see it apply live. Reloading the Theme Plugin does not drop the open page. Tokens match `docs/DESIGN_TOKENS.md`.

### M1.2 — Tab Strip Core Plugin

- [ ] **M1.2** Tab Strip Core Plugin: rounded active tab, favicons, loading spinner, **Pin Tab**, **Mute Tab**, crisp full-title + URL hover tooltips on shrunk tabs, badge hook (`ctx.tabs.setBadge` / `clearBadge`), Linux MPRIS media keys, `+` button, middle-click to close, smooth open/close/hover + drag-to-reorder animations, configurable `overflow: shrink | scroll` (default `shrink`), and adaptive layout (horizontal Chromium tabs on `top` / `bottom`, vertical tab list on `left` / `right`).

- **Goal:** A frameless Chromium-style tab strip (no window buttons) that is a stateless view over Host-owned tabs. Visuals and motion must match `docs/DESIGN_TOKENS.md`. Default `edge` is `top`. On `top` or `bottom` it renders horizontal Chromium Refresh 2023 tabs (34px height); on `left` or `right` it adapts into a clean vertical tab list (do not invent a width — measure the Slot and dial it in during the Visual Polish Gate). `+` / new tab opens `cordicepts://newtab` (or `homepage` later in M1.3). Middle-click closes a tab on the strip. Overflow defaults to Chromium `shrink`, with Firefox `scroll` configurable in `cordis.yml`. Hovering a shrunk tab shows a crisp tooltip with the tab's full title and URL. Include **Pin Tab** (a compact favicon-only tab pinned to the left of the strip) and **Mute Tab**. Expose a lightweight badge hook (`ctx.tabs.setBadge` / `clearBadge`, about 15 lines) and use it for the built-in audio/mute icon (click to mute). Other plugins must be able to attach a small icon without editing the Tab Strip. The Host wires Linux MPRIS hardware media keys (Play/Pause/Next) so they control in-page media such as YouTube or Plex.
- **Files:** `src/plugins/tab-strip/`, a thin Host MPRIS helper (e.g. `src/host/mpris.ts`) as needed, related Slot markup in `src/renderer/`, and tests under `tests/plugins/` and `tests/host/`.
- **Out of Scope:** Nav Controls, URL bar, Overlay Slots, the 3-dot menu, multi-window, live `moveToWindow` (M1.4), `tab-groups` (M3.9), cross-window Wayland tab tear-off dragging (post-v1.0.0), and post-v1 badge users (sleeping tabs, containers, workspaces, ad-block). Per-tab partitions, Sleeping Tabs, and Split-Screen are out of scope for v1.0.0.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover tab create/close/reorder against the Page Service, middle-click close, overflow mode, shrunk-tab hover tooltips (full title and URL), Pin Tab (favicon-only, stays left), Mute Tab, badge set/clear (including audio/mute), MPRIS Play/Pause/Next dispatch to in-page media, horizontal vs. vertical rendering from `edge`, and hot-reload that does not destroy Host tab state.
- **Visual Polish Gate:** Launch `pnpm dev` on Omarchy, verify the tab strip (horizontal and vertical) against `docs/DESIGN_TOKENS.md`, and fix any jank before sign-off.
- **Manual Omarchy smoke test:** Open, close (including middle-click), hover, and drag-reorder tabs. Shrink several tabs and hover one: a crisp tooltip shows its full title and URL. Favicon, spinner, and audio/mute badge appear correctly; the mute badge is clickable. Pin a tab: it collapses to a favicon and stays on the left. Play a YouTube or Plex video and use hardware Play/Pause/Next keys (MPRIS). Animations feel like Chromium (~160ms). Toggle overflow `shrink` vs `scroll`. Set `tabs.edge: left` (or `right`) in `cordis.yml`: the strip becomes a vertical list and the page resizes; set it back to `top` or `bottom` for horizontal tabs. Reloading the Tab Strip Plugin does not close or reload pages.

### M1.3 — Nav Controls, Pill URL Bar, and New Tab Plugin

- [ ] **M1.3** Nav Controls (Back/Forward/Reload) + Pill URL Bar Core Plugin (`ctx.omnibox` suggestions only, no built-in history/bookmarks/search, left-side **Site Info** icon) + `newtab` Core Plugin + startup `homepage` vs. blank new tab + middle-click opens links in background tabs.

- **Goal:** Back, Forward, and Reload work. The pill URL bar matches `docs/DESIGN_TOKENS.md` (32px, full pill radius, focus ring) and exposes only a `ctx.omnibox` suggestions hook — zero built-in history, bookmarks, or search (those plugins arrive later; an optional search plugin is not shipped in v1, but when one is enabled it may define a `bangs:` map in its `cordis.yml` config — for example `aw` → Arch Wiki, `gh` → GitHub, `yt` → YouTube — while Cordicepts still ships zero default search engine). The left side of the pill shows Chromium Refresh 2023's **Site Info** icon (HTTPS/TLS status) and a compact popover hook so `permissions` and `privacy` can later surface per-site controls (those sections land in M3.5). URL commit always treats `localhost`, IP addresses (for example `192.168.x.x`), `host:port` (for example `serenity:8080`), and `.local` / `.lan` / `.ts.net` / `.home` as direct URLs — never as search queries. The toolbar includes the compact `toolbar-widgets` Slot next to the pill URL bar. The toolbar (and URL bar) honor the Host visibility modes from M1.1; in `auto-hide`, `Ctrl+L` (wired in M2.1) reveals the URL bar temporarily, then tucks it away after navigation. The `newtab` Core Plugin claims `cordicepts://newtab`. Startup loads `homepage` if set, otherwise that page. `+` / `Ctrl+T` (wired in M2.1) still opens a blank themed new tab and will auto-focus the URL bar. Middle-clicking a link opens it in a background tab.
- **Files:** `src/plugins/nav-controls/`, `src/plugins/url-bar/`, `src/plugins/newtab/`, `src/host/omnibox.ts`, related Slot / page markup in `src/renderer/`, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** Overlay Slots, the 3-dot menu, keybindings, find-in-page, shipping history, bookmarks, or a search plugin, and the `permissions` / `privacy` sections inside the Site Info popover (M3.5).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover navigation state, URL commit (plain URL vs. rejected bare search with no engine; `localhost`, IP addresses, `host:port` such as `serenity:8080`, and `.local` / `.lan` / `.ts.net` / `.home` always treated as direct URLs), the Site Info icon reflecting HTTPS/TLS status and exposing a popover hook, an omnibox provider fixture, `homepage` vs. `cordicepts://newtab`, and middle-click background tabs.
- **Visual Polish Gate:** Launch `pnpm dev` on Omarchy, verify the toolbar and pill URL bar against `docs/DESIGN_TOKENS.md`, and fix any jank before sign-off.
- **Manual Omarchy smoke test:** Type a URL and go; Back/Forward/Reload work. Focus ring is visible. The left-side Site Info icon shows HTTPS/TLS status and opens a compact popover (empty of permission/privacy sections until M3.5). With no search plugin, a non-URL query does not silently search Google (or anything else). Typing `localhost`, an IP, `serenity:8080`, or a `.ts.net` / `.local` / `.lan` / `.home` host navigates directly and is never treated as a search. New Tab is the themed `newtab` plugin page. With `homepage` set, startup loads it; new tabs stay blank/themed. Middle-click a link: it opens in the background. Set the toolbar to `auto-hide`: the page goes frameless, and (once M2.1 lands) `Ctrl+L` reveals the URL bar, then tucks it away after navigation.

### M1.4 — Overlay Slots, Hover URL Pill, 3-dot Menu registry, and multi-window

- [ ] **M1.4** Tightly-sized Overlay Slots (bounding-box only, hidden when closed, click-outside dismiss) + bottom-left Hover URL Preview Pill + Host `ctx.menus` registry + Minimal 3-dot Menu Core Plugin + working multi-window + live `moveToWindow` and tab/window metadata.

- **Goal:** Overlay Slots never use a full-window transparent click-trap. The hover URL pill appears bottom-left over the page. `ctx.menus` is the registry for 3-dot App Menu and (later) right-click Context Menu items; plugins register and unregister their own items. The default App Menu plugin ships `New tab`, `New window`, `Reload cordis.yml / plugins`, and `Quit` only — zoom, DevTools, and Print items are registered later by those Core Plugins (M3.7). Multi-window works. The Host exposes live `ctx.tabs.moveToWindow(tabId, targetWindowId)` (reattach a `WebContentsView` to another open window without reloading) and generic plugin metadata (`tab.setMeta` / `window.setMeta`) so a later `workspaces` plugin — and the M3.2 "Move Tab to Window" menu item — can move live pages. Menu and pill sizes follow `docs/DESIGN_TOKENS.md`.
- **Files:** `src/host/overlays.ts`, `src/host/menus.ts`, `src/host/pages.ts` (move / metadata), `src/plugins/hover-url-pill/`, `src/plugins/app-menu/`, related Overlay markup in `src/renderer/`, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** Context menus (including the "Move Tab to Window" item, M3.2), find-in-page, downloads, permissions, Settings, the zoom / devtools / print plugins, and cross-window Wayland tab tear-off dragging (post-v1.0.0).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover Overlay bounds (tight to visible box, hidden when closed), click-outside dismiss, menu register/unregister, default menu actions, a second window getting its own Page Views, `moveToWindow` without reloading the page, and tab/window metadata round-trip.
- **Visual Polish Gate:** Launch `pnpm dev` on Omarchy, verify the hover pill and 3-dot menu against `docs/DESIGN_TOKENS.md`, and fix any jank before sign-off.
- **Manual Omarchy smoke test:** Hover a link: the pill shows the URL and does not steal page clicks. Open the 3-dot menu: it is tightly sized, dismisses on outside click, and every shipped item works — including New window. From a fixture or dev hook, move a live tab into the new window: the page does not reload. Reloading plugins does not drop pages.

---

## M2 — Power-Plugin Host Services

**Gate:** Real daily sites work with logins, OAuth, fullscreen, and homelab certs; Vimium-ready uniform `cordicepts://` hooks are in place; the Widevine Plugin toggles cleanly from OFF to ON; missing plugins fail closed with a clear fix suggestion.

### M2.1 — Command Service, Keybinding Engine, and Chromium Keybindings

- [ ] **M2.1** Host Command Service + shortcut-free Keybinding Engine (`ctx.keys`, multi-key sequences, `not-typing` guard) + Chromium Keybindings Core Plugin (all default shortcuts + `overrides` map, swappable for Vim) + everyday tab muscle memory.

- **Goal:** Named commands (`new-tab`, `close-tab`, `focus-url`, next/prev tab, reload, quit, `reopen-closed-tab`, etc.) live in the Command Service. The Host Keybinding Engine (`ctx.keys`) defines **zero** hardcoded shortcuts; it only matches keys, including native multi-key sequences (`g g`, `g t`) and a `not-typing` / site-passthrough guard for a future Vim Plugin. Electron `before-input-event` makes browser shortcuts win over pages. The `keybindings-chromium` Core Plugin registers all default Chromium shortcuts and an `overrides` map (for example `Ctrl+Q: null`). Later Plugins override earlier keybindings in `cordis.yml` order. Everyday muscle memory: `Ctrl+T` / `+` auto-focuses the URL bar, `Ctrl+L` focuses the URL bar (and reveals it when the toolbar is `auto-hide`, then tucks it away after navigation), and `Ctrl+Shift+T` reopens closed tabs (Page Service keeps a closed-tab stack).
- **Files:** `src/host/commands.ts`, `src/host/keys.ts`, `src/plugins/keybindings-chromium/`, closed-tab stack on the Page Service as needed, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** A Vim/Vimium Plugin itself, PageScript, `ctx.net`, `Ctrl+K` (registered by the `command-palette` plugin in M3.10), and `Ctrl+Shift+B` (registered by the Bookmarks plugin in M3.6).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover command dispatch, engine-level sequence matching, shortcut precedence, the `not-typing` guard, later-plugin and `overrides` map keybinding overrides, URL-bar auto-focus on new tab, and reopen-closed-tab.
- **Manual Omarchy smoke test:** `Ctrl+T` opens a tab and focuses the URL bar, `Ctrl+W`, `Ctrl+L`, `Ctrl+Tab`, `Ctrl+R`, and `Ctrl+Shift+T` work even when a page is focused. With the toolbar set to `auto-hide`, `Ctrl+L` reveals the URL bar, then it tucks away after navigation. Typing in a text field is not stolen. `Ctrl+Q` can be nulled via `overrides`. The same shortcuts work on `cordicepts://newtab`.

### M2.2 — PageScript Service (uniform on web and `cordicepts://`)

- [ ] **M2.2** `PageScript Service`: scoped JS + scoped per-site CSS + URL pattern matching + two-way `send` / `onMessage` + `ctx.effect()` teardown, running uniformly on web pages and `cordicepts://` internal pages.

- **Goal:** Plugins inject scoped JS and per-site CSS with URL pattern matching, torn down on reload so nothing leaks into open tabs. A main-process Plugin can talk to its injected PageScript over a scoped two-way `send` / `onMessage` channel (for future Vimium C, SponsorBlock, Bitwarden, and similar plugins). Coverage is identical on web pages and `cordicepts://` internal pages — zero Chrome-style dead zones.
- **Files:** `src/host/page-script.ts`, and tests under `tests/host/`.
- **Out of Scope:** Shipping a Vimium Plugin, `ctx.net`, and the Settings UI.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover JS/CSS inject and teardown, URL matching, two-way messaging, and the same behavior on `cordicepts://` fixtures as on web URLs.
- **Manual Omarchy smoke test:** A test PageScript styles or logs on a real site and on `cordicepts://newtab`, and echoes a message back to the main-process Plugin. After hot-reload, the old script/CSS is gone and the page is not refreshed or dropped.

### M2.3 — Network Hook pipeline and Privacy Core Plugin

- [ ] **M2.3** Host-owned `Network Hook (ctx.net)` single `webRequest` ordered pipeline + Privacy Core Plugin (3rd-party cookies blocked, GPC, optional `httpsOnly` and `stripTrackingParams` / **Copy Clean Link**, plus `cordis.yml` toggles for `site-data`, `private-windows`, and `user-agent`) + built-in password manager/autofill disabled.

- **Goal:** The Host owns the single Electron `webRequest` listener per hook (`onBeforeRequest`, `onBeforeSendHeaders`, `onHeadersReceived`) and dispatches Plugins in deterministic `cordis.yml` order (first cancel/redirect wins; header edits chain). The one `privacy` Core Plugin blocks 3rd-party cookies and sends Global Privacy Control. Optional `httpsOnly` in `cordis.yml` auto-upgrades public `http://` navigations to `https://`, automatically skipping `localhost`, LAN IPs (`192.168.x.x`, `10.x.x.x`, `172.16-31.x.x`, `127.x.x.x`), and `.local` / `.lan` / `.ts.net` / `.home`. Optional `stripTrackingParams` strips tracking parameters (`utm_*`, `fbclid`, `gclid`, `si`, and the same pattern) and registers a right-click **Copy Clean Link** item via `ctx.menus`. It also declares individual toggles for `site-data` (per-site wipe / clear-on-exit), `private-windows`, and `user-agent` overrides — implement the network defaults, `httpsOnly`, `stripTrackingParams` / Copy Clean Link, and the User-Agent override here; site-data clearing and private windows are implemented on this same plugin in M3.5. Chromium's built-in password manager and autofill are disabled.
- **Files:** `src/host/net.ts`, `src/plugins/privacy/`, Host autofill/password flags, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** An ad-blocker Plugin, a password vault Plugin, Widevine, and the actual private-window / site-data clearing behavior (M3.5).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover ordered cancel/redirect vs. chained header edits, Privacy Plugin network behavior, `httpsOnly` upgrades of public `http://` and skips for localhost / LAN / Tailscale / `.local` / `.lan` / `.home`, `stripTrackingParams` plus **Copy Clean Link**, UA override, schema toggles existing, and autofill/password manager being off.
- **Manual Omarchy smoke test:** Two test net Plugins run in `cordis.yml` order (first cancel wins; headers chain). 3rd-party cookies are blocked and GPC is visible. With `httpsOnly` on, a public `http://` site upgrades to `https://`, while `localhost`, a LAN IP, `serenity:8080`, and a `.ts.net` / `.local` address stay direct. With `stripTrackingParams` on, tracking parameters are stripped and right-click **Copy Clean Link** copies a clean URL. A UA override applies, and Chromium does not prompt to save passwords.

### M2.4 — Widevine gate, popups, fullscreen, certs, and Error page Plugin

- [ ] **M2.4** Widevine DRM Gate Plugin (**OFF by default**) + `target="_blank"` / OAuth popups (fail-closed if no handler) + HTML5 fullscreen video (hide all chrome slots on every edge) + `error` Core Plugin with "Proceed anyway" for self-signed certs and crashed-tab Reload.

- **Goal:** Castlabs ECS `components.whenReady()` is called only when the Widevine Plugin is enabled in `cordis.yml`. While OFF, there is zero Google CDM phone-home. While ON, DRM playback works on Omarchy. `target="_blank"` and OAuth popups work; if no plugin handles a popup/permission-style hook, fail closed with a rate-limited notify (full notify UI is M2.5). HTML5 fullscreen hides all chrome slots on every edge. The `error` Core Plugin claims `cordicepts://error` (offline / DNS / TLS) and provides a Chromium-style "Proceed anyway" path for self-signed certs. A crashed Page View also renders `cordicepts://error` with a one-click **Reload Tab** button and never takes down the browser. The M1.3 Site Info icon should reflect the tab's TLS / certificate status (including a self-signed cert after "Proceed anyway").
- **Files:** `src/plugins/widevine/`, `src/plugins/error/`, `src/host/popups.ts`, `src/host/fullscreen.ts`, `src/host/certs.ts`, error UI under `src/renderer/`, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** External-protocol / `xdg-open` handling (M2.6), the Notifications plugin (M2.5), themed JS/Basic Auth dialogs (M3.8), and everyday polish Plugins (context menu, find, downloads, permissions, session restore, private windows, Settings, CLI).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover Widevine staying OFF by default, `whenReady()` not called when OFF, popup/fullscreen (chrome hidden) / cert plumbing, the error plugin claiming `cordicepts://error`, and a crashed Page View rendering that page with a Reload Tab action without taking down the Host.
- **Visual Polish Gate:** Launch `pnpm dev` on Omarchy, verify the error page and fullscreen chrome-hide against `docs/DESIGN_TOKENS.md`, and fix any jank before sign-off.
- **Manual Omarchy smoke test:** Fresh profile: Widevine is OFF and no Google CDM traffic appears. Enable it in `cordis.yml`, reload, and confirm DRM playback. Test an OAuth popup, HTML5 fullscreen (chrome hidden on all four edges), and a homelab self-signed cert "Proceed anyway" on `cordicepts://error`. Crash or kill one tab's renderer: the browser stays up, that tab shows `cordicepts://error` with **Reload Tab**, and Reload restores the page.

### M2.5 — Event bus, Notify Hook, and Notifications (Toast) Core Plugin

- [ ] **M2.5** Standard Host event bus (`ctx.events`) + thin `ctx.notify` hook + swappable `notifications` (Toast) Core Plugin + rate-limited fail-closed errors with fix suggestions.

- **Goal:** `ctx.events` emits standard lifecycle events (`tab:*`, `window:*` including `window:focus` and `window:blur`, `config:*`, `plugin:error`, and `system:idle`) only — not a general-purpose second bus. A thin Host idle-time helper wraps Electron's `powerMonitor.getSystemIdleTime()` so timers and personal trackers know when the user switches away or steps away from the keyboard. `ctx.notify` is a thin hook. The `notifications` Core Plugin renders tightly-sized toast Overlay Slots. If no Notification Plugin is loaded, messages fall back to `cordicepts.log`. Fail-closed hook errors (no downloads / permissions / popups / external-links plugin, and the same pattern elsewhere) emit a rate-limited toast (or log) with an actionable fix suggestion, such as which plugin to enable in `cordis.yml`. When a plugin pauses because a required `inject` peer is missing (M0.3), emit an actionable toast that names the missing plugin.
- **Files:** `src/host/events.ts`, `src/host/notify.ts`, `src/plugins/notifications/`, toast Overlay markup in `src/renderer/`, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** External-links, downloads, and Settings UI.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover event emission (`window:focus`, `window:blur`, `system:idle`, and the idle-time helper), notify dispatch, log fallback when the plugin is disabled, rate-limiting of repeated fail-closed errors, and an actionable toast that names a missing required `inject` peer.
- **Visual Polish Gate:** Launch `pnpm dev` on Omarchy, verify toasts against `docs/DESIGN_TOKENS.md`, and fix any jank before sign-off.
- **Manual Omarchy smoke test:** Trigger a test notify and a repeated fail-closed error: a compact toast appears, repeats are rate-limited, and the message names a fix. Disable a required peer of a fixture plugin: a toast names the missing plugin and the dependent plugin stays paused. Disable the Notifications plugin: the same message lands in `cordicepts.log` only, with no crash.

### M2.6 — Protocol Hook and External Links Core Plugin

- [ ] **M2.6** Host `ctx.protocols` hook + replaceable `external-links` Core Plugin (confirmation prompt before `xdg-open` for `mailto:`, `magnet:`, and other external schemes).

- **Goal:** External URL schemes go through `ctx.protocols` so a future torrent or mail plugin can claim them. The default `external-links` Core Plugin shows a cancelable confirmation prompt, then calls `xdg-open`. This task also lands the shared, race-free **Handler Picker** used by claiming hooks (`ctx.protocols` here; later `ctx.downloads`, `ctx.permissions`, and the same pattern elsewhere): each registered plugin answers a fast `canHandle(item)` check; **0 matches** fail closed with a notify + fix suggestion; **1 match** runs immediately with no popup; **2+ matches** open a compact Handler Picker Overlay Slot, with an optional **"Remember this choice"** checkbox saved under a `handlers:` map in `cordis.yml` (comment-preserving YAML writes) that can be edited or cleared anytime. The same picker UI is reused when M0.4 `ctx.externalOpen` routing is `ask`, so the user chooses which window (or, once `workspaces` is enabled, which workspace) should open the URL.
- **Files:** `src/host/protocols.ts`, `src/host/handlers.ts` (shared Handler Picker), `src/plugins/external-links/`, prompt / picker Overlay markup in `src/renderer/`, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** A torrent or mail plugin itself, and everyday polish Plugins.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover default prompt-then-open, a plugin claiming a scheme, fail-closed behavior when the plugin is disabled, Handler Picker dispatch: 0 matches fail closed, 1 match runs immediately, 2+ matches show the picker, a remembered `handlers:` choice is reused until cleared, and `ctx.externalOpen` routing `ask` reuses the same picker to choose a window.
- **Visual Polish Gate:** Launch `pnpm dev` on Omarchy, verify the confirmation prompt against `docs/DESIGN_TOKENS.md`, and fix any jank before sign-off.
- **Manual Omarchy smoke test:** A `mailto:` or `magnet:` link shows a cancelable prompt, then opens via `xdg-open` on confirm. Disable the plugin: the link is blocked and a fix-suggestion notify appears. With a second fixture plugin that also `canHandle` the same scheme, the Handler Picker appears; "Remember this choice" writes to `handlers:` in `cordis.yml` and is reused; clearing that entry restores the picker. With two windows open and `ctx.externalOpen` routing set to `ask`, `cordicepts https://example.com` shows the picker and the chosen window gets the tab.

---

## M3 — Everyday Polish Plugins

**Gate:** Comfortable daily-driver browsing without missing core browser features.

### M3.1 — Plugin Storage, Secrets API, and Session Restore

- [ ] **M3.1** Host `Plugin Storage Service` (`~/.local/share/cordicepts/plugin-data/<plugin>/`) + thin per-plugin `ctx.secrets` API (Electron `safeStorage` / Linux keyring) + Session Restore Core Plugin (off by default, opt-in via `cordis.yml`).

- **Goal:** `ctx.storage` writes each Plugin's data under its own XDG data folder. The Host also exposes a thin per-plugin **Secrets API** (`ctx.secrets`: `get`, `set`, `delete`, scoped per plugin, backed by Electron `safeStorage` / the Linux keyring) so plugins never store API keys or OAuth tokens in plain-text `cordis.yml`. `cordicepts plugin remove` (M4.4) keeps `plugin-data/<plugin>/` by default. Session Restore is off by default; when enabled, it restores windows/tabs from Profile Data after a clean restart, debounced-saves tab state on tab changes so a crash or power loss never wipes open tabs, and never writes during a Private Window (M3.5).
- **Files:** `src/host/storage.ts`, `src/host/secrets.ts`, `src/plugins/session-restore/`, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** Context menu, find, downloads, permissions, and private windows (hooks only if needed for "do not write").
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover per-plugin storage isolation, `ctx.secrets` get/set/delete scoped per plugin (and never written into `cordis.yml`), session restore off-by-default vs. opt-in, and a debounced save on tab changes that can be restored after a simulated crash.
- **Manual Omarchy smoke test:** A test Plugin writes and rereads data from `plugin-data/<plugin>/`, and stores a fake API key via `ctx.secrets` that survives a restart and does not appear in `cordis.yml`. With restore off, a restart is blank (or `homepage`). With restore on, the last tabs return, including after killing the process mid-session (the debounced save already landed).

### M3.2 — Context Menu Core Plugin

- [ ] **M3.2** Right-click Context Menu Core Plugin on the `ctx.menus` registry (Copy, Paste, Open link in new tab, and **Move Tab to Window**).

- **Goal:** A tightly-sized Overlay Slot context menu, built on the M1.4 `ctx.menus` registry, with Copy, Paste, Open link in new tab, and **Move Tab to Window → [open windows / New Window]** (uses live `ctx.tabs.moveToWindow` from M1.4; the page does not reload). Other Plugins register their own items later (Downloads adds "Save Link As…", DevTools adds "Inspect Element", spellcheck adds suggestions) and unregister them cleanly when disabled.
- **Files:** `src/plugins/context-menu/`, Overlay markup in `src/renderer/`, and tests under `tests/plugins/`.
- **Out of Scope:** Find-in-page, downloads, Inspect Element (M3.7), permissions, and cross-window Wayland tab tear-off dragging (post-v1.0.0).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover the built-in actions (including Move Tab to Window / New Window without a reload), click-outside dismiss, and a fixture plugin adding/removing a menu item.
- **Manual Omarchy smoke test:** Right-click text, a link, and the page: Copy, Paste, and Open link in new tab work, the menu is tightly sized, and it dismisses on outside click without stealing later page clicks. Right-click a tab (or its menu entry) and move it to another open window or New Window: the live page does not reload.

### M3.3 — Find-in-Page

- [ ] **M3.3** Find-in-Page (`Ctrl+F`) Core Plugin.

- **Goal:** `Ctrl+F` opens a find bar, matches in the current Page View, and works on `cordicepts://` pages too. The keybinding is registered through `ctx.keys` / the Chromium keybindings plugin, not hardcoded in the Host.
- **Files:** `src/plugins/find-in-page/`, related UI in `src/renderer/`, and tests under `tests/plugins/`.
- **Out of Scope:** Downloads, permissions, and private windows.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover find next/prev and clear/teardown.
- **Manual Omarchy smoke test:** `Ctrl+F` finds text on a web page and on `cordicepts://newtab`.

### M3.4 — Downloads Core Plugin

- [ ] **M3.4** Host `ctx.downloads` (`will-download`) hook + replaceable Downloads Core Plugin (Chromium Refresh 2023 toolbar icon, compact Overlay Slot popover, `cordicepts://downloads`, saves to `~/Downloads`, `Ctrl+S` Save Page).

- **Goal:** Downloads go through `ctx.downloads`. The default plugin saves to `~/Downloads`, shows a toolbar download icon with a compact Overlay Slot popover (Chromium Refresh 2023 style), claims `cordicepts://downloads`, registers "Save Link As…" on the context menu, and owns **`Ctrl+S` Save Page**. If no Downloads plugin is loaded, the Host blocks the download and emits a rate-limited notify with a fix suggestion. When a second plugin also `canHandle` the same download (for example a later `gdrive-save` plugin claiming a `.pdf`), reuse the M2.6 Handler Picker rather than racing or first-wins.
- **Files:** `src/host/downloads.ts`, `src/plugins/downloads/`, toolbar / popover / page UI in `src/renderer/`, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** A torrent plugin, permissions, and private windows.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover destination, progress/complete state, the internal page registration, menu item registration, `Ctrl+S` Save Page, fail-closed behavior when the plugin is disabled, and Handler Picker reuse when a second fixture plugin also claims a file.
- **Manual Omarchy smoke test:** A download lands in `~/Downloads`, the toolbar icon and popover update, and `cordicepts://downloads` lists it. "Save Link As…" appears in the context menu. `Ctrl+S` saves the current page. Disable the plugin: the download is blocked, `Ctrl+S` is gone, and a fix-suggestion notify appears.

### M3.5 — Site Permissions, plus Privacy site-data and private windows

- [ ] **M3.5** Site Permissions Prompt Core Plugin (Chromium-style allow/block Overlay Slot for mic, camera, notifications, clipboard) + Privacy plugin behavior for Private / Incognito Windows and site-data clearing.

- **Goal:** Permission requests use a tightly-sized Overlay Slot (allow/block); if no Permissions plugin is loaded, the Host fails closed (deny) with a rate-limited fix-suggestion notify. Permission hooks reuse the M2.6 Handler Picker when two plugins `canHandle` the same request. Private windows and site-data clearing are **not** separate plugins — they are toggles on the existing `privacy` Core Plugin (`privacy.private-windows`, `privacy.site-data`). Private windows use an in-memory session (zero disk writes: no cookies, logins, or session restore on disk) and `--c-private-frame-bg` from `docs/DESIGN_TOKENS.md`. Site-data supports per-site wipe and clear-on-exit. Both plugins also surface their per-site controls in the M1.3 **Site Info** popover (camera, mic, notifications, and clear-site-data) so the URL-bar icon is the everyday entry point, not only the Overlay prompt.
- **Files:** `src/plugins/permissions/`, additions to `src/plugins/privacy/`, Host private-session split as needed, related Overlay markup, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** Settings UI, the CLI Control Plugin, and the public SDK package docs (M4).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover allow/block persistence for a normal profile, fail-closed deny when the Permissions plugin is disabled, a private session that writes nothing under `~/.local/share/cordicepts/`, and site-data wipe / clear-on-exit.
- **Manual Omarchy smoke test:** A site requesting mic/camera/notifications/clipboard shows a tight allow/block prompt. Opening the URL-bar Site Info popover shows those per-site permission controls and a clear-site-data action from `privacy`. A Private Window has a distinct header tint, login state does not persist after close, and nothing new is written to Profile Data. Per-site wipe and clear-on-exit work. Disable the Permissions plugin: the request is denied with a fix-suggestion notify.

### M3.6 — Bookmarks and History Core Plugins

- [ ] **M3.6** Bookmarks Core Plugin (`bookmarks.bar`: `off | newtab | always`, default `newtab`, `Ctrl+Shift+B`, plus standard `bookmarks.html` Import/Export) + History Core Plugin, both as `ctx.omnibox` providers and `cordicepts://` pages.

- **Goal:** Bookmarks and history are separate swappable plugins — neither is built into the URL bar. Bookmarks claims `cordicepts://bookmarks`, registers omnibox suggestions, shows a bookmarks bar controlled by `bookmarks.bar` (`off | newtab | always`, default `newtab`, toggleable with `Ctrl+Shift+B`), and includes standard `bookmarks.html` Import/Export so migrating from Edge/Chrome/Firefox is one click. History claims `cordicepts://history` and registers omnibox suggestions. Both register Settings deep-links and any relevant menu items through the existing registries.
- **Files:** `src/plugins/bookmarks/`, `src/plugins/history/`, bar / page UI in `src/renderer/`, and tests under `tests/plugins/`.
- **Out of Scope:** A search plugin, sync, and Optional Plugins.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover bar modes (including the `newtab` default), the `Ctrl+Shift+B` toggle, omnibox providers, both internal pages, and `bookmarks.html` import/export round-trip.
- **Manual Omarchy smoke test:** The bookmarks bar shows on New Tab only by default, hides and shows with `Ctrl+Shift+B`, and can be set to `always` or `off` in `cordis.yml`. Typing in the URL bar suggests history and bookmarks (not a web search). `cordicepts://bookmarks` and `cordicepts://history` open their plugin pages. Import a standard `bookmarks.html` from Edge/Chrome/Firefox and export one back out.

### M3.7 — Tiny removable Core Plugins: zoom, devtools, print, pdf-viewer, and spellcheck

- [ ] **M3.7** Tiny standalone `zoom`, `devtools`, `print`, `pdf-viewer`, and offline `spellcheck` Core Plugins (each removable; they register their own keybindings and `ctx.menus` items).

- **Goal:** Five independently removable Core Plugins, not one bundle. `zoom` owns per-site zoom and the 3-dot `− / 100% / +` items. `devtools` owns `F12` / Inspect, **`Ctrl+U` View Page Source**, and registers "Inspect Element" on the context menu (`pnpm dev` may still attach DevTools for development before this task). `print` owns `Ctrl+P` / Save to PDF. `pdf-viewer` owns in-tab PDF viewing; disabling it sends PDFs to the Downloads plugin (or an external viewer) instead. `spellcheck` is a tiny offline Core Plugin: a local dictionary (`en-US` default), right-click suggestions and "Add to dictionary" via `ctx.menus`, and zero Google web-service pings. Disabling any one of them removes its menu items and keybindings cleanly.
- **Files:** `src/plugins/zoom/`, `src/plugins/devtools/`, `src/plugins/print/`, `src/plugins/pdf-viewer/`, `src/plugins/spellcheck/`, related UI as needed, and tests under `tests/plugins/`.
- **Out of Scope:** Settings UI chrome beyond schema fields, themed JS/Basic Auth dialogs (M3.8), and any other tiny plugins.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover each plugin's command/menu registration and clean removal when `enabled: false` (including `Ctrl+U` on `devtools`), PDF handoff to downloads when the viewer is disabled, and spellcheck suggestions / "Add to dictionary" with no network calls.
- **Manual Omarchy smoke test:** Zoom, F12 / Inspect Element, `Ctrl+U` View Page Source, and Print / Save to PDF work from keys and menus. Right-click a misspelled word: local suggestions appear, "Add to dictionary" sticks, and no Google (or other) web-service pings go out. Disable each plugin one at a time: its items disappear and the feature is gone. Disable `pdf-viewer`: a PDF is downloaded (or opened externally) instead of shown in-tab.

### M3.8 — Themed site-dialogs Core Plugin

- [ ] **M3.8** Tiny removable `dialogs` Core Plugin: a clean themed modal overlay for JS `alert` / `confirm` / `prompt`, `beforeunload` ("Leave site?"), and HTTP Basic Auth prompts.

- **Goal:** Site dialogs use a themed Overlay Slot instead of raw Chromium/Electron prompts, so they match `docs/DESIGN_TOKENS.md` and work well for routers and homelab apps (HTTP Basic Auth) as well as ordinary JS dialogs and "Leave site?" (`beforeunload`). This is a replaceable Core Plugin. If it is disabled, the Host shows a minimal unthemed fallback so the page does not hang, plus a rate-limited notify with a fix suggestion.
- **Files:** `src/plugins/dialogs/`, Overlay markup in `src/renderer/`, Host dialog wiring as needed, and tests under `tests/plugins/` and `tests/host/`.
- **Out of Scope:** Site permissions (M3.5), the error page (M2.4), and Settings chrome.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover `alert` / `confirm` / `prompt`, `beforeunload`, HTTP Basic Auth, clean removal when `enabled: false`, and the Host fallback when the plugin is disabled.
- **Visual Polish Gate:** Launch `pnpm dev` on Omarchy, verify the dialog overlay against `docs/DESIGN_TOKENS.md`, and fix any jank before sign-off.
- **Manual Omarchy smoke test:** A page `alert` / `confirm` / `prompt` looks themed and returns the right value. Navigating away from a dirty page shows "Leave site?". A router or homelab HTTP Basic Auth prompt works. Disable the plugin: a minimal fallback still appears and a fix-suggestion notify is logged.

### M3.9 — Tab Groups Core Plugin

- [ ] **M3.9** Removable `tab-groups` Core Plugin: colored, collapsible tab folders in the Tab Strip (works in both horizontal and vertical mode).

- **Goal:** A replaceable Core Plugin that groups tabs into colored, collapsible folders in the Tab Strip, in both horizontal (`top` / `bottom`) and vertical (`left` / `right`) modes. Right-click items — **Add to Group**, **Rename/Color Group**, and **Ungroup** — register via `ctx.menus`. Group membership is stored with `tab.setMeta` (no new Host tab primitive). Disabling the plugin leaves tabs ungrouped without closing or reloading pages.
- **Files:** `src/plugins/tab-groups/`, related Slot markup only as needed, and tests under `tests/plugins/`.
- **Out of Scope:** Edge-style `workspaces` (post-v1.0.0), per-tab partitions, Sleeping Tabs, Split-Screen, and changes to Host tab ownership.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover add / rename / color / ungroup, collapse / expand, `tab.setMeta` persistence, horizontal and vertical rendering, and clean removal when `enabled: false`.
- **Visual Polish Gate:** Launch `pnpm dev` on Omarchy, verify tab groups (horizontal and vertical) against `docs/DESIGN_TOKENS.md`, and fix any jank before sign-off.
- **Manual Omarchy smoke test:** Create a group, color and rename it, collapse and expand it, and ungroup. Confirm it works with the tab strip on `top` and on `left`. Disable the plugin: tabs remain open and ungrouped.

### M3.10 — Command Palette Core Plugin (`Ctrl+K`)

- [ ] **M3.10** Removable `command-palette` Core Plugin (`Ctrl+K`): fast Overlay Slot switcher for open tabs, bookmarks, and plugin commands.

- **Goal:** A replaceable Core Plugin that opens a tight Overlay Slot on `Ctrl+K` (registered by this plugin, not hardcoded in the Host). It searches open tabs, bookmarks (via `ctx.omnibox` / optional inject — if bookmarks is disabled, those results are simply omitted), and commands registered through the Host `ctx.commands` service, so any plugin can expose actions to `Ctrl+K`. Keep any hook addition tiny; prefer extending `ctx.commands` over inventing a second bus.
- **Files:** `src/plugins/command-palette/`, Overlay markup in `src/renderer/`, a small `ctx.commands` extension in the Host if needed, and tests under `tests/plugins/` and `tests/host/`.
- **Out of Scope:** A general-purpose second event bus, AI Composer, `workspaces`, and Host-hardcoded `Ctrl+K`.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover search over open tabs, optional bookmark results via `ctx.omnibox` / inject, plugin-registered commands appearing in the palette, `Ctrl+K` binding owned by this plugin, and clean removal when `enabled: false`.
- **Visual Polish Gate:** Launch `pnpm dev` on Omarchy, verify the palette overlay against `docs/DESIGN_TOKENS.md`, and fix any jank before sign-off.
- **Manual Omarchy smoke test:** `Ctrl+K` opens a tight palette. Jump to an open tab, a bookmark (with bookmarks enabled), and a plugin command. Disable bookmarks: the palette still searches tabs and commands. Disable the plugin: `Ctrl+K` does nothing (no Host-hardcoded shortcut).

---

## M4 — AI-Hackability & Settings Experience

**Gate:** Visual Settings edits `cordis.yml` live, the Plugin Manager is searchable and categorized, an opt-in CLI inspects/reloads the running browser and lists live hooks, community plugins can be installed from a git URL, `cordicepts plugin new` scaffolds a starter, and an AI can one-shot a new local `.ts` Plugin from `docs/PLUGIN_API.md` and `cordicepts.d.ts`.

### M4.1 — Visual Settings Core Plugin (searchable Plugin Manager)

- [ ] **M4.1** Visual Settings Core Plugin (`cordicepts://settings` and `cordicepts://settings/<plugin>`): Obsidian-style searchable Plugin Manager, schema-generated UI (plus optional custom HTML panels), comment-preserving `cordis.yml` writes, category grouping, `enabled: false` toggles, gear-icon deep-links, and validated hot-reload.

- **Goal:** The replaceable `settings` Core Plugin claims `cordicepts://settings` via `ctx.pages` (so even the Plugin Manager itself is removable if a user only edits `cordis.yml` in a text editor). Every plugin declares **Plugin Metadata** (`name`, a 1-line `description`, `category`, and `tags`). `cordicepts://settings` is an Obsidian-style searchable Plugin Manager: instant search by name/description/tags, category and enabled/disabled filters, a `Core` vs `Local` badge, `Active` / `Disabled` / `Paused (missing dep)` / `Error` status, an on/off toggle (`enabled: false`), and a ⚙ jump to `cordicepts://settings/<plugin>`. When a plugin is in `Error` (isolated by the M0.3 error boundary), the Manager shows its stack trace plus one-click **Reload** and **Disable** buttons. Fields on each plugin page are generated from that Plugin's Schema and grouped by Plugin Category (`Appearance`, `Navigation`, `Privacy`, `System`, plus `User Plugins`). Complex plugins may supply a custom HTML settings panel. Toolbar and popover plugins may also add a gear icon that jumps there. Saving writes `~/.config/cordicepts/cordis.yml` with comment- and format-preserving YAML edits (including `enabled: false` without wiping a plugin's block, and without stripping the Host `handlers:` map of remembered Handler Picker choices) and triggers validated hot-reload (last-known-good stays running on error). PageScript and keybindings work here — no dead zone.
- **Files:** `src/plugins/settings/`, `src/renderer/settings.html` (and CSS/TS), Host schema-aggregation and comment-preserving YAML writes as needed, and tests under `tests/plugins/` and `tests/host/`.
- **Out of Scope:** The Unix-socket CLI, `cordicepts plugin install`, `cordicepts plugin new`, and `docs/PLUGIN_API.md`.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover schema-driven field generation, metadata-driven search and filters (name/description/tags, category, enabled/disabled), `Core` vs `Local` badges, status values (`Active` / `Disabled` / `Paused (missing dep)` / `Error`), an `Error` plugin showing its stack trace plus Reload/Disable actions, deep-links, comment preservation on write, `enabled: false`, a successful write + reload, and a syntax/schema error that rolls back with a banner.
- **Manual Omarchy smoke test:** Open Settings, search and filter the Plugin Manager, change a value (e.g. overflow or homepage), and see it apply without dropping tabs or stripping comments in `cordis.yml`. Jump to `cordicepts://settings/privacy` from the ⚙ icon. Toggle a plugin off and back on without losing its config. Confirm `Core` vs `Local` badges and status labels. Break a fixture plugin: it is marked `Error`, the stack trace is visible, **Reload** recovers it, and **Disable** turns it off without crashing the browser. Break the file: last-known-good stays, a banner explains why. `Ctrl+F` and `Ctrl+L` still work on the Settings page.

### M4.2 — Unix-socket CLI Control Plugin

- [ ] **M4.2** Opt-in local Unix-socket CLI Control Plugin (`cordicepts status`, `cordicepts reload`, `cordicepts hooks`, zero open TCP ports).

- **Goal:** When enabled in `cordis.yml`, a local Unix-socket CLI can print status, trigger a config/plugin reload, and run `cordicepts hooks` (prints all live Host hooks and running plugin services). No TCP port is opened. Disabled by default. This is the running-browser control channel; it is not the plugin-install or plugin-new command (M4.4).
- **Files:** `src/plugins/cli-control/`, CLI entry wiring, and tests under `tests/plugins/`.
- **Out of Scope:** Any remote/network control, `cordicepts plugin install`, `cordicepts plugin new`, an AI Composer, and the SDK write-up (M4.3).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover default-off, socket path, `status`, `reload`, `hooks` (Host hooks + running plugin services), and the guarantee that no TCP listener is started.
- **Manual Omarchy smoke test:** With the Plugin off, there is no socket. With it on, `cordicepts status`, `cordicepts reload`, and `cordicepts hooks` work (`hooks` lists live Host hooks and running plugin services), and `ss`/`lsof` show no TCP listen port.

### M4.3 — Plugin SDK, `PLUGIN_API.md`, typings, and examples

- [ ] **M4.3** Finalize the tiny typed Plugin SDK (`src/sdk/index.ts` / `types/host.d.ts`), auto-maintained `~/.config/cordicepts/plugins/cordicepts.d.ts`, concise `docs/PLUGIN_API.md`, and 2–3 minimal example Plugins.

- **Goal:** An AI or human can write a local `.ts` Plugin from `docs/PLUGIN_API.md` and `cordicepts.d.ts` / `types/host.d.ts` alone, drop it in `~/.config/cordicepts/plugins/` as a single file or a folder (with optional `package.json`), list it in `cordis.yml`, and debug it from structured `cordicepts.log` lines without reading the whole Host. The Host automatically keeps `~/.config/cordicepts/plugins/cordicepts.d.ts` up to date with every `ctx.*` hook, event name, and return type so editors and AI coders get exact autocomplete. `docs/PLUGIN_API.md` stays a short hook cheat-sheet (already started on `dev`) and is finalized here against the real typings, including the starter example.
- **Files:** `src/sdk/index.ts`, `types/host.d.ts`, Host logic that writes `~/.config/cordicepts/plugins/cordicepts.d.ts`, `docs/PLUGIN_API.md`, `examples/` (2–3 tiny Plugins), and tests that typecheck the examples.
- **Out of Scope:** A plugin store, sandboxing, packaging, and the git-install / plugin-new CLI (M4.4).
- **Automated check:** `pnpm test && pnpm typecheck`. Examples must typecheck against `types/host.d.ts`. A test must cover generating / updating `cordicepts.d.ts`.
- **Manual Omarchy smoke test:** Confirm `~/.config/cordicepts/plugins/cordicepts.d.ts` is written and stays in sync after a Host change. Follow `docs/PLUGIN_API.md` to load one example Plugin from a local path, see it work, break it, and get a clear log/banner without losing open tabs.

### M4.4 — `cordicepts plugin install`, `plugin new`, and `plugin remove`

- [ ] **M4.4** Host CLI commands `cordicepts plugin install <git-url>` (clone into `~/.config/cordicepts/plugins/<name>`, install `package.json` dependencies when present), `cordicepts plugin new <name>` (scaffold a starter plugin wired to `cordicepts.d.ts` and a `schemastery` schema), and `cordicepts plugin remove <name>` (keep `plugin-data/<name>/` by default; `--purge` deletes it), plus a short `docs/PLUGIN_API.md` note.

- **Goal:** A user-initiated Host CLI command clones a community plugin from an explicit git URL into `~/.config/cordicepts/plugins/<name>` and runs the dependency install if a `package.json` exists. It is not a plugin store and does not auto-download anything (ADR-003). After install, the user enables the plugin in `cordis.yml` (or Settings). `cordicepts plugin new <name>` scaffolds a ready-to-edit starter plugin in that same folder, wired to `cordicepts.d.ts` and a `schemastery` schema, so a human or AI can start a valid plugin in seconds. `cordicepts plugin remove <name>` removes the plugin files but keeps `~/.local/share/cordicepts/plugin-data/<name>/` by default; only `--purge` deletes that saved data. Document all three commands in `docs/PLUGIN_API.md`.
- **Files:** Host CLI wiring under `src/host/cli.ts` (or an adjacent CLI module), a tiny starter template, tests under `tests/host/`, and a short section in `docs/PLUGIN_API.md`.
- **Out of Scope:** A registry, auto-updates, signing, and sandboxing.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover clone destination, `package.json` install vs. a simple repo, refusal to invent a default registry, `plugin new` writing a typecheckable starter next to `cordicepts.d.ts`, and `plugin remove` keeping `plugin-data/<name>/` unless `--purge` is passed.
- **Manual Omarchy smoke test:** Run `cordicepts plugin new hello`, enable it in `cordis.yml`, and confirm it loads. Install a tiny test repo from a local or public git URL, see it land under `~/.config/cordicepts/plugins/<name>`, enable it, and confirm it loads. Write plugin data, run `cordicepts plugin remove hello`: the files are gone but `plugin-data/hello/` remains; rerun with `--purge` and confirm the data folder is deleted.

---

## M5 — v1.0.0 Hardening & Public Release

**Gate:** All 4 Open Risks are verified, `README.md` is community-ready, and `dev` is merged to `main` on Toby's approval and tagged `v1.0.0`.

### M5.1 — Open Risks verification and README

- [ ] **M5.1** End-to-end verification of all 4 Open Risks + clean community-ready `README.md` quickstart.

- **Goal:** Re-verify the four Open Risks from `SPEC.md` on Omarchy, and replace the stub README with a short community quickstart (install/run, XDG paths, first-run `cordis.yml`, how to add, `plugin new`, or `plugin install` a local Plugin, `docs/PLUGIN_API.md`, privacy/Widevine defaults, fail-closed hooks, 4-edge layout).
- **Files:** `README.md`, plus any minimal doc fix-ups discovered during verification (no new features).
- **Out of Scope:** New Host services, new Core Plugins, packaging (AppImage/PKGBUILD), and merging to `main`.
- **Automated check:** `pnpm test && pnpm typecheck` on a clean tree.
- **Manual Omarchy smoke test:** Confirm all four Open Risks: (1) Castlabs ECS on Wayland, and zero Google CDM phone-home while Widevine is OFF; (2) `WebContentsView` bounds stay aligned across Slot resize, edge moves, auto-hide, hot-reload, and HTML5 fullscreen chrome-hide on all four edges; (3) `PageScript` and `ctx.net` listeners tear down cleanly on hot-reload; (4) tightly-sized Overlay Slots focus, dismiss on outside click, and click-through correctly on Wayland. A new reader can follow the README to first run.

### M5.2 — Merge `dev` → `main` and tag `v1.0.0`

- [ ] **M5.2** Single `dev` → `main` PR (only after Toby's explicit approval) and tag `v1.0.0`.

- **Goal:** Open one PR from `dev` to `main`. Do not merge, force-push, or tag until Toby explicitly approves.
- **Files:** None besides the PR/tag metadata.
- **Out of Scope:** Further feature work, packaging, and any commit directly to `main`.
- **Automated check:** `pnpm test && pnpm typecheck` on the PR head.
- **Manual Omarchy smoke test:** Toby does a final daily-driver pass, then gives explicit approval to merge and tag `v1.0.0`.

---

## After v1.0.0

**#1 — Edge-style `workspaces` plugin.** Built on v1.0.0 Host primitives (`ctx.externalOpen`, `ctx.tabs.moveToWindow`, and tab/window metadata). Named persistent tab sets that open in their own window with a colored badge, remember their open tabs when closed, and share logins by default (optional isolation). External-link routing can then target a named workspace (or `ask`).

Also deferred until after v1.0.0: cross-window Wayland tab tear-off dragging; optional / personal Plugins (Vimium C–level hints, ad block, SponsorBlock, Bitwarden/1Password autofill, an optional `search` plugin that may define a `bangs:` map in `cordis.yml` while Cordicepts still ships zero default search engine, optional AI Composer); and packaging (AppImage/PKGBUILD). Per-tab partitions (Firefox Multi-Account Containers), Sleeping Tabs (`discard`), and in-browser Split-Screen are explicitly out of scope for v1.0.0 and can be added post-v1 if ever wanted.
