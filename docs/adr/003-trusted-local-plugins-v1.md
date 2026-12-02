# ADR-003: Trusted Local Plugins in v1 (Defer Plugin Sandboxing)

- **Status:** Accepted (2026-12-02)
- **Context:** Cordis Plugins run inside the Host's Node/Electron main process, which has full access to local files, CLI tools, and browser sessions. Building a secure capability sandbox up front would stall the PoC.
- **Decision:** Run Plugins as trusted local TypeScript modules in v1, and defer sandboxing/permission prompts for untrusted community Plugins to a later phase.
- **Trade-offs:**
  - *Pros:* Fast PoC and easy local integrations (such as CLI tools or custom scripts).
  - *Cons:* Users must only load Plugins they trust until a sandboxed permission model is added.
