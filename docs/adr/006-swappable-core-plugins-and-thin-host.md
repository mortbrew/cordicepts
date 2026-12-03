# ADR-006: Swappable Core Plugins on a Thin Host

- **Status:** Accepted (2026-12-02)
- **Context:** Cordicepts's "everything is a plugin" architecture only holds if colors, shortcuts, privacy defaults, DRM, settings, and everyday Chrome stay out of the Host.
- **Decision:** Keep the Host thin (window/Page View lifecycle, Slots, Overlay Slots, Theme Tokens, Command Service, PageScript Service, Network Hook, Plugin Storage). Themes, Keybindings, Privacy, the Autofill/Password hook, the Widevine gate, the Settings UI (`cordis.yml` remains the source of truth), and Milestone 2 everyday UI (context menu, find-in-page, downloads, permission prompts, session restore) all live in swappable Core Plugins configurable from `cordis.yml`.
- **Trade-offs:**
  - *Pros:* The Host stays tiny and hot-swappable; users can replace Chromium keybindings with Vim, swap themes, or plug in Bitwarden/1Password without Host changes.
  - *Cons:* More Plugin boundaries to keep stable, and the Host must expose carefully chosen primitives so Plugins do not reach into Electron internals.
