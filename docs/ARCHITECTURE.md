# Cordicepts Architecture

A flat, boring map of the repo and the minimum Host contract. Read this before adding a file or a new abstraction. If a change needs a new Host service or a new folder layer, it does not belong in the current `ROADMAP.md` task — stop and ask Toby.

## Folder tree

```
src/host/          # Thin Host only: window, pages, slots, overlays, theme tokens,
                   # commands, pageScript, net, storage, config, paths, flags, runtime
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
| Page Service | `ctx.pages` | Live tabs and `WebContentsView` lifecycle + bounds. The source of truth for open pages. |
| Slot Bridge | `ctx.slots` | `ctx.slots.register(name, { html, css, ts, onMessage })` mounts plain UI into a named Slot and tears it down via `ctx.effect()`. |
| Overlay Slots | `ctx.overlays` | Tightly-sized floating Chrome (bounding box only, hidden when closed, click-outside dismiss). |
| Theme Tokens | `ctx.theme` | CSS variables from `docs/DESIGN_TOKENS.md`, populated by the Theme Core Plugin. |
| Command Service | `ctx.commands` | Named actions (`new-tab`, `reload`, …) that keybinding and UI Plugins trigger or remap. |
| PageScript Service | `ctx.pageScript` | Scoped JS + scoped per-site CSS with URL pattern matching, uniform on web and `cordicepts://`, torn down via `ctx.effect()`. |
| Network Hook | `ctx.net` | Host-owned single `webRequest` listener per hook; Plugins are dispatched in `cordis.yml` order (first cancel/redirect wins; header edits chain). |
| Plugin Storage | `ctx.storage` | Per-plugin data under `~/.local/share/cordicepts/plugin-data/<plugin>/`. |

Core Plugins may expose their own Cordis services with `ctx.inject(...)` so other Plugins can extend them (for example, adding a 3-dot menu item or a URL-bar icon). Consume those services the ordinary Cordis way — do not invent a second event bus.

Every Plugin exports a typed `schemastery` **Plugin Schema** (typically `export const Config = Schema.object({ ... })`). That schema is the single source of truth for `cordis.yml` validation, last-known-good rollback, and auto-generated Settings fields.

## Anti-over-engineering rules

- Use **upstream `cordis`** directly. No custom plugin loader, no wrapper framework, no invented lifecycle.
- **No React, no bundler, no JSX.** UI is plain HTML/CSS/TS in `src/renderer/` mounted by the Slot Bridge. `.ts` Plugins load in-memory with no build step.
- **No abstract factory layers**, service locators, or "just in case" interfaces. One file per Host service; one folder per Plugin.
- The **Host owns all live tabs and Page Views**. UI Plugins are stateless views that re-attach on hot-reload and must never close, recreate, or reload open pages.
- Plugin order is **deterministic from `cordis.yml`**: later Plugins override earlier keybindings; Slot items follow `cordis.yml` order (optional numeric `order`).
- Invisible in-memory TypeScript loading and `ctx.effect()` teardown are the Plugin lifecycle. Do not add a compile step or a manual Electron IPC protocol for Slot UI.
- Keep the Host thin. Browser features belong in swappable Core Plugins (ADR-006, ADR-009).
