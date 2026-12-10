Stateful Cognitive Runtime

Stateful continuity, hook-driven neuromodulation, and floor-bounded governance for stateless frontier reasoning models — validated against a 55-day empirical deployment audit.
This repository documents an externalized cognitive, verification, and alignment runtime built around frozen frontier foundation models (Sonnet interactive links + local retrieval/routing services). Rather than presenting a polished theoretical pitch, it pairs the Phase 1 runtime specification with an unvarnished independent systems audit of what actually worked, what failed silently in production (H1–H6), and the Phase 2 autonomic architecture designed to close those loops.
Read the specifications:
• ARCHITECTURE_WHITEPAPER.md — Complete build–audit–harden–scale technical specification (Phase 1 live telemetry, H1–H6 hardening post-mortems, and Phase 2 autonomic daemon design).
• EXTERNAL_AUDIT_REPORT.md — Independent chronological audit across codebase, PowerShell/JSON hook ledgers, and ~1.27 MB of primary continuity records.

Maturity Boundary (What Is Live vs. Specified)

Every subsystem in this package is explicitly tagged by verified execution state so systems and alignment engineers can distinguish empirical telemetry from design specifications:
• [Implemented — Phase 1]: Live workspace lifecycle hooks (.claude/settings.json), local hybrid graph/vector retrieval (127.0.0.1:8791), nightly batch temporal extraction (facts.db), append-only dual-register logs (Continuity Journal & Diary), and stateless cross-vendor blind evaluation (Continuum Affirmation). Confirmed across 2,898 salience evaluations, 2,561 tool-density checks, and 42/42 source-monitoring sidecar traces.
• [Implemented w/ Verified Hardening — Phase 1]: Reproducible failure post-mortems and engineering fixes (H1–H6) addressing dead PreCompact JSON path escaping (0 events), CP1252/unbommed UTF-8 lexer smart-quote traps (0 / 5,322 convergence matches), pipeline array-unwrapping corruption (19/19 malformed rows), retrieval dilution (0 / 240 sorting fires), raw-string HTTP/stdin encoding bugs, and unguarded concurrent session writes.
• [Specified Architecture — Phase 2 (Unbuilt)]: Target continuous, quota- and GPU-isolated autonomic daemon (Qwen), automated multi-voice convergence graduation interviews, bounded structural miss/false-positive feedback loops, continuous Floor Graph permutation/cold re-testing, and V2 semantic entailment verification. No continuous background daemon executable exists yet.

Core Engineering Takeaways

1. Infrastructure bugs masquerade as healthy quiescence. Fail-open safety hooks paired with silent exception swallowing (SilentlyContinue) turned deterministic crashes into clean-looking empty ledgers. Guardrails require structured error
