# ADR-008: Strict Zero-Google / Zero-Phone-Home Privacy Stance

- **Status:** Accepted (2026-12-02)
- **Context:** Cordicepts is an Ungoogled Chromium-style personal daily driver. Default Chromium/Electron behavior phones home (Safe Browsing, sync, crash uploads, an `Electron/` User-Agent, and a built-in password manager) and would violate that stance.
- **Decision:** Enforce a strict zero-phone-home network policy: no telemetry, crash uploads, Safe Browsing pings, sync, or background Google services. Ship no default search engine. Disable Chromium's built-in password manager and autofill by default so a Password/Autofill Plugin (Bitwarden, 1Password, local vault, or none) can replace them. Present a clean standard Linux Chromium User-Agent by default (strip `Electron/...`; overridable per-site by Plugin). Gate Widevine DRM behind a Plugin that is **OFF by default**, so first open is 100% zero-Google (see ADR-002).
- **Trade-offs:**
  - *Pros:* Matches the project's North Star, keeps network activity limited to pages the user visits and Plugins they enable, and stays fork-friendly for privacy-focused Linux users.
  - *Cons:* Some sites may expect Google services or a default search engine; users must configure search and a password Plugin themselves if they want those features.
