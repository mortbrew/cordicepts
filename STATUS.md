# Status

- **Phase:** v1.0 design grilling is complete, including the everything-is-a-plugin Host hooks, fail-closed defaults, per-plugin settings UX, everyday Omarchy/Hyprland UX, and the OpenCode + DeepSeek 1017 workflow. Those contracts are locked on `dev` (`SPEC.md`, `docs/ARCHITECTURE.md`, ADR-010). The `M0`–`M5` roadmap now has **27** small tasks (`ROADMAP.md`).
- **Next action:** Clone `mortbrew/cordicepts` on Omarchy, check out `dev`, and kick off `M0.1` (repo scaffold) in a fresh OpenCode Desktop session with DeepSeek 1017, using the Task Kickoff Prompt at the top of `AGENTS.md`. One task at a time. DeepSeek 1017 must never auto-commit or auto-push; wait for Toby's Omarchy smoke-test sign-off before starting the next task.
- **Git workflow:** `dev` is the only working branch. One `dev` → `main` PR, only at `M5.2`, and only after Toby's explicit approval.
