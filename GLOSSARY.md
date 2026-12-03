# Cordicepts Glossary

Shared vocabulary for the owner, codebase, and AI coding agents. Use these exact terms in docs, code, and prompts.

- **Host:** The minimal Widevine-Electron + Cordis shell that owns the window, Page Views, Slots, config loader, and core hook/services. It is a thin fail-closed switchboard — browser features live in Plugins.
- **Plugin:** A Cordis TypeScript module loaded from `cordis.yml` whose registrations unwind cleanly on hot-reload via `ctx.effect()`.
- **Core Plugin:** A bundled Plugin that makes Cordicepts a usable browser (tab strip, URL bar, nav controls, theme, keybindings, privacy, downloads, and other M1–M4 Chrome), still replaceable or disableable via config.
- **Optional Plugin:** Any personal or community Plugin added on top of the Core Plugins (such as Vim hints, ad block, SponsorBlock, Bitwarden, or a search engine).
- **Plugin Category:** A plugin-declared grouping used by Settings: `Appearance`, `Navigation`, `Privacy`, `System`, or `User Plugins`.
- **Page View:** A single sandboxed Chromium web surface (`WebContentsView`) displaying one tab's web content.
- **Page Service:** The Host service (`ctx.pages`) that owns live tabs and Page View lifecycle, and also the pluggable `cordicepts://<name>` **Internal Page Registry**. Plugins claim addresses such as `newtab`, `error`, `settings`, `downloads`, `history`, and `bookmarks`. Unclaimed addresses show a small Host fallback note.
- **Slot:** A named UI region in the browser shell (such as a bar on any of the four edges, the compact `toolbar-widgets` Slot next to the URL bar, or a status bar) where a UI Plugin mounts plain HTML/CSS/TS.
- **Slot Bridge:** The Host mechanism that lets main-process Cordis Plugins register plain HTML/CSS/TS UI and message handlers into renderer Slots with automatic `ctx.effect()` teardown and zero manual Electron IPC.
- **PageScript Service:** The Host service that lets a Plugin inject and cleanly tear down scoped JS and per-site CSS (with URL pattern matching) inside a Page View, and talk to that script over a scoped two-way `send` / `onMessage` channel, without exposing raw Electron preload/IPC internals.
- **Chrome:** The browser's own UI around web pages (tab strip, toolbar, menus, find bar, overlays), rendered by Plugins inside Host Slots and Overlay Slots.
- **Theme Tokens:** Shared CSS variables exposed by the Host and populated by a Theme Plugin so every UI Plugin matches the active palette.
- **Overlay Slot:** A lightweight floating view layered above Page Views so menus, prompts, and status pills float over web content without shifting page layout.
- **Command Service:** The Host service that registers named browser actions so Keybinding Plugins and UI Plugins can trigger or remap them cleanly.
- **Keybinding Engine:** The shortcut-free Host service (`ctx.keys`) that matches keystrokes (including multi-key sequences such as `g g`) and a `not-typing` guard. The Host defines zero shortcuts; a Keybinding Plugin (such as `keybindings-chromium`) registers all bindings and an `overrides` map.
- **Network Hook:** The composable Host service (`ctx.net`) that lets Plugins intercept, block, or redirect requests before they leave the machine.
- **Notify Hook:** The thin Host hook (`ctx.notify`) for toasts and actionable errors. A swappable `notifications` Core Plugin renders them; if none is loaded, messages fall back to `cordicepts.log`.
- **Host Event Bus:** The small standard event bus (`ctx.events`) for lifecycle events: `tab:*`, `window:*` (including `window:focus` and `window:blur`), `config:*`, `plugin:error`, and `system:idle`. A thin Host idle-time helper wraps Electron's `powerMonitor.getSystemIdleTime()`. Feature extension between Plugins still uses Cordis `ctx.inject`, not a second general-purpose bus.
- **Fail-Closed:** When no Plugin handles a hook (downloads, permissions, popups, external links, and the same pattern elsewhere), the Host denies or blocks by default and emits a rate-limited `ctx.notify` error with a fix suggestion, plus a `cordicepts.log` line.
- **Handler Picker:** The compact Host Overlay Slot that resolves two or more Plugins claiming the same hook item (`ctx.downloads`, `ctx.protocols`, `ctx.permissions`, and the same pattern elsewhere). Each Plugin answers a fast `canHandle(item)` check; 0 matches fail closed, 1 match runs immediately, and 2+ matches show the picker. An optional "Remember this choice" is saved under a `handlers:` map in `cordis.yml` (comment-preserving writes) and can be edited or cleared anytime.
- **Plugin Storage:** The Host service (`ctx.storage`) that stores each Plugin's data under `~/.local/share/cordicepts/plugin-data/<plugin>/`.
- **Plugin Schema:** A Plugin's typed `schemastery` config declaration that drives `cordis.yml` validation, last-known-good rollback, and auto-generated fields in the Settings Plugin. Complex Plugins may also supply a custom HTML settings panel.
- **Profile Data:** Persistent cookies, site logins, and optional session state under `~/.local/share/cordicepts/`, separate from plain-text config and cache.
- **4-Edge Layout:** The Host chrome layout model. Plugins mount on `top`, `bottom`, `left`, or `right` (or `hidden`), with configurable `edge` and `order` in `cordis.yml`. Multiple edges can be active at once. The Host measures occupied edge thicknesses and places the Page View in the remaining rectangle. Default is Chromium Refresh 2023 (`tabs` + `toolbar` on `top`). See ADR-011.
- **Chrome Visibility:** Per-plugin mode for a chrome bar: `visible` (default), `hidden` (off until toggled), or `auto-hide` (tucked away for a frameless page; a reveal command such as `Ctrl+L` shows it, then tucks it away after navigation).
- **chrome.css:** An optional user stylesheet at `~/.config/cordicepts/chrome.css`, watched and live hot-reloaded by the Host for power-user Chrome tweaks (like a clean `userChrome.css`).
- **Safe Mode:** A `--safe-mode` boot that loads Core Plugins only, plus fault isolation on hot-reload so a broken Plugin never crashes open tabs.
