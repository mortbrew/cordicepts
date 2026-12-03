# Agent notes

These rules are for **OpenCode Desktop + DeepSeek 1017**, and are compatible with Cursor Cloud Agents.

## Before you code

Read, in this order: `STATUS.md`, `ROADMAP.md`, `docs/ARCHITECTURE.md`, `docs/DESIGN_TOKENS.md`, `SPEC.md`, `GLOSSARY.md`, and the relevant files in `docs/adr/`. Use the exact glossary terms: `Host`, `Plugin`, `Core Plugin`, `Optional Plugin`, `Page View`, `Slot`, `Slot Bridge`, `PageScript Service`, `Chrome`, `Theme Tokens`, `Overlay Slot`, `Command Service`, `Network Hook`, `Plugin Storage`, `Plugin Schema`, `Profile Data`, and `Safe Mode`.

`ROADMAP.md` is the implementation plan (`M0`–`M5` to `v1.0.0`). `SPEC.md` is the product vision. Do not treat the spec as permission to enlarge the current task.

## Strict anti-drift workflow

- Work on **ONE** task at a time from `ROADMAP.md`.
- Never bundle multiple tasks, never stub features, never build out-of-scope items, and never skip ahead.
- Touch only the **Files** listed for that task (plus its tests). Keep diffs small and readable.
- Do not invent Host services, folder layers, sizes, colors, or dependencies that the task and architecture docs do not name.

## Verification gate

- Run `pnpm test && pnpm typecheck` before finishing.
- Summarize test results concisely — do not dump logs.
- Present that task's **Manual Omarchy smoke test** checklist to Toby and **wait for his sign-off** before checking off the task or starting the next one.

## Git discipline

- `dev` is the only working branch.
- Never create feature or task branches.
- Never force-push.
- Never push or merge to `main` without Toby's explicit approval. The only planned merge is `M5.2`.

## Product rules (do not violate)

- **Thin Host:** One upstream Cordis runtime in the Electron main process. Browser features live in swappable Core Plugins. Use upstream `cordis` directly — no custom loader, no React, no bundler, no abstract factory layers (see `docs/ARCHITECTURE.md`, ADR-006, ADR-009).
- **Host owns live tabs / Page Views.** UI Plugins stay stateless on hot-reload and must never close or reload open pages. Slot UI is plain HTML/CSS/TS via the Host-managed Slot Bridge.
- **Zero-Google / zero-phone-home** (ADR-008): no telemetry, crash uploads, Safe Browsing, sync, or background Google services. No default search engine. Built-in password manager and autofill stay disabled. The Widevine Plugin is **OFF by default**; call Castlabs ECS `components.whenReady()` only when it is explicitly enabled in `cordis.yml` (ADR-002).
- **`cordicepts://` parity:** `PageScript` and `before-input-event` keybindings apply uniformly to web pages and internal pages (`cordicepts://newtab`, `cordicepts://settings`, `cordicepts://error`) — no Chrome-style dead zones.
- **Network Hook:** The Host owns the single Electron `webRequest` listener per hook and dispatches Plugins in deterministic `cordis.yml` order (first cancel/redirect wins; header edits chain).
- **Overlay Slots** size tightly to their visible bounding box, hide when closed, and dismiss on outside click (ADR-005). Never use a full-window transparent overlay.
- **Config:** Plain-text `cordis.yml` is the source of truth (XDG split, explicit first-run starter, Plugin Schemas, validated hot-reload with last-known-good rollback, `--safe-mode`). Later Plugins override earlier keybindings; Slot items follow `cordis.yml` order (optional `order`).
- **v1 trust model:** Neovim/Hyprland style — plain readable local `.ts` Plugins, no plugin store or auto-downloads (ADR-003).
- **UI measurements** come only from `docs/DESIGN_TOKENS.md`.
- **Tooling:** `pnpm`, TypeScript, and `Vitest` for headless unit tests of Host services, config validation/rollback, the `ctx.net` pipeline, and Plugin lifecycle.
- Linux / Omarchy first. Optional Plugins and packaging are after `v1.0.0`.

## Efficiency

- Use narrow searches and bounded reads.
- Prefer a small, correct diff over a speculative rewrite.
