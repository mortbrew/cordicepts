# Cordicepts Glossary

Shared vocabulary for the owner, codebase, and AI coding agents. Use these exact terms in docs, code, and prompts.

- **Host:** The minimal Widevine-Electron + Cordis shell that owns the window, Page Views, Slots, config loader, and core services.
- **Plugin:** A Cordis TypeScript module loaded from `cordis.yml` whose registrations unwind cleanly on hot-reload via `ctx.effect()`.
- **Core Plugin:** One of the bare-minimum bundled Plugins that make Cordicepts a usable browser (URL bar, tabs, back/forward/reload), still replaceable via config.
- **Optional Plugin:** Any personal or community Plugin added on top of the Core Plugins (such as Vim hints, ad block, SponsorBlock, or Bitwarden).
- **Page View:** A single sandboxed Chromium web surface (`WebContentsView`) displaying one tab's web content.
- **Slot:** A named UI region in the browser shell (such as top bar or status bar) where a UI Plugin mounts plain HTML/CSS/TS.
- **PageScript Service:** The Host service that lets a Plugin inject and cleanly tear down scoped scripts inside a Page View without exposing raw Electron preload/IPC internals.
