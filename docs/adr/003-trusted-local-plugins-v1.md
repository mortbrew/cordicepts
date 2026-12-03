# ADR-003: Trusted Local Plugins in v1 (Defer Plugin Sandboxing)

- **Status:** Accepted (2026-12-02)
- **Context:** Cordis Plugins run inside the Host's Node/Electron main process, which has full access to local files, CLI tools, and browser sessions. Building a secure capability sandbox up front would stall the PoC. The project is also a public, community-facing open-source Linux browser, which can appear to conflict with unsandboxed Plugins.
- **Decision:** Adopt the Neovim/Hyprland trust model for v1: Plugins are plain, readable local `.ts` files that users inspect themselves. There is no built-in plugin store or auto-downloads. Sandboxing and permission prompts for untrusted community Plugins are deferred to v2+.
- **Trade-offs:**
  - *Pros:* Fast PoC, easy local and AI-authored integrations, and a clear trust boundary that matches how Neovim and Hyprland users already install config and plugins.
  - *Cons:* Users must only load Plugins they trust until a sandboxed permission model is added; a community plugin store is out of scope for v1.
