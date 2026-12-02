# ADR-002: Widevine-Enabled Electron Build Instead of Stock Electron

- **Status:** Accepted (2026-12-02)
- **Context:** Stock Electron omits Widevine CDM support, which breaks DRM streaming services such as Netflix and Spotify.
- **Decision:** Target a Widevine-enabled Electron build (such as Castlabs' Electron for Content Security) from v1.
- **Trade-offs:**
  - *Pros:* DRM streaming works out of the box in a daily-driver browser.
  - *Cons:* Depends on a third-party Electron distribution and requires testing Linux/Wayland compatibility early in the PoC.
