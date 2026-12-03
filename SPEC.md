# Cordicepts — Starter Spec (Weekend PoC & v1 Direction)

## Vision & Purpose
Build **Cordicepts**, Toby's personal, AI-hackable daily-driver Linux browser on Cordis's "everything is a plugin" architecture and plain-text config. The Host stays as small as possible; browser features live in swappable Cordis TypeScript Plugins. The project is public, with clean docs and plugin boundaries, so the open-source Linux community can run, extend, and fork it from day one.

## Privacy Stance ("Ungoogled Chromium — NO GOOGLE")
Strict zero-phone-home network policy: no telemetry, crash uploads, Safe Browsing pings, sync, or background Google services. No default search engine ships out of the box. Chromium's built-in password manager and autofill are disabled by default so users can plug in their own Password/Autofill Plugin (Bitwarden, 1Password, local vault, or none). Widevine DRM is gated behind a swappable Widevine Plugin that is **OFF by default** on first open, so Cordicepts is 100% zero-Google out of the box. Castlabs ECS `components.whenReady()` is only called when the Widevine Plugin is explicitly enabled in `cordis.yml`. Milestone 1 verifies Castlabs ECS makes zero Google CDM calls while that Plugin is disabled.

## Storage & Plugin Loading (Linux XDG Split)
- **Config:** `~/.config/cordicepts/cordis.yml` (plus `--config` override) for plain-text config, and `~/.config/cordicepts/plugins/` for local user Plugins (in addition to explicit paths or npm packages in `cordis.yml`). First run generates an explicit, commented starter `cordis.yml` listing every active Core Plugin (zero hidden magic; `--safe-mode` recovers if broken).
- **Data:** `~/.local/share/cordicepts/` for **Profile Data** (persistent cookies, logins, optional session state) and `~/.local/share/cordicepts/plugin-data/<plugin>/` for **Plugin Storage**.
- **Cache:** `~/.cache/cordicepts/` for Chromium cache and structured hot-reload logs (`cordicepts.log`).
- **v1 trust model:** Neovim/Hyprland style — plain readable local `.ts` files the user inspects themselves, with no built-in plugin store or auto-downloads; sandboxing is deferred to v2+ (see ADR-003).

## Host Primitives (Thin Host)
- Widevine-capable Electron + a single Cordis runtime in Electron's main process on Linux/Omarchy, single-instance lock (`cordicepts <url>` opens a tab in the running window), and multi-window support. An invisible in-memory TypeScript loader lets `.ts` Plugins run with zero manual build step.
- Window and sandboxed **Page View** (`WebContentsView`) lifecycle + bounds alignment. The Host owns live tabs and Page Views so UI Plugins stay stateless on hot-reload and never close or refresh open web pages.
- Named **Slots**, **Overlay Slots**, and a Host-managed **Slot Bridge** (`ctx.slots.register(...)`) that automatically mounts plain HTML/CSS/TS (no React or bundler, no manual Electron IPC), provides a typed message bridge, and tears down via `ctx.effect()`. Also **Theme Tokens**, **Command Service**, **PageScript Service** (scoped JS and scoped per-site CSS with URL pattern matching, unwound via `ctx.effect()`), and **Plugin Storage Service** (`ctx.storage`). Overlay Slots must size tightly to their visible bounding box, hide when closed, and dismiss on outside click (never full-window transparent overlays on Wayland).
- Composable **Network Hook** (`ctx.net`): the Host owns the single Electron `webRequest` listener per hook (`onBeforeRequest`, `onBeforeSendHeaders`, `onHeadersReceived`) and dispatches Plugins in deterministic `cordis.yml` order (first cancel/redirect wins; header edits chain in order) so Plugins never clobber each other.
- Keyboard shortcuts use Electron `before-input-event` so browser shortcuts win over web pages, with a `not-typing` / site-passthrough guard for future Vim Plugins. Internal browser pages (`cordicepts://newtab`, `cordicepts://settings`, error pages) run as normal `cordicepts://` Page Views and receive the exact same `PageScript` and `before-input-event` keybinding coverage as web pages — zero Chrome-style dead zones, so future Vimium C–level Plugins work everywhere.
- Core Plugins expose Cordis services (`ctx.inject`) so other Plugins can extend them (for example, 3-dot menu items or URL bar icons). Every Plugin declares a typed **Plugin Schema** (`schemastery`) that drives `cordis.yml` validation, last-known-good rollback, and auto-generated Settings Plugin UI fields.
- Clean standard Linux Chromium User-Agent by default (strips `Electron/...`; overridable per-site by Plugin).
- `target="_blank"` new tabs and OAuth popup windows, HTML5 fullscreen video, Chromium-style error pages with explicit "Proceed anyway" for self-signed HTTPS certs, and a confirmation prompt before handing external protocol links (`mailto:`, `magnet:`, etc.) to `xdg-open`.
- Validated hot-reload: validate `cordis.yml` before applying and keep the last-known-good config running with a non-blocking error banner on syntax errors; isolate broken Plugin errors so open tabs never crash; `--safe-mode` CLI flag boots Core Plugins only; deterministic `cordis.yml` order (later Plugins override earlier keybindings; UI Slot items follow `cordis.yml` order with an optional `order` number).

## Milestone 1 — Bootable Chromium-Looking Skeleton (Local Dev Runs)
- **First-open look:** Modeled on Chromium Refresh 2023 minus unused features. Frameless Chromium-style tab strip with no window buttons (Omarchy tiling style), rounded active tab, favicons, loading spinner, audio/mute icon, smooth tab open/close/hover and drag-to-reorder animations, and a configurable tab overflow mode (Chromium `shrink` default, Firefox `scroll` option).
- **Core Plugins:** Tab Strip, Nav Controls (back/forward/reload), Pill URL Bar (no default search engine; optional search engine in `cordis.yml`), Minimal 3-dot Menu (`New tab`, `New window`, zoom `- / 100% / +`, `Reload cordis.yml / plugins`, `Open DevTools`, `Quit`), Hover URL Preview Pill (bottom-left Overlay Slot), Theme Plugin (Omarchy live theme when detected, Chromium Refresh 2023 auto light/dark fallback), Chromium Keybindings Plugin (swappable for Vim), Privacy Core Plugin (block 3rd-party cookies, HTTPS-first, GPC), and Widevine DRM gate Plugin (off by default).
- **Startup:** Loads `homepage` from `cordis.yml` if set, otherwise a clean blank themed `cordicepts://newtab` page. New tabs (`+` / `Ctrl+T`) open a clean blank themed `cordicepts://newtab` page.
- **AI-hackability deliverables:** Tiny typed Plugin SDK (`types/host.d.ts`), concise `PLUGIN_AUTHORING.md` with examples, and structured hot-reload logs.
- **Tooling & verification:** `pnpm` + TypeScript + `Vitest` for headless unit tests covering Host services, config validation/rollback, the `ctx.net` pipeline, and Plugin lifecycle.

## Milestone 2 — Everyday Polish (Core Plugins on Thin Host Primitives)
Right-click Context Menu Plugin (Copy, Paste, Open in new tab, Inspect), Find-in-Page (`Ctrl+F`) Plugin, Downloads Plugin (`~/Downloads`), Site Permissions Prompt Plugin (Chromium-style allow/block overlay for mic/camera/notifications/clipboard), Session Restore Plugin (off by default, opt-in via `cordis.yml`), Private / Incognito Windows (in-memory session, zero disk writes, distinct header tint), basic visual Settings Core Plugin (reads/writes `cordis.yml` and triggers hot-reload), and an opt-in local Unix-socket CLI Control Plugin (zero open TCP ports).

## Explicitly Deferred / Out of Scope for M1–M2
- Optional/personal Plugins (Vim hints, ad block, SponsorBlock, Bitwarden/1Password autofill, history/bookmarks, optional AI Composer Plugin).
- AppImage/PKGBUILD packaging (local dev runs only until the PoC is proven).
- Chrome Web Store extensions (dropped permanently; see ADR-001).
- Untrusted Plugin sandboxing and a plugin store (deferred to v2+; v1 uses the Neovim/Hyprland trust model of plain readable local `.ts` files, see ADR-003).

## Open Risks to Validate in Milestone 1
1. Widevine-enabled Electron (e.g., Castlabs ECS) behavior on Omarchy/Wayland, and verifying zero Google CDM phone-home when the Widevine Plugin is disabled.
2. Keeping `WebContentsView` bounds aligned when Slot Plugins resize or hot-reload.
3. Clean teardown of `PageScript` and `Network Hook` listeners on hot-reload so nothing leaks into open tabs.
4. Tightly-sized Overlay Slot focus, click-outside dismiss, and click-through behavior on Wayland.
