# Agent notes

Before making changes, read `SPEC.md`, `GLOSSARY.md`, `STATUS.md`, and `docs/adr/001`–`008`. Use the exact glossary terms: `Host`, `Plugin`, `Core Plugin`, `Optional Plugin`, `Page View`, `Slot`, `PageScript Service`, `Chrome`, `Theme Tokens`, `Overlay Slot`, `Command Service`, `Network Hook`, `Plugin Storage`, `Profile Data`, and `Safe Mode`.

## Git

- Work only on `dev`.
- Never create separate feature or task branches.
- Never force-push.

## Scope

- Linux / Omarchy first. Local dev runs only until the PoC is proven (no packaging in M1–M2).
- Strict zero-Google / zero-phone-home privacy stance (see ADR-008).
- Thin Host on Widevine-capable Electron + upstream Cordis; browser features live in swappable Core Plugins (see ADR-006).
- Plain-text `cordis.yml` is the source of truth (XDG paths; see ADR-007), with validated hot-reload, deterministic plugin order (later Plugins override earlier keybindings; optional Slot `order`), and `--safe-mode`.
- Plain HTML/CSS/TS in UI Slots (no React or bundler).
- Stage work as Milestone 1 (bootable Chromium-looking skeleton) then Milestone 2 (everyday polish). Do not start Optional Plugins or packaging until M1–M2 are proven.

## Efficiency

- Use narrow searches and bounded reads.
- Summarize test results instead of dumping logs.
