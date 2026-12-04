# Cordicepts Plugin API

A concise, copy-paste-friendly cheat-sheet for humans and AI coders writing a local Plugin. Keep this file short.

For exact TypeScript autocomplete, use the Host-maintained `~/.config/cordicepts/plugins/cordicepts.d.ts` (the same contract as `types/host.d.ts`). To list what is actually live, run `cordicepts hooks`. Read this alongside `docs/ARCHITECTURE.md`, `GLOSSARY.md`, and ADR-010, and use the glossary terms exactly.

## Anatomy of a Plugin

A Plugin is a Cordis TypeScript module. It exports **Plugin Metadata** (`name`, a 1-line `description`, `category`, and `tags`), a typed `schemastery` **Plugin Schema**, and an `apply(ctx, config)` function. Everything it registers is torn down automatically via `ctx.effect()` on disable or hot-reload.

Local names in `cordis.yml` resolve to `~/.config/cordicepts/plugins/<name>.ts` (single-file, zero-dependency) or `~/.config/cordicepts/plugins/<name>/index.ts` (a folder plugin may carry its own `package.json` and `node_modules`). Every plugin supports `enabled: false` (pause without wiping config) as well as deleting its block. Settings live under that plugin's key in `~/.config/cordicepts/cordis.yml` and at `cordicepts://settings/<plugin>`. The replaceable `settings` Core Plugin also provides the searchable Plugin Manager at `cordicepts://settings` (search, filters, `Core` vs `Local` badge, status, on/off toggle, and a ⚙ jump to the plugin's page), so even the manager itself is removable.

Scaffold a starter with `cordicepts plugin new <name>`.

## Host hooks on `ctx`

The Host installs these services and nothing more. If a hook has no handler, it **fails closed**: the Host denies or blocks and emits a rate-limited `ctx.notify` error with a fix suggestion, plus a `cordicepts.log` line.

### `ctx.tabs`

Host tab primitives live here because the Host owns live Page Views: `moveToWindow(tabId, targetWindowId)` reattaches a live `WebContentsView` to another open window without reloading it, and `tab.setMeta` / `window.setMeta` store generic plugin metadata (used by the removable `tab-groups` Core Plugin, and later by `workspaces`). The replaceable `tabs` Core Plugin includes **Pin Tab** (a compact favicon-only tab pinned to the left) and **Mute Tab**, shows a crisp tooltip with the tab's full title and URL when you hover a shrunk tab, and adds a lightweight badge hook: `setBadge` / `clearBadge` attach a small icon and click handler to a tab. If you need badges, declare a required `inject` on `tabs`. The Host also wires Linux MPRIS hardware media keys (Play/Pause/Next) so they control in-page media such as YouTube or Plex.

### `ctx.slots`

`ctx.slots.register(name, { html, css, ts, onMessage })` mounts plain HTML/CSS/TS into a named Slot and tears it down via `ctx.effect()`. The Host auto-injects `cordicepts-ui.css` (shared buttons, inputs, cards, badges, hover states) and the SVG icon helper into every Slot and every `cordicepts://` page, so your UI inherits the Omarchy / Chromium Refresh 2023 theme automatically. Named slots include a compact `toolbar-widgets` Slot next to the URL bar for live pills (Pomodoro, VPN status, download speed). Each chrome plugin's `edge` (`top` | `bottom` | `left` | `right` | `hidden`), `order`, and `visibility` (`visible` | `hidden` | `auto-hide`) are set in `cordis.yml`. See [4-Edge Host Layout](#4-edge-host-layout).

### `ctx.downloads`

`will-download` hook. The replaceable `downloads` Core Plugin handles ordinary saves. Dispatch uses the [Handler Picker](#handler-picker-canhandle).

### `ctx.protocols`

External URL schemes (`magnet:`, `mailto:`, other `xdg-open` targets). The replaceable `external-links` Core Plugin prompts before `xdg-open`. Other plugins may claim a scheme. Dispatch uses the Handler Picker.

### `ctx.omnibox`

URL bar suggestions only. The URL bar has zero built-in history, bookmarks, or search; those plugins (and an optional search plugin) register providers here. URL commit always treats `localhost`, IP addresses, `host:port` (for example `serenity:8080`), and `.local` / `.lan` / `.ts.net` / `.home` as direct URLs, never as search queries. An optional `search` plugin may define a `bangs:` map in its `cordis.yml` config (for example `aw` → Arch Wiki, `gh` → GitHub, `yt` → YouTube) while Cordicepts still ships zero default search engine. The `url-bar` Core Plugin also owns the left-side **Site Info** icon (HTTPS/TLS status) and a compact popover hook so `permissions` and `privacy` plugins can surface per-site controls (camera, mic, notifications, clear-site-data) without editing the URL bar.

### `ctx.menus`

Right-click Context Menu and 3-dot App Menu items. Plugins register and unregister their own items cleanly. For example, the `privacy` plugin's optional `stripTrackingParams` toggle also registers a **Copy Clean Link** item, and `tab-groups` registers **Add to Group** / **Rename/Color Group** / **Ungroup**.

### `ctx.pages`

Live tabs and `WebContentsView` lifecycle (the source of truth for open pages), plus the pluggable `cordicepts://<name>` Internal Page Registry. Claim an address with `ctx.pages.register(name, { html, css, ts })`. Unclaimed addresses show a small Host fallback note with a fix suggestion. A crashed Page View is replaced with `cordicepts://error` and a one-click Reload Tab button; the browser stays up. `moveToWindow` and tab/window metadata are documented under `ctx.tabs`.

### `ctx.keys`

Shortcut-free Keybinding Engine: multi-key sequences (`g g`, `g t`) and a `not-typing` guard. The Host defines zero shortcuts; a Keybinding Plugin registers bindings and an `overrides` map. Bindings apply on web pages and `cordicepts://` pages.

### `ctx.notify`

Thin toast/error hook. The `notifications` Core Plugin renders toasts. If none is loaded, messages fall back to `cordicepts.log`. Fail-closed hook errors are rate-limited here.

### `ctx.pageScript`

Scoped JS and scoped per-site CSS with URL pattern matching, uniform on web and `cordicepts://`, plus a scoped two-way `send` / `onMessage` channel between a main-process Plugin and its injected PageScript, torn down via `ctx.effect()`.

### `ctx.net`

Host-owned single `webRequest` listener per hook. Plugins are dispatched in `cordis.yml` order (first cancel/redirect wins; header edits chain). The `privacy` Core Plugin uses this for optional `httpsOnly` upgrades (skipping localhost / LAN / Tailscale) and `stripTrackingParams`.

### `ctx.permissions`

Site permission prompts (mic, camera, notifications, clipboard, and the same pattern). Dispatch uses the Handler Picker. If no plugin handles a prompt, the Host denies it (fail-closed).

### `ctx.externalOpen`

Receives a URL from a second-instance launch or an external app click. A single-instance lock per profile/config (`app.requestSingleInstanceLock()`) routes those URLs to the running instance instead of spawning a conflicting process. Routing is configurable in `cordis.yml`: `last-focused` (default), `new-window`, a specific named workspace once `workspaces` is enabled, or `ask` (reuses the Handler Picker so the user chooses a window or workspace).

### `ctx.secrets`

Thin per-plugin secrets: `get`, `set`, and `delete`, scoped to your plugin and backed by Electron `safeStorage` / the Linux keyring. Use this for API keys and OAuth tokens. Never store secrets in plain-text `cordis.yml` — that file should stay safe to share as dotfiles.

### Other Host services

| Service | ctx | Notes |
| --- | --- | --- |
| Overlay Slots | `ctx.overlays` | Tightly-sized floating Chrome; hidden when closed; click-outside dismiss. |
| Theme Tokens | `ctx.theme` | CSS variables from `docs/DESIGN_TOKENS.md`. Also auto-injects `cordicepts-ui.css` and the SVG icon helper into every Slot and `cordicepts://` page. Syncs dark/light mode to websites via `nativeTheme.themeSource` (`auto`, `dark`, or `light` in `cordis.yml`) and exposes `density: comfortable` (default) or `compact`. |
| Command Service | `ctx.commands` | Named actions (`new-tab`, `reload`, …). Register a command here so the removable `command-palette` Core Plugin (`Ctrl+K`) can list it, along with open tabs and bookmarks (via `ctx.omnibox` / optional inject). |
| Plugin Storage | `ctx.storage` | Per-plugin data under `~/.local/share/cordicepts/plugin-data/<plugin>/`. `cordicepts plugin remove <name>` keeps this folder by default; only `--purge` deletes it. |
| Host Event Bus | `ctx.events` | Standard lifecycle events only (below). |

## Host Event Bus

`ctx.events` emits standard lifecycle events only. Do not turn this into a general-purpose second bus; plugin-to-plugin feature hooks use `ctx.inject`.

| Event | When |
| --- | --- |
| `tab:*` | Tab lifecycle (open, close, activate, navigate, and the same pattern). |
| `window:focus` / `window:blur` | The browser window gains or loses focus (including switching to another Hyprland window). |
| `window:*` | Other window lifecycle events. |
| `config:*` | Config load, reload, and validation/rollback. |
| `plugin:error` | A Plugin threw and was isolated by the error boundary. The Plugin Manager marks it `Error` and shows its stack trace plus **Reload** and **Disable** buttons. |
| `system:idle` | The user has been idle. A thin Host helper wraps Electron's `powerMonitor.getSystemIdleTime()`. |

## Handler Picker (`canHandle`)

Claiming hooks (`ctx.downloads`, `ctx.protocols`, `ctx.permissions`, and the same pattern elsewhere) never run plugins in parallel.

1. Each registered plugin answers a fast `canHandle(item)` check (a torrent plugin claims `.torrent` / `magnet:` and ignores a `.pdf`).
2. **0 matches** — fail closed, with a fix-suggestion notify.
3. **1 match** — run immediately, no popup.
4. **2+ matches** — the Host opens a compact **Handler Picker** Overlay Slot so the user chooses. An optional **"Remember this choice"** checkbox is saved under a `handlers:` map in `cordis.yml` (comment-preserving writes) and can be edited or cleared anytime.

The same picker UI is reused when `ctx.externalOpen` routing is `ask`, so the user chooses which window (or workspace) should open the URL.

## Peer plugins (`inject`)

Core Plugins may expose their own Cordis services so others can extend them. Declare `inject` for each peer, marking it **required** or **optional** (for example a Pomodoro plugin requires `tabs` and may optionally use `notify`). If a required peer is disabled or missing, your plugin pauses cleanly — it does not crash the Host or other plugins — and the Host emits an actionable `ctx.notify` toast that names the missing plugin. Every plugin lifecycle and listener is also wrapped in an error boundary, so a throw never takes down the browser; the Plugin Manager shows the stack trace with **Reload** and **Disable**. The exact `inject` syntax is in `cordicepts.d.ts`.

## 4-Edge Host Layout

Chrome mounts on `top`, `bottom`, `left`, `right`, or `hidden`. Multiple edges can be active at once. The Host measures occupied edge thicknesses and places the Page View at `x: left, y: top, width: winW - left - right, height: winH - top - bottom`. The default layout is Chromium Refresh 2023 (`tabs` + `toolbar` on `top`). Visibility is `visible`, `hidden`, or `auto-hide`. The default `tabs` plugin is horizontal on `top`/`bottom` and a vertical list on `left`/`right`. An optional `~/.config/cordicepts/chrome.css` is watched and live hot-reloaded by the Host.

## Starter plugin

`cordicepts plugin new pomodoro` writes a ready-to-edit starter wired to `cordicepts.d.ts` and a `schemastery` schema. A tiny toolbar-pill plugin looks like this:

```ts
import { Schema } from 'schemastery'

export const name = 'pomodoro'
export const description = 'Focus timer with a toolbar pill.'
export const category = 'User Plugins'
export const tags = ['focus', 'timer']
// Declare inject: required `tabs`, optional `notify`. Exact syntax is in cordicepts.d.ts.

export const Config = Schema.object({
  enabled: Schema.boolean().default(true),
  minutes: Schema.number().default(25),
})

export function apply(ctx, config) {
  ctx.slots.register('toolbar-widgets', {
    html: `<span class="pill">🍅 ${config.minutes}:00</span>`,
    css: `.pill { font: 12px sans-serif; padding: 0 8px; }`,
    ts: '',
  })
  ctx.events.on('window:blur', () => { /* pause when the window loses focus */ })
}
```

List it under `pomodoro:` in `cordis.yml` and hot-reload.

## CLI helpers

| Command | Purpose |
| --- | --- |
| `cordicepts hooks` | Print all live Host hooks and running plugin services. |
| `cordicepts plugin new <name>` | Scaffold a starter plugin in `~/.config/cordicepts/plugins/`, wired to `cordicepts.d.ts` and a `schemastery` schema. |
| `cordicepts plugin install <git-url>` | Clone a community plugin into that folder and install `package.json` dependencies when present (not a plugin store). |
| `cordicepts plugin remove <name>` | Remove the plugin files. Keeps `~/.local/share/cordicepts/plugin-data/<name>/` by default; pass `--purge` to delete that saved data too. |
