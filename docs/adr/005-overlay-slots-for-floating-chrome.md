# ADR-005: Overlay Slots for Floating Chrome Above Page Views

- **Status:** Accepted (2026-12-02)
- **Context:** Electron `WebContentsView` sits above ordinary window HTML, so Chromium-style floating Chrome (the 3-dot menu, hover URL pill, and later permission prompts) cannot be drawn in a normal Slot without either going under the page or shifting page layout.
- **Decision:** The Host exposes Overlay Slots — lightweight floating views layered above Page Views — so Plugins can render menus, prompts, and status pills over web content without native OS menus or layout-shifting bars. Overlay Slot UI still uses Theme Tokens and plain HTML/CSS/TS.
- **Trade-offs:**
  - *Pros:* Matches Chromium's look, keeps Theme Tokens consistent, and avoids native menus that cannot follow the Theme Plugin.
  - *Cons:* Overlay Slot focus and click-through behavior must be validated on Wayland in Milestone 1.
