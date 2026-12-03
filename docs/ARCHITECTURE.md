# Cordicepts Architecture

A flat, boring map of the repo and the minimum Host contract. Read this before adding a file or a new abstraction. If a change needs a new Host service or a new folder layer, it does not belong in the current `ROADMAP.md` task — stop and ask Toby.

## Folder tree

```
src/host/          # Thin Host only: window, pages, slots, overlays, theme tokens,
                   # commands, keys, pageScript, net, storage, config, paths, flags,
                   # runtime, events, notify, menus, downloads, protocols, omnibox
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
| Page Service | `ctx.pages` | Live tabs and `WebContentsView` lifecycle + bounds (the source of truth for open pages), plus the pluggable `cordicepts://<name>` Internal Page Registry. A Plugin claims an address with `ctx.pages.register(name, { html, css, ts })`. Unclaimed addresses show a small Host fallback note with a fix suggestion. |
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
| Omnibox Hook | `ctx.omnibox` | URL bar suggestions only. The URL bar has zero built-in history, bookmarks, or search; those plugins (and an optional search plugin) register providers. |
| Menu Registry | `ctx.menus` | Right-click Context Menu and 3-dot App Menu items. Plugins register and unregister their own items cleanly. |
| Plugin Storage | `ctx.storage` | Per-plugin data under `~/.local/share/cordicepts/plugin-data/<plugin>/`. |

Core Plugins may expose their own Cordis services with `ctx.inject(...)` so other Plugins can extend them. The Tab Strip exposes a lightweight badge hook (`ctx.tabs.setBadge` / `clearBadge`, about 15 lines) so plugins such as audio/mute — and later sleeping tabs, containers, or ad-block status — can attach a small icon and click handler without modifying the Tab Strip.

Every Plugin exports a typed `schemastery` **Plugin Schema** (typically `export const Config = Schema.object({ ... })`) and a `category` (`Appearance`, `Navigation`, `Privacy`, `System`, or `User Plugins`). That schema is the source of truth for `cordis.yml` validation, last-known-good rollback, and auto-generated Settings fields. Complex plugins may also provide a custom HTML settings panel. `~/.config/cordicepts/cordis.yml` is the single config file for all plugin settings in v1.0.0; Settings writes it with comment- and format-preserving YAML edits. Every plugin supports `enabled: false` (pause without wiping config or comments) as well as deleting its block. Each plugin is reachable at `cordicepts://settings/<plugin>` (grouped by category); toolbar and popover plugins may add a gear icon that jumps there.

Local plugin names in `cordis.yml` resolve automatically to `~/.config/cordicepts/plugins/<name>.ts` (single-file, zero-dependency) or `~/.config/cordicepts/plugins/<name>/index.ts` (folder plugins may carry their own `package.json` and `node_modules`). `cordicepts plugin install <git-url>` clones into that folder and installs dependencies when needed.

**Fail-closed:** when no plugin handles a hook (downloads, permissions, popups, external links, and the same pattern elsewhere), the Host denies or blocks by default and emits a rate-limited `ctx.notify` error with a fix suggestion (for example, which plugin to enable in `cordis.yml`), plus a `cordicepts.log` line. See ADR-010.

**Handler Picker:** claiming hooks (`ctx.downloads`, `ctx.protocols`, `ctx.permissions`, and the same pattern elsewhere) never run plugins in parallel. Each registered plugin answers a fast `canHandle(item)` check (so a torrent plugin claims `.torrent` / `magnet:` and ignores a `.pdf`). Then: **0 matches** fail closed as above; **1 match** runs immediately with no popup; **2+ matches** (for example the built-in `downloads` plugin and a `gdrive-save` plugin both claiming a `.pdf`) open a compact Host **Handler Picker** Overlay Slot so the user chooses which plugin handles it. An optional **"Remember this choice"** checkbox is saved under a `handlers:` map in `cordis.yml` (comment-preserving YAML writes) and can be edited or cleared anytime.

**Sane grouping:** keep cohesive concerns in one Core Plugin with individual `cordis.yml` toggles (`privacy` bundles `site-data` clearing, `private-windows`, and `user-agent` overrides). Keep independently removable features as tiny Core Plugins (`zoom`, `devtools`, `print`, `pdf-viewer`, `downloads`, `notifications`).

## Anti-over-engineering rules

- Use **upstream `cordis`** directly. No custom plugin loader, no wrapper framework, no invented lifecycle.
- **No React, no bundler, no JSX.** UI is plain HTML/CSS/TS in `src/renderer/` mounted by the Slot Bridge. `.ts` Plugins load in-memory with no build step. Folder plugins may use their own `package.json` / `node_modules`; single-file plugins stay zero-dependency.
- **No abstract factory layers**, service locators, or "just in case" interfaces. One file per Host service; one folder per Plugin.
- The **Host owns all live tabs and Page Views**. UI Plugins are stateless views that re-attach on hot-reload and must never close, recreate, or reload open pages.
- Plugin order is **deterministic from `cordis.yml`**: later Plugins override earlier keybindings; Slot items follow `cordis.yml` order (optional numeric `order`).
- Invisible in-memory TypeScript loading and `ctx.effect()` teardown are the Plugin lifecycle. Do not add a compile step or a manual Electron IPC protocol for Slot UI.
- Keep the Host thin. Browser features belong in swappable Core Plugins (ADR-006, ADR-009, ADR-010). Do not hardcode shortcuts, downloads, menus, internal pages, or external-protocol handlers in the Host.
