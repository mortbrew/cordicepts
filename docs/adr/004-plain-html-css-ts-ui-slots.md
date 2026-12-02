# ADR-004: Plain HTML/CSS/TS for UI Slots (No Framework or Bundler)

- **Status:** Accepted (2026-12-02)
- **Context:** Cordicepts is designed so Toby and AI coding models can author and hot-reload small UI Plugins (URL bar, tabs, status bar) quickly from plain text.
- **Decision:** UI Plugins mounted in Host Slots will render plain HTML, CSS, and TypeScript (DOM / Web Components) with no React, Preact, or per-plugin bundler step.
- **Trade-offs:**
  - *Pros:* Zero build friction, tiny single-file Plugins, fast hot-reload, and easy for AI models to generate reliably.
  - *Cons:* No React component ecosystem for complex UI widgets unless added later.
