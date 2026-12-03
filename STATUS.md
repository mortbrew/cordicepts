# Status

- **Phase:** Design checkpoint committed on `dev` (technical-audit rules: Widevine Plugin off by default, tightly-sized Overlay Slots, Host-owned `ctx.net` pipeline, uniform `cordicepts://` PageScript/keybindings, and `pnpm` + TypeScript + `Vitest`). Grilling is still open before Milestone 1 scaffolding.
- Docs on `dev` now cover the M1/M2 staged plan, glossary terms, and ADRs 001–009.
- **Milestone 1:** Bootable Chromium-looking skeleton (thin Host, Core Chrome Plugins, privacy/Widevine gates, AI-ready Plugin SDK) as local dev runs.
- **Milestone 2:** Everyday polish as Core Plugins (context menu, find-in-page, downloads, permissions, session restore, private windows, Settings UI, local Unix-socket CLI).
- **Git workflow:** `dev` is the only working branch; one `dev` -> `main` PR at a time.
