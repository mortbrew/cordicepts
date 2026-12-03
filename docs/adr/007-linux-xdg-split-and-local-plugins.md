# ADR-007: Linux XDG Split and Local Plugin Loading

- **Status:** Accepted (2026-12-02)
- **Context:** A daily-driver browser mixes editable plain-text config, persistent logins, Plugin-owned data, and disposable cache. Mixing those under one directory makes backups, resets, and AI-driven config edits messy.
- **Decision:** Follow the standard Linux XDG split. Plain-text config lives at `~/.config/cordicepts/cordis.yml` (plus `--config` override), and local user Plugins load from `~/.config/cordicepts/plugins/` as well as explicit paths or npm packages in `cordis.yml`. Persistent Profile Data and Plugin Storage live under `~/.local/share/cordicepts/` (Plugin data in `plugin-data/<plugin>/`). Disposable Chromium cache and structured hot-reload logs live under `~/.cache/cordicepts/`.
- **Trade-offs:**
  - *Pros:* Config stays greppable and versionable, logins survive cache wipes, and each Plugin has a clean data directory.
  - *Cons:* Three directories to create and document, and Plugins must use the Plugin Storage Service instead of writing next to their source.
