# Agent notes

Before making changes, read `SPEC.md`, `GLOSSARY.md`, `STATUS.md`, and `docs/adr/001`–`009`. Use the exact glossary terms: `Host`, `Plugin`, `Core Plugin`, `Optional Plugin`, `Page View`, `Slot`, `Slot Bridge`, `PageScript Service`, `Chrome`, `Theme Tokens`, `Overlay Slot`, `Command Service`, `Network Hook`, `Plugin Storage`, `Plugin Schema`, `Profile Data`, and `Safe Mode`.

## Git

- Work only on `dev`.
- Never create separate feature or task branches.
- Never force-push.

## Scope

- Linux / Omarchy first. Local dev runs only until the PoC is proven (no packaging in M1–M2).
- Strict zero-Google / zero-phone-home privacy stance (see ADR-008).
- Thin Host on Widevine-capable Electron + a single Cordis runtime in the main process; the Host owns live tab/Page View state; browser features live in swappable Core Plugins (see ADR-006 and ADR-009).
- Plain-text `cordis.yml` is the source of truth (XDG paths and an explicit first-run starter listing every Core Plugin; see ADR-007), with Plugin Schemas, validated hot-reload, deterministic plugin order (later Plugins override earlier keybindings; optional Slot `order`), and `--safe-mode`.
- Plain HTML/CSS/TS in UI Slots via the Host-managed Slot Bridge (no React, bundler, or manual Electron IPC).
- v1 uses the Neovim/Hyprland trust model: plain readable local `.ts` Plugins, no plugin store or auto-downloads (see ADR-003).
- Stage work as Milestone 1 (bootable Chromium-looking skeleton) then Milestone 2 (everyday polish). Do not start Optional Plugins or packaging until M1–M2 are proven.

## Efficiency

- Use narrow searches and bounded reads.
- Summarize test results instead of dumping logs.
