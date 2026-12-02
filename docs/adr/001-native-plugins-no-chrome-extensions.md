# ADR-001: Native Cordicepts Plugins Instead of Chrome Web Store Extensions

- **Status:** Accepted (2026-12-02)
- **Context:** Electron does not support the full Chrome Web Store / Manifest V3 extension API natively; third-party shims add heavy complexity and break easily on popups and autofill.
- **Decision:** Cordicepts will not support Chrome Web Store extensions. All browser capabilities (including ad blocking, SponsorBlock, and Bitwarden after the PoC) will be built as native Cordis Plugins.
- **Trade-offs:**
  - *Pros:* Much smaller Host, no MV3 shim maintenance, every feature follows one uniform Cordis lifecycle and plain-text config model.
  - *Cons:* Users cannot install off-the-shelf Chrome Web Store extensions; each desired capability needs a native Plugin.
