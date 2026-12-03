# Cordicepts Roadmap — v1.0.0

## How to use this roadmap

**One task at a time.** Do not skip ahead, do not stub features, do not expand scope. Work only on the single open task from this file.

A task is done ONLY when:

1. `pnpm test && pnpm typecheck` pass
2. Toby signs off on that task's manual Omarchy smoke test

Do not check the box, start the next task, or open a `dev` → `main` PR until those two are true. Implementation follows this roadmap (`M0`–`M5` to `v1.0.0`); `SPEC.md` is the product vision, not a license to enlarge a task.

Personal / Optional Plugins and packaging come **after** `v1.0.0`.

---

## M0 — Bootable Thin Host & Zero-Google Shell

**Gate:** A frameless window opens a real site on Omarchy/Wayland, makes zero Google background calls, and hot-reloads a test plugin without dropping the page.

### M0.1 — Repo scaffold

- [ ] **M0.1** Repo scaffold (`pnpm`, TypeScript, `Vitest`, Castlabs ECS Electron, upstream `cordis`, `schemastery`, `yaml`) and scripts (`dev`, `test`, `typecheck`).

- **Goal:** A clean, installable TypeScript Electron repo that boots Castlabs ECS Electron, depends on upstream `cordis`, `schemastery`, and `yaml`, and has passing `pnpm dev`, `pnpm test`, and `pnpm typecheck` scripts.
- **Files:** `package.json`, `pnpm-lock.yaml`, `tsconfig.json`, `vitest.config.ts`, `.gitignore`, a minimal `src/host/main.ts` entry, and a placeholder test under `tests/`. No other source trees yet.
- **Out of Scope:** XDG paths, `cordis.yml`, the Cordis runtime, windows, Page Views, Plugins, and any UI.
- **Automated check:** `pnpm test && pnpm typecheck`. A unit test must pass, and `package.json` must expose `dev`, `test`, and `typecheck`.
- **Manual Omarchy smoke test:** `pnpm install` and `pnpm dev` launch without error on Omarchy (a bare Electron window is enough).

### M0.2 — XDG paths, starter config, validation, and Safe Mode

- [ ] **M0.2** Linux XDG paths, explicit commented first-run `cordis.yml`, `schemastery` validation + last-known-good rollback, structured reload log, `--config` and `--safe-mode`.

- **Goal:** Config, Profile Data, and cache land in the standard XDG split. First run writes a commented starter `~/.config/cordicepts/cordis.yml` listing every Core Plugin. Invalid YAML/schema keeps the last-known-good config running and logs a clear error. `--config` overrides the config path; `--safe-mode` loads Core Plugins only.
- **Files:** `src/host/paths.ts`, `src/host/config.ts`, `src/host/log.ts`, `src/host/cli.ts`, a starter template (e.g. `src/host/templates/cordis.yml`), and tests under `tests/host/`.
- **Out of Scope:** Loading real Plugins, the Slot Bridge, windows, and network hooks.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover XDG path resolution, first-run generation, schema rejection, last-known-good rollback, `--config`, and `--safe-mode`.
- **Manual Omarchy smoke test:** First launch creates the three XDG dirs and a readable starter `cordis.yml`. A broken save leaves the previous config running and appends a clear error to `~/.cache/cordicepts/cordicepts.log`. `--safe-mode` boots.

### M0.3 — Cordis runtime, TypeScript loader, and fault isolation

- [ ] **M0.3** Single-process Cordis runtime + invisible in-memory TypeScript loader + file-watcher hot-reload + Plugin fault isolation.

- **Goal:** One Cordis runtime in the Electron main process loads local `.ts` Plugins with no build step, watches them, and hot-reloads via `ctx.effect()` teardown. A thrown Plugin error shows a non-blocking banner and never crashes the Host or open tabs.
- **Files:** `src/host/runtime.ts`, `src/host/loader.ts`, `src/host/reload.ts`, a tiny test Plugin fixture, and tests under `tests/host/`.
- **Out of Scope:** Slot Bridge UI, Theme/Tab Strip Plugins, `ctx.net`, and window chrome.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover in-memory `.ts` loading, hot-reload teardown, and a broken Plugin that cannot take down the runtime.
- **Manual Omarchy smoke test:** Load a trivial local test Plugin, edit it, and confirm it reloads. Break the Plugin on purpose: the Host stays up, a non-blocking error appears, and (once a page exists) the page is not dropped.

### M0.4 — Frameless window, Page Service, and zero-Google shell

- [ ] **M0.4** Frameless Omarchy/Wayland window, Host Page Service, strict zero-Google Chromium switches, clean Linux Chromium User-Agent, `cordicepts://newtab` & `cordicepts://error`, and single-instance lock.

- **Goal:** A frameless window (no OS titlebar or min/max/close buttons) opens a real site in a Host-owned `WebContentsView`. Chromium starts with strict zero-Google / zero-phone-home flags, a clean Linux Chromium User-Agent (no `Electron/…`), `cordicepts://newtab` and `cordicepts://error` pages, and a single-instance lock so `cordicepts <url>` reuses the running window.
- **Files:** `src/host/window.ts`, `src/host/pages.ts`, `src/host/flags.ts`, `src/host/ua.ts`, `src/host/protocol.ts`, `src/host/single-instance.ts`, `src/renderer/newtab.html`, `src/renderer/error.html`, and tests under `tests/host/`.
- **Out of Scope:** Tab Strip, Nav Controls, URL bar, Overlay Slots, Theme Plugin, and menus.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover User-Agent stripping, zero-Google switch list, `cordicepts://` protocol registration, Page View lifecycle, and single-instance URL handoff.
- **Manual Omarchy smoke test:** On Omarchy/Wayland, a frameless window opens a real site, DevTools/`wireshark`/logs show no Google background calls, `cordicepts https://example.com` adds a tab in the existing window, and a bad cert/URL shows `cordicepts://error`.

---

## M1 — Chromium Refresh 2023 Visual Chrome & Animations

**Gate:** First open on Omarchy looks and animates like opening Chromium for the first time, minus unused features. Follow `docs/DESIGN_TOKENS.md` exactly; do not invent sizes, radii, or colors.

### M1.1 — Slot Bridge and Theme Plugin

- [ ] **M1.1** Host-managed Slot Bridge (`ctx.slots.register` + `ctx.effect()` teardown) + CSS Theme Tokens + Theme Core Plugin (Omarchy live theme default, Chromium Refresh 2023 auto light/dark fallback).

- **Goal:** Plugins register plain HTML/CSS/TS into named Slots through the Host-managed Slot Bridge with automatic teardown. Theme Tokens from `docs/DESIGN_TOKENS.md` are applied by the Theme Core Plugin (Omarchy live theme when present, otherwise Chromium Refresh 2023 auto light/dark).
- **Files:** `src/host/slots.ts`, `src/host/theme.ts`, `src/plugins/theme/`, Slot CSS variable plumbing in `src/renderer/`, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** Tab Strip, URL bar, Overlay Slots, and menus.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover Slot register/teardown, token application, and Omarchy vs. Chromium fallback selection.
- **Manual Omarchy smoke test:** A throwaway Slot render uses the live Omarchy theme when available, and the Chromium light/dark fallback when not. Reloading the Theme Plugin does not drop the open page. Tokens match `docs/DESIGN_TOKENS.md`.

### M1.2 — Tab Strip Core Plugin

- [ ] **M1.2** Tab Strip Core Plugin: rounded active tab, favicons, loading spinner, audio/mute icon, `+` button, smooth open/close/hover + drag-to-reorder animations, configurable `overflow: shrink | scroll` (default `shrink`).

- **Goal:** A frameless Chromium-style tab strip (no window buttons) that is a stateless view over Host-owned tabs. Visuals and motion must match `docs/DESIGN_TOKENS.md`. `+` / new tab opens `cordicepts://newtab` (or `homepage` later in M1.3). Overflow defaults to Chromium `shrink`, with Firefox `scroll` configurable in `cordis.yml`.
- **Files:** `src/plugins/tab-strip/`, related Slot markup in `src/renderer/`, and tests under `tests/plugins/`.
- **Out of Scope:** Nav Controls, URL bar, Overlay Slots, the 3-dot menu, and multi-window.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover tab create/close/reorder against the Page Service, overflow mode, and hot-reload that does not destroy Host tab state.
- **Manual Omarchy smoke test:** Open, close, hover, and drag-reorder tabs. Favicon, spinner, and audio/mute icons appear correctly. Animations feel like Chromium (~160ms). Toggle overflow `shrink` vs `scroll`. Reloading the Tab Strip Plugin does not close or reload pages.

### M1.3 — Nav Controls and Pill URL Bar

- [ ] **M1.3** Nav Controls (Back/Forward/Reload) + Pill URL Bar Core Plugin (focus ring, no default search engine, optional search template in `cordis.yml`, startup `homepage` vs. blank new tab).

- **Goal:** Back, Forward, and Reload work. The pill URL bar matches `docs/DESIGN_TOKENS.md` (32px, full pill radius, focus ring). There is no default search engine; an optional template may be set in `cordis.yml`. Startup loads `homepage` if set, otherwise `cordicepts://newtab`. `+` / `Ctrl+T` (wired in M2.1) still opens a blank themed new tab.
- **Files:** `src/plugins/nav-controls/`, `src/plugins/url-bar/`, related Slot markup in `src/renderer/`, and tests under `tests/plugins/`.
- **Out of Scope:** Overlay Slots, the 3-dot menu, keybindings, and find-in-page.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover navigation state, URL commit (plain URL vs. rejected bare search with no engine), optional search template, and `homepage` vs. `cordicepts://newtab`.
- **Manual Omarchy smoke test:** Type a URL and go; Back/Forward/Reload work. Focus ring is visible. With no search engine, a non-URL query does not silently search Google (or anything else). With `homepage` set, startup loads it; new tabs stay blank/themed.

### M1.4 — Overlay Slots, Hover URL Pill, 3-dot Menu, and multi-window

- [ ] **M1.4** Tightly-sized Overlay Slots (bounding-box only, hidden when closed, click-outside dismiss) + bottom-left Hover URL Preview Pill + Minimal 3-dot Menu Core Plugin + working multi-window.

- **Goal:** Overlay Slots never use a full-window transparent click-trap. The hover URL pill appears bottom-left over the page. The 3-dot menu offers `New tab`, `New window`, zoom `- / 100% / +`, `Reload cordis.yml`, `Open DevTools`, and `Quit`. Multi-window works. Menu and pill sizes follow `docs/DESIGN_TOKENS.md`.
- **Files:** `src/host/overlays.ts`, `src/plugins/hover-url-pill/`, `src/plugins/app-menu/`, related Overlay markup in `src/renderer/`, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** Context menus, find-in-page, downloads, permissions, and Settings.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover Overlay bounds (tight to visible box, hidden when closed), click-outside dismiss, menu actions, and a second window getting its own Page Views.
- **Manual Omarchy smoke test:** Hover a link: the pill shows the URL and does not steal page clicks. Open the 3-dot menu: it is tightly sized, dismisses on outside click, and every item works — including New window and zoom. Reloading plugins does not drop pages.

---

## M2 — Power-Plugin Host Services

**Gate:** Real daily sites work with logins, OAuth, fullscreen, and homelab certs; Vimium-ready uniform `cordicepts://` hooks are in place; the Widevine Plugin toggles cleanly from OFF to ON.

### M2.1 — Command Service, shortcut interception, and Chromium Keybindings

- [ ] **M2.1** Host Command Service + `before-input-event` interception (with `not-typing` and site-passthrough guard) + Chromium Keybindings Core Plugin (swappable for Vim).

- **Goal:** Named commands (`new-tab`, `close-tab`, `focus-url`, next/prev tab, reload, quit, etc.) live in the Command Service. Electron `before-input-event` makes browser shortcuts win over pages. A `not-typing` / site-passthrough guard is available so a future Vim Plugin can ignore keys in text inputs. The Chromium Keybindings Core Plugin is swappable via `cordis.yml`. Later Plugins override earlier keybindings in `cordis.yml` order.
- **Files:** `src/host/commands.ts`, `src/host/input.ts`, `src/plugins/keybindings-chromium/`, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** A Vim/Vimium Plugin itself, PageScript, and `ctx.net`.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover command dispatch, shortcut precedence, the `not-typing` guard, and later-plugin keybinding overrides.
- **Manual Omarchy smoke test:** `Ctrl+T`, `Ctrl+W`, `Ctrl+L`, `Ctrl+Tab`, and `Ctrl+R` work even when a page is focused. Typing in a text field is not stolen. The same shortcuts work on `cordicepts://newtab`.

### M2.2 — PageScript Service (uniform on web and `cordicepts://`)

- [ ] **M2.2** `PageScript Service`: scoped JS + scoped per-site CSS + URL pattern matching + `ctx.effect()` teardown, running uniformly on web pages and `cordicepts://` internal pages.

- **Goal:** Plugins inject scoped JS and per-site CSS with URL pattern matching, torn down on reload so nothing leaks into open tabs. Coverage is identical on web pages and `cordicepts://` internal pages (new tab, settings later, error pages) — zero Chrome-style dead zones for a future Vimium C–level Plugin.
- **Files:** `src/host/page-script.ts`, and tests under `tests/host/`.
- **Out of Scope:** Shipping a Vimium Plugin, `ctx.net`, and the Settings UI.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover JS/CSS inject and teardown, URL matching, and the same behavior on `cordicepts://` fixtures as on web URLs.
- **Manual Omarchy smoke test:** A test PageScript styles or logs on a real site and on `cordicepts://newtab` and `cordicepts://error`. After hot-reload, the old script/CSS is gone and the page is not refreshed or dropped.

### M2.3 — Network Hook pipeline and Privacy Core Plugin

- [ ] **M2.3** Host-owned `Network Hook (ctx.net)` single `webRequest` ordered pipeline + Privacy Core Plugin (3rd-party cookies blocked, HTTPS-first, GPC) + built-in password manager/autofill disabled.

- **Goal:** The Host owns the single Electron `webRequest` listener per hook (`onBeforeRequest`, `onBeforeSendHeaders`, `onHeadersReceived`) and dispatches Plugins in deterministic `cordis.yml` order (first cancel/redirect wins; header edits chain). The Privacy Core Plugin blocks 3rd-party cookies, enables HTTPS-first, and sends Global Privacy Control. Chromium's built-in password manager and autofill are disabled.
- **Files:** `src/host/net.ts`, `src/plugins/privacy/`, Host autofill/password flags, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** An ad-blocker Plugin, a password vault Plugin, and Widevine.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover ordered cancel/redirect vs. chained header edits, Privacy Plugin behavior, and autofill/password manager being off.
- **Manual Omarchy smoke test:** Two test net Plugins run in `cordis.yml` order (first cancel wins; headers chain). 3rd-party cookies are blocked, HTTPS-first and GPC are visible, and Chromium does not prompt to save passwords.

### M2.4 — Widevine gate, popups, fullscreen, certs, and external links

- [ ] **M2.4** Widevine DRM Gate Plugin (**OFF by default**) + `target="_blank"` / OAuth popups + HTML5 fullscreen video + explicit "Proceed anyway" for self-signed certs + `xdg-open` confirmation for `mailto:` / `magnet:`.

- **Goal:** Castlabs ECS `components.whenReady()` is called only when the Widevine Plugin is enabled in `cordis.yml`. While OFF, there is zero Google CDM phone-home. While ON, DRM playback works on Omarchy. `target="_blank"` and OAuth popups, HTML5 fullscreen, a Chromium-style "Proceed anyway" cert path, and a confirmation prompt before `xdg-open` for external protocols all work.
- **Files:** `src/plugins/widevine/`, `src/host/popups.ts`, `src/host/fullscreen.ts`, `src/host/certs.ts`, `src/host/external-protocols.ts`, cert/error UI under `src/renderer/`, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** Everyday polish Plugins (context menu, find, downloads, permissions, session restore, private windows, Settings, CLI).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover Widevine staying OFF by default, `whenReady()` not called when OFF, popup/fullscreen/cert/external-protocol plumbing.
- **Manual Omarchy smoke test:** Fresh profile: Widevine is OFF and no Google CDM traffic appears. Enable it in `cordis.yml`, reload, and confirm DRM playback. Test an OAuth popup, HTML5 fullscreen, a homelab self-signed cert "Proceed anyway", and a cancelable `mailto:` / `magnet:` prompt.

---

## M3 — Everyday Polish Plugins

**Gate:** Comfortable daily-driver browsing without missing core browser features.

### M3.1 — Plugin Storage and Session Restore

- [ ] **M3.1** Host `Plugin Storage Service` (`~/.local/share/cordicepts/plugin-data/<plugin>/`) + Session Restore Core Plugin (off by default, opt-in via `cordis.yml`).

- **Goal:** `ctx.storage` writes each Plugin's data under its own XDG data folder. Session Restore is off by default; when enabled, it restores windows/tabs from Profile Data after a clean restart and never writes during a Private Window (M3.4).
- **Files:** `src/host/storage.ts`, `src/plugins/session-restore/`, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** Context menu, find, downloads, permissions, and private windows (hooks only if needed for "do not write").
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover per-plugin storage isolation and session restore off-by-default vs. opt-in.
- **Manual Omarchy smoke test:** A test Plugin writes and rereads data from `plugin-data/<plugin>/`. With restore off, a restart is blank (or `homepage`). With restore on, the last tabs return.

### M3.2 — Context Menu Core Plugin

- [ ] **M3.2** Right-click Context Menu Core Plugin (Copy, Paste, Open link in new tab, Inspect).

- **Goal:** A tightly-sized Overlay Slot context menu with Copy, Paste, Open link in new tab, and Inspect. Other Plugins may add items later through a Cordis service hook.
- **Files:** `src/plugins/context-menu/`, Overlay markup in `src/renderer/`, and tests under `tests/plugins/`.
- **Out of Scope:** Find-in-page, downloads, and permissions.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover the four actions and click-outside dismiss.
- **Manual Omarchy smoke test:** Right-click text, a link, and the page: the four actions work, the menu is tightly sized, and it dismisses on outside click without stealing later page clicks.

### M3.3 — Find-in-Page and Downloads

- [ ] **M3.3** Find-in-Page (`Ctrl+F`) Core Plugin + Downloads Core Plugin (`~/Downloads` + minimal indicator).

- **Goal:** `Ctrl+F` opens a find bar, matches in the current Page View, and works on `cordicepts://` pages too. Downloads save to `~/Downloads` with a minimal indicator in Chrome.
- **Files:** `src/plugins/find-in-page/`, `src/plugins/downloads/`, related UI in `src/renderer/`, and tests under `tests/plugins/`.
- **Out of Scope:** Permissions prompts and private windows.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover find next/prev, clear/teardown, download destination, and a basic progress/complete state.
- **Manual Omarchy smoke test:** `Ctrl+F` finds text on a web page and on `cordicepts://newtab`. A download lands in `~/Downloads` and the indicator updates.

### M3.4 — Site Permissions and Private Windows

- [ ] **M3.4** Site Permissions Prompt Core Plugin (Chromium-style allow/block Overlay Slot for mic, camera, notifications, clipboard) + Private / Incognito Windows (in-memory session, zero disk writes, distinct header tint).

- **Goal:** Permission requests use a tightly-sized Overlay Slot (allow/block). Private windows use an in-memory session (zero disk writes: no cookies, logins, or session restore on disk) and `--c-private-frame-bg` from `docs/DESIGN_TOKENS.md`.
- **Files:** `src/plugins/permissions/`, `src/host/private-window.ts` (and Page Service session split as needed), related Overlay markup, and tests under `tests/host/` and `tests/plugins/`.
- **Out of Scope:** Settings UI, the CLI Control Plugin, and the public SDK package docs (M4).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover allow/block persistence for a normal profile, and a private session that writes nothing under `~/.local/share/cordicepts/`.
- **Manual Omarchy smoke test:** A site requesting mic/camera/notifications/clipboard shows a tight allow/block prompt. A Private Window has a distinct header tint, login state does not persist after close, and nothing new is written to Profile Data.

---

## M4 — AI-Hackability & Settings Experience

**Gate:** Visual Settings edits `cordis.yml` live, an opt-in CLI inspects/reloads the running browser, and an AI can one-shot a new local `.ts` Plugin.

### M4.1 — Visual Settings Core Plugin

- [ ] **M4.1** Visual Settings Core Plugin (`cordicepts://settings`): auto-generated from `schemastery` Plugin Schemas, reads/writes `cordis.yml`, triggers hot-reload, and supports `PageScript` and keybindings.

- **Goal:** `cordicepts://settings` is a normal Page View. Fields are generated from each Plugin's Schema. Saving writes `cordis.yml` and triggers validated hot-reload (last-known-good stays running on error). PageScript and Chromium keybindings work here — no dead zone.
- **Files:** `src/plugins/settings/`, `src/renderer/settings.html` (and CSS/TS), Host schema-aggregation as needed, and tests under `tests/plugins/`.
- **Out of Scope:** The Unix-socket CLI and `PLUGIN_AUTHORING.md`.
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover schema-driven field generation, a successful write + reload, and a syntax/schema error that rolls back with a banner.
- **Manual Omarchy smoke test:** Open Settings, change a value (e.g. overflow or homepage), and see it apply without dropping tabs. Break the file: last-known-good stays, a banner explains why. `Ctrl+F` and `Ctrl+L` still work on the Settings page.

### M4.2 — Unix-socket CLI Control Plugin

- [ ] **M4.2** Opt-in local Unix-socket CLI Control Plugin (`cordicepts status`, `cordicepts reload`, zero open TCP ports).

- **Goal:** When enabled in `cordis.yml`, a local Unix-socket CLI can print status and trigger a config/plugin reload. No TCP port is opened. Disabled by default.
- **Files:** `src/plugins/cli-control/`, CLI entry wiring, and tests under `tests/plugins/`.
- **Out of Scope:** Any remote/network control, an AI Composer, and the SDK write-up (M4.3).
- **Automated check:** `pnpm test && pnpm typecheck`. Tests must cover default-off, socket path, `status` and `reload`, and the guarantee that no TCP listener is started.
- **Manual Omarchy smoke test:** With the Plugin off, there is no socket. With it on, `cordicepts status` and `cordicepts reload` work, and `ss`/`lsof` show no TCP listen port.

### M4.3 — Plugin SDK, authoring guide, and examples

- [ ] **M4.3** Finalize the tiny typed Plugin SDK (`src/sdk/index.ts` / `types/host.d.ts`), concise `PLUGIN_AUTHORING.md`, and 2–3 minimal example Plugins.

- **Goal:** An AI or human can write a local `.ts` Plugin from `PLUGIN_AUTHORING.md` and `types/host.d.ts` alone, drop it in `~/.config/cordicepts/plugins/` (or a `cordis.yml` path), and debug it from structured `cordicepts.log` lines without reading the whole Host.
- **Files:** `src/sdk/index.ts`, `types/host.d.ts`, `PLUGIN_AUTHORING.md`, `examples/` (2–3 tiny Plugins), and tests that typecheck the examples.
- **Out of Scope:** A plugin store, sandboxing, and packaging.
- **Automated check:** `pnpm test && pnpm typecheck`. Examples must typecheck against `types/host.d.ts`.
- **Manual Omarchy smoke test:** Follow `PLUGIN_AUTHORING.md` to load one example Plugin from a local path, see it work, break it, and get a clear log/banner without losing open tabs.

---

## M5 — v1.0.0 Hardening & Public Release

**Gate:** All 4 Open Risks are verified, `README.md` is community-ready, and `dev` is merged to `main` on Toby's approval and tagged `v1.0.0`.

### M5.1 — Open Risks verification and README

- [ ] **M5.1** End-to-end verification of all 4 Open Risks + clean community-ready `README.md` quickstart.

- **Goal:** Re-verify the four Open Risks from `SPEC.md` on Omarchy, and replace the stub README with a short community quickstart (install/run, XDG paths, first-run `cordis.yml`, how to add a local Plugin, privacy/Widevine defaults).
- **Files:** `README.md`, plus any minimal doc fix-ups discovered during verification (no new features).
- **Out of Scope:** New Host services, new Core Plugins, packaging (AppImage/PKGBUILD), and merging to `main`.
- **Automated check:** `pnpm test && pnpm typecheck` on a clean tree.
- **Manual Omarchy smoke test:** Confirm all four Open Risks: (1) Castlabs ECS on Wayland, and zero Google CDM phone-home while Widevine is OFF; (2) `WebContentsView` bounds stay aligned across Slot resize and hot-reload; (3) `PageScript` and `ctx.net` listeners tear down cleanly on hot-reload; (4) tightly-sized Overlay Slots focus, dismiss on outside click, and click-through correctly on Wayland. A new reader can follow the README to first run.

### M5.2 — Merge `dev` → `main` and tag `v1.0.0`

- [ ] **M5.2** Single `dev` → `main` PR (only after Toby's explicit approval) and tag `v1.0.0`.

- **Goal:** Open one PR from `dev` to `main`. Do not merge, force-push, or tag until Toby explicitly approves.
- **Files:** None besides the PR/tag metadata.
- **Out of Scope:** Further feature work, packaging, and any commit directly to `main`.
- **Automated check:** `pnpm test && pnpm typecheck` on the PR head.
- **Manual Omarchy smoke test:** Toby does a final daily-driver pass, then gives explicit approval to merge and tag `v1.0.0`.

---

## After v1.0.0

Optional / personal Plugins (Vimium C–level hints, ad block, SponsorBlock, Bitwarden/1Password autofill, history/bookmarks, optional AI Composer) and packaging (AppImage/PKGBUILD) are explicitly out of scope for this roadmap.
