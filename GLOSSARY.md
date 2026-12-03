# Cordicepts Glossary

Shared vocabulary for the owner, codebase, and AI coding agents. Use these exact terms in docs, code, and prompts.

- **Host:** The minimal Widevine-Electron + Cordis shell that owns the window, Page Views, Slots, config loader, and core services.
- **Plugin:** A Cordis TypeScript module loaded from `cordis.yml` whose registrations unwind cleanly on hot-reload via `ctx.effect()`.
- **Core Plugin:** A bundled Plugin that makes Cordicepts a usable browser (tab strip, URL bar, nav controls, theme, keybindings, privacy, and other M1/M2 Chrome), still replaceable via config.
- **Optional Plugin:** Any personal or community Plugin added on top of the Core Plugins (such as Vim hints, ad block, SponsorBlock, or Bitwarden).
- **Page View:** A single sandboxed Chromium web surface (`WebContentsView`) displaying one tab's web content.
- **Slot:** A named UI region in the browser shell (such as top bar or status bar) where a UI Plugin mounts plain HTML/CSS/TS.
- **Slot Bridge:** The Host mechanism that lets main-process Cordis Plugins register plain HTML/CSS/TS UI and message handlers into renderer Slots with automatic `ctx.effect()` teardown and zero manual Electron IPC.
- **PageScript Service:** The Host service that lets a Plugin inject and cleanly tear down scoped JS and per-site CSS (with URL pattern matching) inside a Page View, without exposing raw Electron preload/IPC internals.
- **Chrome:** The browser's own UI around web pages (tab strip, toolbar, menus, find bar, overlays), rendered by Plugins inside Host Slots and Overlay Slots.
- **Theme Tokens:** Shared CSS variables exposed by the Host and populated by a Theme Plugin so every UI Plugin matches the active palette.
- **Overlay Slot:** A lightweight floating view layered above Page Views so menus, prompts, and status pills float over web content without shifting page layout.
- **Command Service:** The Host service that registers named browser actions so Keybinding Plugins and UI Plugins can trigger or remap them cleanly.
- **Network Hook:** The composable Host service (`ctx.net`) that lets Plugins intercept, block, or redirect requests before they leave the machine.
- **Plugin Storage:** The Host service (`ctx.storage`) that stores each Plugin's data under `~/.local/share/cordicepts/plugin-data/<plugin>/`.
- **Plugin Schema:** A Plugin's typed `schemastery` config declaration that drives `cordis.yml` validation, last-known-good rollback, and auto-generated fields in the Settings Plugin.
- **Profile Data:** Persistent cookies, site logins, and optional session state under `~/.local/share/cordicepts/`, separate from plain-text config and cache.
- **Safe Mode:** A `--safe-mode` boot that loads Core Plugins only, plus fault isolation on hot-reload so a broken Plugin never crashes open tabs.
