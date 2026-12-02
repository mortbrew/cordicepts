# Agent notes

Before making changes, read `SPEC.md`, `GLOSSARY.md`, `STATUS.md`, and `docs/adr/001`–`004`. Use the exact glossary terms: `Host`, `Plugin`, `Core Plugin`, `Optional Plugin`, `Page View`, `Slot`, and `PageScript Service`.

## Git

- Work only on `dev`.
- Never create separate feature or task branches.
- Never force-push.

## Scope

- Linux / Omarchy first.
- Widevine-enabled Electron.
- Use upstream Cordis directly (no custom loader).
- Plain-text config at `~/.config/cordicepts/cordis.yml` with hot-reload (and a `--config` override).
- Plain HTML/CSS/TS in UI Slots (no React or bundler).
- Bare-skeleton Core Plugins only for the PoC (URL bar, tabs, back/forward/reload).

## Efficiency

- Use narrow searches and bounded reads.
- Summarize test results instead of dumping logs.
