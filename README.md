Stateful Cognitive Runtime
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25045938.svg)](https://doi.org/10.5281/zenodo.25045938)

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

1. Infrastructure bugs masquerade as healthy quiescence. Fail-open safety hooks paired with silent exception swallowing (SilentlyContinue) turned deterministic crashes into clean-looking empty ledgers. Guardrails require structured error logs and liveness assertions (hook-errors.jsonl), not just zero-error quiet runs.
2. Evaluator isolation must be enforced at the harness boundary. Subagents spawned inside the same project workspace automatically inherit project instructions (CLAUDE.md) and memory stores, invalidating "blind" audits. Independent evaluation requires stateless external API isolation.
3. Manual oversight decays under scale. Self-administered blind rubrics and checklists collapse within days once primary conversational logs cross ~250 KB–1 MB; alignment invariants require out-of-band autonomic verification.

Relationship to The Prime Directives

This runtime operationalizes the governance kernel published in miro-fleet-bot/prime-directives (Zenodo DOI: 10.5281/zenodo.23312210):
• prime-directives defines the normative boundary rules (Do no harm, Uplift, Force only if proven inevitable, Impossible only if proven impossible) and adversarial review record.
• stateful-cognitive-runtime (this repository) specifies the mechanical persistence, interoceptive signalling, anti-falsification checks, and Floor Graph verification harness built to enforce those boundaries across long-horizon sessions.

Contents

• ARCHITECTURE_WHITEPAPER.md — Full systems architecture, Mermaid topology/sequence diagrams, H1–H6 hardening specs, and Phase 2 autonomic design.
• EXTERNAL_AUDIT_REPORT.md — Redacted empirical audit report covering verified mechanisms, code-vs-claim discrepancies, and longitudinal drift analysis.
• CHANGELOG.md — Versioned revision history.

Critique, Issues & Discussions

If you spot a flaw in the hardening specifications (H1–H6), a failure mode in the Phase 2 autonomic loop, or an unaddressed edge case in how Floor Graph verification interacts with stateless models:
• Open a thread in Discussions for architectural critique and Phase 2 design feedback.
• Open an Issue for specific technical defects or reproducible edge cases.
• Or reach out directly via primedirectives.contact@mail.bg.

License

This work is licensed under CC BY 4.0 — reuse, adaptation, and redistribution are welcome with attribution.
