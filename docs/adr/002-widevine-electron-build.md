# ADR-002: Widevine-Enabled Electron Build Instead of Stock Electron

- **Status:** Accepted (2026-12-02)
- **Context:** Stock Electron omits Widevine CDM support, which breaks DRM streaming services such as Netflix and Spotify. Cordicepts also has a strict zero-Google / zero-phone-home privacy stance (see ADR-008).
- **Decision:** Target a Widevine-enabled Electron build (such as Castlabs' Electron for Content Security) from v1, but gate Widevine DRM behind a swappable Widevine Plugin that defaults to **OFF** on first open. DRM/EME and CDM loading stay off unless that Plugin is explicitly enabled in `cordis.yml`. Castlabs ECS `components.whenReady()` is only invoked when the Plugin is enabled. Milestone 1 must verify Castlabs ECS makes zero Google CDM phone-home calls while the Plugin is disabled.
- **Trade-offs:**
  - *Pros:* First open stays 100% zero-Google; DRM streaming remains available when the user opts in, without baking Widevine into the always-on Host or violating the zero-phone-home default.
  - *Cons:* Depends on a third-party Electron distribution, requires early Linux/Wayland testing, and must prove the disabled path makes no Google CDM network calls.
