# Cordicepts Architecture

A flat, boring map of the repo and the minimum Host contract. Read this before adding a file or a new abstraction. If a change needs a new Host service or a new folder layer, it does not belong in the current `ROADMAP.md` task — stop and ask Toby.

## Folder tree

```
src/host/          # Thin Host only: window, pages, slots, overlays, theme tokens,
                   # commands, keys, pageScript, net, storage, config, paths, flags,
                   # runtime, events, notify, menus, downloads, protocols, omnibox,
                   # single-instance, externalOpen
src/plugins/       # Core Plugins, one folder each (theme, tab-strip, url-bar, …)
src/renderer/      # Plain HTML/CSS/TS mounted into Slots / Overlay Slots / cordicepts:// pages
src/sdk/           # Public Plugin SDK re-exports (types live in types/host.d.ts)
types/host.d.ts    # The typed contract Plugins import
tests/             # Vitest unit tests, mirroring src/ (tests/host/, tests/plugins/)
```

Do not add `src/core/`, `src/services/`, `src/infra/`, shared "utils" kitchen sinks, or a second plugin loader.

## Minimal Cordis service contract

Cordicepts runs **one** upstream Cordis runtime in the Electron **main** process. Plugins are ordinary Cordis TypeScript modules. The Host installs these services on `ctx` and nothing more:

| Service | ctx | Owns |
| --- | --- | --- |
| Page Service | `ctx.pages` | Live tabs and `WebContentsView` lifecycle + bounds (the source of truth for open pages), plus the pluggable `cordicepts://<name>` Internal Page Registry. A Plugin claims an address with `ctx.pages.register(name, { html, css, ts })`. Unclaimed addresses show a small Host fallback note with a fix suggestion. Also owns live `ctx.tabs.moveToWindow(tabId, targetWindowId)` (reattach a Page View to another open window without reloading) and generic plugin metadata (`tab.setMeta` / `window.setMeta`). A crashed Page View is replaced with `cordicepts://error` and a one-click Reload Tab button; the browser stays up. |
| Slot Bridge | `ctx.slots` | `ctx.slots.register(name, { html, css, ts, onMessage })` mounts plain UI into a named Slot and tears it down via `ctx.effect()`. Named slots include a compact `toolbar-widgets` Slot next to the URL bar, where plugins (Pomodoro, VPN status, live download speed) can mount small live badges/pills without touching the URL Bar plugin. |
| Overlay Slots | `ctx.overlays` | Tightly-sized floating Chrome (bounding box only, hidden when closed, click-outside dismiss). |
| Theme Tokens | `ctx.theme` | CSS variables from `docs/DESIGN_TOKENS.md`, populated by the Theme Core Plugin. |
| Command Service | `ctx.commands` | Named actions (`new-tab`, `reload`, …) that keybinding and UI Plugins trigger or remap. |
| Keybinding Engine | `ctx.keys` | Shortcut-free matching, including native multi-key sequences (`g g`, `g t`) and a `not-typing` guard. The Host defines zero shortcuts; `keybindings-chromium` (or a Vim plugin) registers all bindings and an `overrides` map (`Ctrl+Q: null`). |
| PageScript Service | `ctx.pageScript` | Scoped JS + scoped per-site CSS with URL pattern matching, uniform on web and `cordicepts://`, plus a scoped two-way `send` / `onMessage` channel between a main-process Plugin and its injected PageScript, torn down via `ctx.effect()`. |
| Network Hook | `ctx.net` | Host-owned single `webRequest` listener per hook; Plugins are dispatched in `cordis.yml` order (first cancel/redirect wins; header edits chain). |
| Host Event Bus | `ctx.events` | Standard lifecycle events only: `tab:*`, `window:*` (including `window:focus` and `window:blur`), `config:*`, `plugin:error`, and `system:idle`. A thin Host idle-time helper wraps Electron's `powerMonitor.getSystemIdleTime()`. Do not turn this into a general-purpose second bus; plugin-to-plugin feature hooks still use `ctx.inject`. |
| Notify Hook | `ctx.notify` | Thin toast/error hook. The `notifications` Core Plugin renders toasts. If no Notification Plugin is loaded, messages fall back to `cordicepts.log`. Fail-closed hook errors are rate-limited here. |
| Downloads Hook | `ctx.downloads` | `will-download` hook. The replaceable `downloads` Core Plugin handles saves. Dispatch uses the Host Handler Picker (`canHandle`; 0/1/2+ matches). If no plugin is loaded, the Host blocks the download and notifies with a fix suggestion. |
| Protocol Hook | `ctx.protocols` | External URL schemes (`magnet:`, `mailto:`, and other `xdg-open` targets). The replaceable `external-links` Core Plugin prompts before `xdg-open`. Other plugins may claim a scheme. Dispatch uses the Host Handler Picker (`canHandle`; 0/1/2+ matches). |
| Omnibox Hook | `ctx.omnibox` | URL bar suggestions only. The URL bar has zero built-in history, bookmarks, or search; those plugins (and an optional search plugin) register providers. URL commit always treats `localhost`, IP addresses, `host:port` (for example `serenity:8080`), and `.local` / `.lan` / `.ts.net` / `.home` as direct URLs, never as search queries. |
| External Open Hook | `ctx.externalOpen` | Receives a URL from a second-instance launch or an external app click. A single-instance lock per profile/config (`app.requestSingleInstanceLock()`) routes those URLs to the running instance. Routing is configurable in `cordis.yml`: `last-focused` (default), `new-window`, a specific named workspace once `workspaces` is enabled, or `ask` via the Host Handler Picker. |
| Menu Registry | `ctx.menus` | Right-click Context Menu and 3-dot App Menu items. Plugins register and unregister their own items cleanly. |
| Plugin Storage | `ctx.storage` | Per-plugin data under `~/.local/share/cordicepts/plugin-data/<plugin>/`. |

Core Plugins may expose their own Cordis services with Cordis `inject` so other Plugins can extend them. Plugins declare each peer as **required** or **optional** (for example a Pomodoro plugin requires `tabs` and may optionally use `notify`). If a required peer is disabled or missing, the plugin pauses cleanly and emits an actionable `ctx.notify` toast that names the missing plugin (the Plugin Manager shows `Paused (missing dep)`). The Host tab primitives (`ctx.tabs.moveToWindow`, `tab.setMeta` / `window.setMeta`) live on the Page Service because the Host owns live Page Views. The Tab Strip exposes a lightweight badge hook (`ctx.tabs.setBadge` / `clearBadge`, about 15 lines) so plugins such as audio/mute — and later sleeping tabs, containers, workspaces badges, or ad-block status — can attach a small icon and click handler without modifying the Tab Strip.

**4-Edge Host Layout:** The Host lays Chrome out on four edges — `top`, `bottom`, `left`, and `right` — plus `hidden`. Any chrome plugin (`tabs`, `toolbar`, `bookmarks`, and later sidebars or status bars) sets its `edge` and `order` in `cordis.yml`. Several edges can be active at once (for example vertical tabs on the `left`, a side panel on the `right`, and bars on `top` / `bottom`). The Host measures the four occupied edge thicknesses and places the active `WebContentsView` in the remaining rectangle (`x: left, y: top, width: winW - left - right, height: winH - top - bottom`). The default layout is pure Chromium Refresh 2023: `tabs` and `toolbar` on `top`. Each chrome bar also has a visibility mode: `visible` (default), `hidden` (off until toggled), or `auto-hide` (tucked away so the page is frameless; a reveal command such as `Ctrl+L` shows the URL bar, then tucks it away after navigation). When a bar is tucked or `hidden`, its edge thickness is zero. During HTML5 fullscreen video, the Host hides all chrome slots on every edge. The default `tabs` Core Plugin renders Chromium Refresh 2023 horizontal tabs on `top` / `bottom` and a vertical tab list on `left` / `right`. An optional `~/.config/cordicepts/chrome.css` is watched and live hot-reloaded by the Host for power-user UI tweaks (a clean `userChrome.css`). See ADR-011.

Every Plugin exports a typed `schemastery` **Plugin Schema** (typically `export const Config = Schema.object({ ... })`) plus **Plugin Metadata**: `name`, a 1-line `description`, a `category` (`Appearance`, `Navigation`, `Privacy`, `System`, or `User Plugins`), and `tags`. That schema is the source of truth for `cordis.yml` validation, last-known-good rollback, and auto-generated Settings fields. Complex plugins may also provide a custom HTML settings panel. `~/.config/cordicepts/cordis.yml` is the single config file for all plugin settings in v1.0.0; Settings writes it with comment- and format-preserving YAML edits. Every plugin supports `enabled: false` (pause without wiping config or comments) as well as deleting its block. The replaceable `settings` Core Plugin claims `cordicepts://settings` via `ctx.pages` (so even the Plugin Manager is removable if a user only edits `cordis.yml` in a text editor) and provides an Obsidian-style searchable Plugin Manager: instant search by name/description/tags, category and enabled/disabled filters, a `Core` vs `Local` badge, `Active` / `Disabled` / `Paused (missing dep)` / `Error` status, an on/off toggle (`enabled: false`), and a ⚙ jump to `cordicepts://settings/<plugin>` (grouped by category). Toolbar and popover plugins may also add a gear icon that jumps there.

Local plugin names in `cordis.yml` resolve automatically to `~/.config/cordicepts/plugins/<name>.ts` (single-file, zero-dependency) or `~/.config/cordicepts/plugins/<name>/index.ts` (folder plugins may carry their own `package.json` and `node_modules`). The Host automatically keeps `~/.config/cordicepts/plugins/cordicepts.d.ts` up to date so editors and AI coders get exact autocomplete for every `ctx.*` hook, event name, and return type. `docs/PLUGIN_API.md` is the concise hook cheat-sheet; `cordicepts hooks` prints all live Host hooks and running plugin services. `cordicepts plugin new <name>` scaffolds a ready-to-edit starter plugin in that folder, wired to `cordicepts.d.ts` and a `schemastery` schema. `cordicepts plugin install <git-url>` clones into that folder and installs dependencies when needed.

**Fail-closed:** when no plugin handles a hook (downloads, permissions, popups, external links, and the same pattern elsewhere), the Host denies or blocks by default and emits a rate-limited `ctx.notify` error with a fix suggestion (for example, which plugin to enable in `cordis.yml`), plus a `cordicepts.log` line. See ADR-010.

**Handler Picker:** claiming hooks (`ctx.downloads`, `ctx.protocols`, `ctx.permissions`, and the same pattern elsewhere) never run plugins in parallel. Each registered plugin answers a fast `canHandle(item)` check (so a torrent plugin claims `.torrent` / `magnet:` and ignores a `.pdf`). Then: **0 matches** fail closed as above; **1 match** runs immediately with no popup; **2+ matches** (for example the built-in `downloads` plugin and a `gdrive-save` plugin both claiming a `.pdf`) open a compact Host **Handler Picker** Overlay Slot so the user chooses which plugin handles it. An optional **"Remember this choice"** checkbox is saved under a `handlers:` map in `cordis.yml` (comment-preserving YAML writes) and can be edited or cleared anytime. The same picker UI is reused when `ctx.externalOpen` routing is `ask`, so the user chooses which window (or, once `workspaces` is enabled, which workspace) should open the URL.

**Sane grouping:** keep cohesive concerns in one Core Plugin with individual `cordis.yml` toggles (`privacy` bundles `site-data` clearing, `private-windows`, and `user-agent` overrides). Keep independently removable features as tiny Core Plugins (`zoom`, `devtools`, `print`, `pdf-viewer`, `spellcheck`, `dialogs`, `downloads`, `notifications`).

## Anti-over-engineering rules

- Use **upstream `cordis`** directly. No custom plugin loader, no wrapper framework, no invented lifecycle.
- **No React, no bundler, no JSX.** UI is plain HTML/CSS/TS in `src/renderer/` mounted by the Slot Bridge. `.ts` Plugins load in-memory with no build step. Folder plugins may use their own `package.json` / `node_modules`; single-file plugins stay zero-dependency.
- **No abstract factory layers**, service locators, or "just in case" interfaces. One file per Host service; one folder per Plugin.
- The **Host owns all live tabs and Page Views**. UI Plugins are stateless views that re-attach on hot-reload and must never close, recreate, or reload open pages.
- Plugin order is **deterministic from `cordis.yml`**: later Plugins override earlier keybindings; Slot items follow `cordis.yml` order (optional numeric `order`).
- Invisible in-memory TypeScript loading and `ctx.effect()` teardown are the Plugin lifecycle. Do not add a compile step or a manual Electron IPC protocol for Slot UI.
- Keep the Host thin. Browser features belong in swappable Core Plugins (ADR-006, ADR-009, ADR-010, ADR-011). Do not hardcode shortcuts, downloads, menus, internal pages, external-protocol handlers, chrome edge positions, or the Plugin Manager in the Host.
