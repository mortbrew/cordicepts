# ADR-009: Single-Process Cordis and Host-Managed Slot Bridge

- **Status:** Accepted (2026-12-02)
- **Context:** Cordis runs in Electron's Node main process, while UI Slots render plain HTML/CSS/TS in renderer views. Without a Host-managed bridge (and invisible TypeScript loading), a single-file `.ts` UI Plugin would need manual Electron IPC or a build step. If UI Plugins owned live tabs, hot-reloading the Tab Strip or URL Bar would close or refresh open web pages.
- **Decision:** Run one Cordis runtime in the Electron main process with invisible in-memory TypeScript loading (zero manual build step). Expose a Host-managed **Slot Bridge** (`ctx.slots.register(...)`) that mounts HTML/CSS/TS, provides a typed message bridge, and tears down automatically via `ctx.effect()`. The Host owns live tabs and Page Views so UI Plugins stay stateless on reload. Core Plugins expose extension points via Cordis services (`ctx.inject`), and every Plugin declares a `schemastery` **Plugin Schema** for `cordis.yml` validation, last-known-good rollback, and Settings Plugin UI generation.
- **Trade-offs:**
  - *Pros:* Single-file `.ts` Plugins with no build step or manual IPC; UI hot-reload never drops open tabs; plugin-to-plugin hooks and Settings fields come from one schema source.
  - *Cons:* The Slot Bridge and tab/Page View ownership become critical Host contracts that must stay stable, and all Plugins share the main process until v2 sandboxing (see ADR-003).
