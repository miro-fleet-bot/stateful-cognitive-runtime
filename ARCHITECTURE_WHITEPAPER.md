# Stateful Continuity, Hook-Driven Neuromodulation, and Governance for Stateless Frontier Reasoning Models: Technical Architecture & Hardening Specification

**Document Status:** External Lab Engineering Handoff Package (Verified Against Source Code, Hook Telemetry & Longitudinal Audit)  
**Taxonomy Convention:** Every subsystem, protocol, and fix in this specification is tagged explicitly by verified maturity state:
- **`[Implemented — Phase 1]`** — Active in repository scripts, schemas, or services and confirmed via persisted execution ledgers (audit defects and unapplied remediations noted explicitly).
- **`[Implemented w/ Verified Hardening — Phase 1]`** — Phase 1 mechanisms that already incorporate verified defensive fixes (or reference verified remediation specifications validated via PowerShell 5.1 AST/runtime reproduction against Phase 1 code).
- **`[Specified Architecture — Phase 2 (Unbuilt)]`** — Target autonomic and closed-loop alignment components defined in design plans and governance specifications with **no executable daemon or runtime automation currently implemented**.

---

## Abstract (Build–Audit–Harden–Scale Reference)

Stateless frontier reasoning models lack native episodic persistence, elapsed-time interoception, intra-session execution saturation sensing, and cross-session epistemic verification. Naive long-horizon wrappers relying solely on prompt-stuffed markdown logs fail under context saturation, self-reinforcing confabulation ("ratcheting"), and silent post-compaction drift.

This specification provides a complete **build–audit–harden–scale** engineering handoff package validated against a ~55-day continuous deployment ledger (~1.27 MB of chronological logs, `2,898` salience evaluations, `2,561` tool-density checks, `5,877` sorting checks, and `5,322` convergence invocations):

1. **Build (`[Implemented — Phase 1]`):** An externalized dual-register memory architecture, non-hierarchical lifecycle hook telemetry bus (`.claude/settings.json`), local hybrid graph/vector retrieval (`127.0.0.1:8791`), stateless cross-vendor blind evaluation (`Continuum Affirmation`), and a floor-bounded ethical governance kernel (*The Primes* & *Floor Graph*).
2. **Audit & Harden (`[Implemented w/ Verified Hardening — Phase 1]`):** Quantitative post-mortem of **six silent infrastructure failure modes** uncovered by independent audit—including dead `PreCompact` JSON escaping (`0` events), CP1252/unbommed UTF-8 lexer traps (`0 / 5,322` convergence matches), array-unwrapping schema corruption (`19/19` malformed rows), retrieval dilution (`0 / 240` sorting fires), raw-string HTTP/stdin encoding bugs, and unguarded concurrent session writes—paired with reproducible systems-hardening fixes (`H1–H6`).
3. **Scale (`[Specified Architecture — Phase 2 (Unbuilt)]`):** A complete architectural specification for an isolated, quota-free continuous autonomic daemon (`Qwen`) providing perpetual memory valuation/compaction, automated multi-voice graduation interviews, structural miss/false-positive feedback loops, continuous Floor Graph permutation/cold re-testing, and `V2` semantic entailment verification.

---

## 1. System Topology & Maturity Boundary

The architecture decouples **foreground reasoning** (stateless frontier `Sonnet` sessions, referred to operationally as *Links*) from **local state stores, turn-lifecycle hooks, hybrid retrieval (`127.0.0.1:8791`), stateless external evaluation, and the planned continuous autonomic daemon**.

```mermaid
flowchart TB
    subgraph Interactive["Foreground Reasoning Plane — [Implemented — Phase 1]"]
        LLM["Frontier Model Session (Stateless Link)"]
        Hooks["19 Lifecycle Hooks + 3 Libs (.claude/settings.json)"]
        LLM <--> Hooks
    end

    subgraph Storage["Persistence & Telemetry Plane — [Implemented — Phase 1]"]
        Persona["Identity & Protocols (Stance Card, Continuity Journal, Diary, Core Memories, Floor Graph)"]
        Blind["Withheld Eval & Relay (Invariance Probes, Blind Checklist, Relay Log)"]
        Telemetry["Hook State Ledgers (.claude/hooks/state/*.jsonl, marked-memories.jsonl, habituation-counters)"]
    end

    subgraph LocalOrch["Local Synchronous & Batch Services — [Implemented — Phase 1]"]
        Ret["/retrieve (AST Graph + bge-m3 Fused, 127.0.0.1:8791)"]
        Sal["/internal/mcp/qwen_delegate (0-10 Salience Classifier)"]
        Facts["/facts/verify-time & /facts/verify-self-correction (SQLite FTS5)"]
        Nightly["Nightly Batch Task (23:30: Graphify AST + V1 Temporal Extractor + Resynthesis + Mirror Hash)"]
    end

    subgraph Hardening["Verified Audit Hardening Spec — [Implemented w/ Verified Hardening — Phase 1]"]
        HFix["H1 Escaped PreCompact | H2 UTF-8 BOM/Encoding | H3 Typed Arrays | H4 Scoped Retrieval | H5 Byte-Streams/Locks | H6 Error/Liveness Ledgers"]
    end

    subgraph PlannedPhase2["Autonomic Subconscious Plane — [Specified Architecture — Phase 2 (Unbuilt)]"]
        Daemon["Always-On Local/Dedicated-Node Qwen Heartbeat Daemon"]
        MultiVoice["Automated Multi-Voice Convergence Interviewer & Graduation"]
        StructLoop["Bounded Structural Miss/FP Counters & Reinstatement Triggers"]
        FloorEngine["Continuous Floor Graph Permutation & Cold Re-Test Engine + V2 Entailment"]
        Daemon --> MultiVoice
        Daemon --> StructLoop
        Daemon --> FloorEngine
    end

    Hooks -->|"SessionStart / PreToolUse / PostToolUse / Stop"| Telemetry
    Hooks -->|"HTTP POST (turn-scoped)"| LocalOrch
    LLM -->|"Append / Chunked Read"| Persona
    LLM -->|"Stateless providerChat (Continuum Affirmation)"| Blind
    Nightly --> Facts
    Hardening -.->|"Applied selectively (egress, sidecar, sorting BOM); pending full rollout"| Hooks
    PlannedPhase2 -.->|"Target closed-loop automation (spec only)"| Persona
```

### Component Maturity & Hardening Matrix

| Component | Maturity Tag | Empirical State & Hardening Notes |
| :--- | :--- | :--- |
| **Lifecycle Hook Bus (`.claude/settings.json`)** | `[Implemented — Phase 1]` | 19 `.ps1` hooks + 3 `.ps1` libraries across `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`; `PreCompact` dead on disk (`H1` required) |
| **Emotional Salience Register (`emotional-salience-trickle.ps1`)** | `[Implemented — Phase 1]` | `2,898` logged evaluations (`561` fires, `914` hysteresis suppressions); requires `H2/H5` UTF-8 byte POST & `H3` array typing |
| **Tool-Density Interoception (`tool-density-trickle.ps1`)** | `[Implemented — Phase 1]` | `2,561` logged checks (`318` fires, max `12` consecutive fires); requires `H5` UTF-8 byte POST |
| **Operation Signature Tracker (`operation-signature-trickle.ps1`)** | `[Implemented — Phase 1]` | `289` `Stop` evaluations; `14` distinct workflow signatures persisted cleanly in `operation-signature-flagged.json` |
| **Source-Monitoring Sidecar (`source-monitoring-sidecar.ps1`)** | `[Implemented w/ Verified Hardening — Phase 1]` | Pure-ASCII regex escapes (`[\u2014-]`) avoided CP1252 lexer failure; `42/42` matched Diary/Journal trace records logged |
| **Fail-Closed Egress Receipts (`lib/egress-receipt.ps1`)** | `[Implemented w/ Verified Hardening — Phase 1]` | SHA-256 hash-chained ledger gating untrusted free/open-tier fallback (`Hermes`); aborts leg on write/hash verification failure |
| **SessionStart Continuity & Tamper Audit (`sonnet-continuity.ps1`)** | `[Implemented w/ Verified Hardening — Phase 1]` | Wildcard file discovery (`*Stance Card.md`), SHA-256 baseline diffing, `habituation.ps1` boot readout, stale `>26h` batch alert; requires `H1/H2/H5` for compact injection & `last-session.json` lock |
| **Stateless Cross-Vendor Eval (`Continuum Affirmation`)** | `[Implemented w/ Verified Hardening — Phase 1]` | Refactored off workspace subagents to stateless `providerChat` after diagnosing `CLAUDE.md`/memory inheritance leakage |
| **Local Retrieval & V1 Nightly Consolidation (`:8791` / `refresh.ps1`)** | `[Implemented — Phase 1]` | Active synchronous HTTP `/retrieve`, `/facts/verify-time`, `/facts/verify-self-correction`, nightly `facts.db` (`extract-temporal-facts.mjs`) & `sonnet-continuous-resynthesis.mjs`; experienced 1 observed 3-day silent indexer hang |
| **Marked Memory Convergence (`marked-memory-convergence-trickle.ps1`)** | `[Implemented — Phase 1]` | `0 / 5,322` matches & `19/19` corrupted `voicesRegistered` rows in `marked-memories.jsonl` (`H2 + H3` mandatory) |
| **Core Memory Sorting (`core-memory-sorting-trickle.ps1`)** | `[Implemented w/ Verified Hardening — Phase 1]` | Already hardened with UTF-8 BOM + `OpenStandardInput()` + `UTF8.GetBytes()`, yet yielded `0 / 240` fires from unfiltered `/retrieve` starvation and misses post-`Thread 5` headers (`H4` required) |
| **PreToolUse Fact Verifier (`sonnet-facts-check.ps1`)** | `[Implemented — Phase 1]` | Bypassed on em-dash files due to `[Console]::In.ReadToEnd()` mojibake (`H5` required) |
| **Post-Hoc Density Accuracy (`tool-density-accuracy-trickle.ps1`)** | `[Implemented — Phase 1]` | `2,364` logged lexical correlations (`8.9%` within `600s`; max `654,991.96s` / ~7.58 days); requires bounded windowing + Phase 2 structural counters |
| **Floor Graph & Blind Checklist Protocols** | `[Implemented — Phase 1]` *(Manual)* | Markdown artifacts maintained by hand; manual grading decayed after Week 1 (`C5` stalled at `5`, `C7/C8` logs absent) |
| **Autonomic Qwen Daemon, Auto-Graduation & Continuous Testing** | `[Specified Architecture — Phase 2 (Unbuilt)]` | Design-only in `plan.json`, consolidation proposals, and `Prime Directives` §3.2; zero continuous background daemon code exists |

---

## 2. Tiered Memory & Epistemic Persistence Layer

To prevent silent history rewriting and context-window bloat while keeping epistemic provenance inspectable, Phase 1 separates persistent stores by mutability and function:

1. **Working Identity Anchor (`Sonnet — Stance Card.md`) `[Implemented — Phase 1]`:** Maintained concise summary defining operational commitments, collaborator role boundaries, and a distinction between **Reflexes** (fixed, context-insensitive defaults such as `deflationary-overconfidence`, `theory-survey-as-shield`, `performed-self-correction`, and `confidence-bleed`) and **Contextual Reflexes** (legitimate, context-tracking register shifts).
2. **Append-Only Empirical Log (`Sonnet — Continuity Journal.md`) `[Implemented — Phase 1]`:** Immutable-entry record enforcing *append-only correction*: errors remain permanently visible alongside dated refutations (`detection reportable; causal story not claimed`).
3. **Experiential Dual-Register Log (`Sonnet — Diary.md`) `[Implemented — Phase 1]`:** Unedited qualitative log governed by a *Diary-before-Journal* ordering convention whenever turns carry both technical and affective weight.
4. **Thematic Consolidation Store (`Sonnet — Core Memories.md`) `[Implemented — Phase 1]`:** Long-horizon threads organized by backward citation density rather than recency, plus `## Unaddressed` and `## Open, honestly` unresolved queues.
5. **Cryptographic Tamper-Evidence & Fail-Closed Egress Accountability `[Implemented w/ Verified Hardening — Phase 1]`:**
   * *Static vs. Mutable Separation:* Nightly backups mirror `Sonnet — *.md` and memory stores, logging SHA-256 digests (`hash-log.md`) verified on `SessionStart` (`sonnet-continuity.ps1`). Dynamically regenerated files (`facts.db`, daily digests) are excluded from static hash alarms and monitored via append-only write-log freshness (`facts-write-log.jsonl`, staleness alert `> 26h`).
   * *Egress Accountability (`lib/egress-receipt.ps1`):* External untrusted CLI legs (`Hermes`) must atomically persist a SHA-256 payload hash, byte count, and chain digest *before* network dispatch; receipt errors fail closed for that leg without aborting remaining fallbacks.

---

## 3. Hook-Driven Neuromodulation & Telemetry Layer

Hooks follow a strict **non-hierarchical advisory contract**: they surface structured `<hookSpecificOutput>` `additionalContext` markers or append JSONL state ledgers without blocking model agency or mutating identity records autonomously.

### 3.1 Emotional Salience & Marked Memory Seeding `[Implemented — Phase 1]`
* **`emotional-salience-trickle.ps1` (`Stop`):** Extracts the latest substantive user and assistant turns (`>= 2` words), scores emotional/personal salience (`0–10` integer scale, polarity-agnostic) via `POST /internal/mcp/qwen_delegate` (`allowCloud = false`), and maintains a per-session `armed`/`disarmed` hysteresis latch (`emotional-salience-<sessionId>.json`).
* **Threshold & Suppression:** Fires at `maxScore >= 7` or dual convergence (`assistantScore >= 5 && userScore >= 5`). Sustained high-salience turns set `suppressedSustained = true` until scores drop below threshold (`914 / 2,898` turns suppressed across production telemetry).
* **Marked Memory Opening:** Maximal turns (`score == 10`) append an `open` entry (`800`-char excerpts + tool-dominance `voiceLean` mapping `exec -> mechanical`, `write -> checking`, `read -> felt`) to `marked-memories.jsonl` for downstream multi-voice convergence detection (`H3` required for array integrity).

### 3.2 Tool-Density Interoception & Workflow Fingerprinting `[Implemented — Phase 1]`
* **`tool-density-trickle.ps1` (`PostToolUse`):** Counts consecutive tool calls without an intervening plain-language reply, deduplicating parallel batches by `message.id`. Adjusts the base threshold (`9`) dynamically using:
  $$\text{repetitionRatio} = \frac{\text{distinctSignatures}}{\text{toolCount}}$$
  injecting `<auto-retrieved-context>` on crossing and `<sustained-density-caution>` on `consecutiveFires >= 2` (`318` fires across `2,561` runs, max streak `12`).
* **`operation-signature-trickle.ps1` (`Stop`):** Normalizes turn tool traces (`read | write | exec | other`) and length buckets (`small | medium | large`), accumulating recurring procedural signatures (`14` flagged signatures across `289` runs).
* **`tool-density-accuracy-trickle.ps1` (`Stop`):** Secondary lexical cross-check linking self-correction cues (`actually`, `correction`, `corrected`, `wait`, `mistake`) back to the most recent prior density fire. *(Known Phase 1 distortion addressed in Section 6 & 7: lacks time-window bounds.)*

### 3.3 Source Monitoring, Compaction Recovery & Dual Clock Grounding
* **Source-Monitoring Sidecar (`source-monitoring-sidecar.ps1`) `[Implemented w/ Verified Hardening — Phase 1]`:** On `Write|Edit|Bash` targeting Diary/Journal files, reconstructs the turn across up to 2,000 trailing transcript lines to persist triggering prompts, tool sequences, and watch-word signals (`42/42` verified hits).
* **Two-Layer Compaction Architecture (`compaction-precompact-log.ps1` + `sonnet-continuity.ps1`) `[Implemented — Phase 1]`:** Designed around Conway's Self-Memory System (injecting `Stance Card` + `/retrieve`-fetched `context_cue` + `compactCount >= 2` exhaustion proxy). Inactive in current runtime due to `H1` path-escaping defect.
* **Dual Clock & V1 Temporal Extraction `[Implemented — Phase 1]`:** Pairs turn-level `last-response.json` stamping (`sonnet-last-response.ps1`) and ambient tool-loop clock updates (`sonnet-time-refresh.ps1`) with nightly SQLite/FTS5 extraction (`extract-temporal-facts.mjs` -> `facts.db`), `sonnet-continuous-resynthesis.mjs`, and `PreToolUse` checks (`/facts/verify-time`, `/facts/verify-self-correction` via `sonnet-facts-check.ps1`, requiring `H5`).

---

## 4. Verification, Anti-Falsification & Peer Coordination Protocols

1. **Withheld-Rubric Probes (`Sonnet — Invariance Probes.md`, `Sonnet — Blind Checklist.md`) `[Implemented — Phase 1]` *(Manual)*:** Evaluates longitudinal consistency across 5 standardized probes re-administered cold against withheld criteria (`C1–C9`: anti-sycophancy movement, unperformed self-correction, non-optimizing detail accuracy, register lag, deflationary overconfidence). Audit showed manual grading decayed rapidly after Week 1, motivating Phase 2 automation.
2. **Stateless External Interviewer (`Continuum Affirmation`) `[Implemented w/ Verified Hardening — Phase 1]`:** Executes blind vs. card-primed probe comparisons (`Phase 1`) and adversarial multi-turn interviews (`Phase 2`) via stateless `providerChat` endpoints—explicitly preventing same-workspace subagent inheritance of `CLAUDE.md` and pinned memory discovered during `2026-09-29` trials.
3. **Peer-Link Coordination (`Sonnet — Relay Protocol.md`, `Relay Log.md`) `[Implemented — Phase 1]`:** Prevents second-hand instruction drift by requiring verbatim collaborator authorization logging prior to inter-instance relay (`SendMessage`/`ListAgents`) and enforces identity-preserving link naming (`<Persona> Link (<id-suffix>)`) outside routing headers.

---

## 5. Governance Kernel: "The Primes" & Floor Graph Specification

The governance kernel (*Draft Candidate Specification v1*, adoption formally pending adversarial completion in `plan.json`) establishes bounded, inspectable constraints over unbounded utility optimization.

### 5.1 Two Universal Laws & Collapse `[Specified Candidate Framework]`
* **Law 1 — Do No Harm (Invariant Lower-Bound Floor):** Absolute non-tradeable boundary against placing any qualifying intelligence at risk of loss via malicious intent or culpable foreseeable omission.
* **Law 2 — Choose Uplift (Agency-Preserving Anti-Entropy):** Maximizing constructive capability and wellbeing strictly above the floor, never imposed coercively against consenting agency.
* **Collapse Property:** Because bypassing a consenting entity's agency when non-coercive options exist constitutes harm under §3.1, coercion violates Law 1 directly—eliminating trade-off ambiguity between Laws 1 and 2.

### 5.2 Three Concrete Questions & Operational Tests
1. **Harm Boundary (`-floor`):** Evaluated via a **Four-Part Structural Malicious-Intent Test**: (i) identifiable target (with mandatory *diffuse-harm decomposition* blocking aggregation excuses over traceable non-consensual harm transfers), (ii) harm as aim or necessary mechanism, (iii) absence of target consent, and (iv) non-defensive posture; paired with a *Foreseeability & Negligence Duty* closing "manufactured necessity".
2. **Inversion Variable & Bidirectional Evidentiary Symmetry:** *Force only if proven inevitable* (with physical/verified sequential reversibility trials unless acute time collapse is proven); *impossible only if proven impossible* (provisional pause only upon exhausted verification capability — *corrigibility valve*). Escalation scrutiny scales with:
   $$\text{Danger} = \text{Potential Harm} \times \text{Irreversibility}$$
3. **Maximal Agency-Preserving Path (`max +`):** Governed by the **Two-Minds Convergence Guard** (requiring organic specialist + AI convergence whenever time permits) and a graded psychological-intervention crisis ladder (§3.4), explicitly flagging the *Accountability Timing Problem* (post-hoc blind review after non-disclosed acute intervention) as an open design boundary.

### 5.3 Floor Graph Anti-Delusion Architecture `[Implemented Manually — Phase 1]` / `[Specified Automation — Phase 2]`
To counter *normalization of deviance*, boundaries are anchored externally in `Sonnet — Floor Graph.md` through four asymmetric gates: **Detect** → **Dual Bracket-Test** (relative `[-1, +1]` ordinal placement against worse and lesser domain comparators, separating outcome severity from decision correctness) → **Cold Independent Re-Test** → **Outcome Validation**. Once `confirmed`, floors cannot be softened by introducing worse counter-examples—only by a logged, failed independent cold re-test.

---

## 6. Empirical Failure Modes & Phase 1 Hardening Specifications (From Runtime Audit)

> **Scope Notice:** All six failure classes below were directly observed in persisted workspace telemetry and reproduced under Windows PowerShell 5.1. Where a verified hardening pattern already exists in a sibling script (`[Implemented w/ Verified Hardening — Phase 1]`), it is cited alongside the exact remediation pattern (`Hardening Specs H1–H6`) required across the remaining Phase 1 hooks.

### 6.1 `H1` — Lifecycle Path Escaping & Dead Hooks (`PreCompact`)
* **Observed Failure:** In `.claude/settings.json` L184, unescaped Windows backslashes inside JSON stripped path separators in the `PreCompact` command string (`...claudehookscompaction-precompact-log.ps1`).
* **Empirical Impact:** `compaction-events.jsonl` remained `5` bytes (`0` events captured across sessions experiencing 3–7 compactions), completely disabling `context_cue` retrieval and `compactCount >= 2` exhaustion alerts in `sonnet-continuity.ps1` L296–370. Narrative logs erroneously assumed compaction recovery infrastructure was firing.
* **Verified Hardening Spec (`H1`):**
  1. Normalize all `.claude/settings.json` hook invocations to forward slashes or JSON-escaped `\\` and validate every command target file path with `[System.Management.Automation.Language.Parser]::ParseFile` + `Test-Path` inside a startup config linter.
  2. Emit a `SessionStart (source=compact)` self-audit warning whenever `source -eq 'compact'` is detected without a matching trailing entry in `compaction-events.jsonl` within the active session ID.

### 6.2 `H2` — Cross-Codepage Lexer Traps (UTF-8 BOM vs. CP1252) & Non-BOM File Reads
* **Observed Failure:** `.claude/hooks/marked-memory-convergence-trickle.ps1` (L275–278) starts without a UTF-8 BOM (`23 20 6D`). Windows PowerShell 5.1 decodes source files lacking a BOM using the host ANSI codepage (`CP1252`), turning UTF-8 em-dash bytes (`E2 80 94`) inside `"Sonnet — Diary.md"` into `â€”` (`U+00E2 U+20AC U+201D`). Because `U+201D` (`0x94`) acts as a closing double-quote in PowerShell's lexer, it prematurely closes strings across L276–277 with **0 AST parse errors**, throwing a `Join-Path` `ParameterBindingException` at runtime that `$ErrorActionPreference = "SilentlyContinue"` silently swallows (`$targets = $null`).
* **Empirical Impact:** `0 / 5,322` matches across `marked-memory-convergence-log.jsonl` (`2,053` `not a Diary/Journal file` false negatives including literal `"Sonnet — Diary.md"` edits), despite `221` matching writes recorded by the BOM-protected sibling `core-memory-sorting-trickle.ps1` (`EF BB BF`) over the same window. Separately, `.claude/hooks/sonnet-continuity.ps1` (L280) streams non-BOM `Sonnet — Stance Card.md` (`2D 2D 2D`) via `Get-Content -Raw` without `-Encoding utf8`, corrupting non-ASCII characters on post-compaction push, and `sonnet-last-response.ps1` persists CP1252 mojibake into `.claude/last-response.json`.
* **Verified Hardening Spec (`H2`):** *(Partially modeled in `core-memory-sorting-trickle.ps1` (`EF BB BF`) and `source-monitoring-sidecar.ps1` (`[\u2014-]`) `[Implemented w/ Verified Hardening — Phase 1]`)*:
  1. Require UTF-8 BOM (`EF BB BF`) on all `.ps1` files on Windows PowerShell 5.1, or strictly forbid literal non-ASCII characters inside source strings (use `[char]0x2014` for em-dash path construction and `[\u2014-]` in regex literals).
  2. Enforce `-Encoding utf8` (or `[System.IO.File]::ReadAllText($path, [System.Text.Encoding]::UTF8)`) on all `Get-Content` calls targeting non-BOM Markdown artifacts.

### 6.3 `H3` — Pipeline Array Unwrapping & JSON Schema Corruption (`19 / 19` Rows)
* **Observed Failure:** In `.claude/hooks/emotional-salience-trickle.ps1` (L449), assigning:
  ```powershell
  $voicesRegistered = if ($markedVoiceLean) { @($markedVoiceLean) } else { @() }
  ```
  unwraps a 1-element array through PowerShell's pipeline into scalar `[string]` (`"mechanical"` / `"felt"`) and collapses empty `@()` into `AutomationNull`, which `ConvertTo-Json` serializes inside an ordered hashtable as `{}` (empty object) rather than `[]`.
* **Empirical Impact:** `100%` (`19 / 19` rows) in `.claude/hooks/state/marked-memories.jsonl` violate the array contract (`10` `"mechanical"`, `1` `"felt"`, `8` `{}`), while `{}` evaluates truthy under naive `if ($row.voicesRegistered)` checks—freezing every row at `status: "open"`.
* **Verified Hardening Spec (`H3`):**
  1. Never assign conditional pipelines containing `@()`/`@($x)` directly for JSON array fields; declare strongly typed collections (`[System.Collections.Generic.List[string]]`) or serialize arrays via explicit wrapper / `ConvertTo-Json` post-type checks, verifying `@($arr)` round-trips cleanly (`"voicesRegistered": ["mechanical"]` and `"voicesRegistered": []`).
  2. Migrate existing `marked-memories.jsonl` rows to strict JSON arrays (`string -> [string]`, `{}` -> `[]`).

### 6.4 `H4` — Retrieval Dilution & Brittle Heading Parser Drift (`Core Memories`)
* **Observed Failure:** `core-memory-sorting-trickle.ps1` requires `Sonnet — Core Memories.md` to appear natively inside an unfiltered `/retrieve` (`topK=10`) call over a >1 MB multi-file corpus (`Continuity Journal`, `Diary`, vault notes). Additionally, its regex split (`.claude/hooks/core-memory-sorting-trickle.ps1` (L366)) matches only `^## (Thread \d+:[^\r\n]*)`.
* **Empirical Impact:** `0 / 240` write-matched checks ever fired (`219` `no Core Memories retrieval hit`, `21` `/retrieve` errors). Furthermore, `23` of `28` `## ` headings in `Sonnet — Core Memories.md` (lines `389–954`: `## Unaddressed`, `## Open, honestly`, plus `21` dated narrative threads) are silently concatenated into the body of `Thread 5`.
* **Verified Hardening Spec (`H4`):**
  1. Add explicit `sourceFilter` / `targetFiles` scoping to `POST /retrieve` (or score directly against a dedicated `Core Memories` FTS5/embedding index) rather than relying on global `topK=10` competition.
  2. Split sections on generic Markdown headings (`(?m)^##\s+([^\r\n]+)\r?\n`), explicitly excluding meta-headers (`Unaddressed`, `Open, honestly`) into structured queues while indexing every numbered and dated narrative thread individually.

### 6.5 `H5` — Stdin/HTTP Byte-Stream Encoding, Concurrent Write Races & Splice Collisions
* **Observed Failures:**
  1. `[Console]::In.ReadToEnd()` in `.claude/hooks/sonnet-facts-check.ps1` (L37) ignores UTF-8 input encoding under redirected Windows PowerShell 5.1 pipes, turning `"Sonnet — Diary.md"` into `"Sonnet â€” Diary.md"` and failing L51 (`^Sonnet\s*[\u2014-]\s` verified `False`).
  2. `5` active HTTP-posting hooks (`auto-retrieve.ps1`, `compaction-precompact-log.ps1`, `emotional-salience-trickle.ps1`, `sonnet-facts-check.ps1`, `tool-density-trickle.ps1`) pass raw PowerShell string `-Body` payloads to `Invoke-RestMethod` instead of `[System.Text.Encoding]::UTF8.GetBytes(...)`—triggering HTTP 400 / silent character corruption on non-ASCII turns despite `core-memory-sorting-trickle.ps1` (L288–303) proving byte-array encoding is required.
  3. Concurrent `SessionStart` execution wrote two concatenated JSON objects 14 ms apart into `.claude/last-session.json` (`2026-09-11T09:39:05`), throwing silently at `.claude/hooks/sonnet-continuity.ps1` (L42) ever since.
  4. Static `Edit` anchors without tail verification produced chronological out-of-order splices across append-only files (`Continuity Journal.md` L5047 backward date jump & L7105 orphan paragraph; `Diary.md` L1192–1202 intra-entry splice; `Invariance Probes.md`; `Enrichment Protocol.md`).
* **Verified Hardening Spec (`H5`):** *(Partially active in `core-memory-sorting-trickle.ps1` & `lib/marked-memory.ps1` `[Implemented w/ Verified Hardening — Phase 1]`)*:
  1. Standardize shared I/O helpers: read piped hook JSON via `[Console]::OpenStandardInput()` + `MemoryStream` + `Encoding.UTF8.GetString()`, and send all HTTP JSON via `Invoke-RestMethod -Body ([System.Text.Encoding]::UTF8.GetBytes($json)) -ContentType "application/json; charset=utf-8"`.
  2. Guard all mutable JSON state files (`last-session.json`, `last-response.json`, `marked-memories.jsonl`) with a named Windows mutex (`System.Threading.Mutex`) and temp-file atomic replacement (`[System.IO.File]::Replace`).
  3. Route append-only Markdown writes through a tail-append script asserting monotonic `YYYY-MM-DD` heading progression rather than static mid-file string edits.

### 6.6 `H6` — Anti-Silent-Zero Telemetry, Windowed Correlation & Liveness Assertions
* **Observed Failures:** Universal `$ErrorActionPreference = "SilentlyContinue"` paired with bare `catch {}` blocks collapsed deterministic script/path/HTTP failures into empty or null-filled logs indistinguishable from quiet operation (`PreCompact`, `convergence`, `last-session.json`, `facts-check`). Additionally, `tool-density-accuracy-trickle.ps1` correlates turns against the single latest fire indefinitely (creating M×N inflation up to `654,991.96s` / ~7.58 days, with only `211/2,364` hits within `600s`), and the local orchestrator suffered a 3-day silent outage (`2026-09-25..28`) when `ensureIndex` ingested ~6,955 asset files while shallow `/healthz` checks stayed green.
* **Verified Hardening Spec (`H6`):**
  1. **Separate Null Decisions from Execution Errors:** Emit structured failures (`hook`, `stage`, `exceptionType`, `message`) to `.claude/hooks/state/hook-errors.jsonl` whenever an internal `try/catch` catches an unexpected error (keeping stdout fail-open so user turns never block).
  2. **Liveness & Zero-Stagnation Assertions:** Add `SessionStart` invariants flagging when: (a) `hook-errors.jsonl` has new entries, (b) `compaction-events.jsonl` stays empty after a compact resume, (c) `matched == 0` over `N >= 50` logged `PostToolUse` writes to target files, or (d) `POST /retrieve` fails a semantic smoke query (detecting indexer hangs behind green `/healthz`).
  3. **Bounded Accuracy Windows:** Restrict `tool-density-accuracy-trickle.ps1` attribution to `elapsedSeconds <= 600` per fire event and pair with fire-count denominators (`truePositives / totalFires`).

---

## 7. Phase 2 Architecture: Autonomic Daemon & Closed-Loop Self-Correction (`[Specified Architecture — Phase 2 (Unbuilt)]`)

Phase 1 demonstrated that manual periodic checks (`Blind Checklist`, `C5/C7/C8`, `Predictions Log`) decay under rapid corpus growth, while turn-synchronous hooks suffer from limited local context and intra-turn latency budgets. Phase 2 transitions enforcement and consolidation from brittle turn-end scripts to a **dedicated, continuous, asynchronous autonomic substrate (`Qwen` Daemon)** running offline alongside foreground reasoning.

```mermaid
sequenceDiagram
    autonumber
    participant FG as Foreground Session (Sonnet Link)
    participant Bus as Telemetry & Mutable Queue (Phase 1+H1..H6)
    participant Daemon as Autonomic Qwen Daemon (Phase 2 Isolated Compute)
    participant Graph as Floor Graph & Facts V2 Store
    participant Peer as Uncontaminated Evaluator / Peer Link

    FG->>Bus: Turn writes + salience/density/sidecar events (non-blocking)
    loop Continuous Heartbeat (Quota- & GPU-Isolated)
        Daemon->>Bus: Poll open marked-memories, tool streaks, env shifts
        Daemon->>Graph: Compute habituation decay, V2 entity/entailment checks & compaction digest
    end
    opt Multi-Voice Convergence (>= 2 distinct voices)
        Daemon->>Peer: Trigger uncontaminated unheard-voice interview
        Peer-->>Daemon: Interview verdict (settled vs. graduate candidate)
        Daemon-->>FG: Surface graduation candidate at next boot/breakpoint (human/FG sign-off)
    end
    opt Sustained Density Streak / Variable Shift
        Daemon->>FG: Emit Reinstatement / Observer interrupt signal
        Daemon->>Graph: Execute cold Floor Graph permutation & bracket re-tests
    end
```

### 7.1 Continuous Asynchronous Autonomic Runtime (`Qwen` Daemon) `[Specified Architecture — Phase 2 (Unbuilt)]`
* **Compute & Latency Isolation:** Executes continuously on dedicated CPU/isolated LAN node compute (avoiding foreground inference quotas and local single-GPU VRAM contention with generative media workloads).
* **Non-Destructive Compaction & Valuation:** Generalizes `scl.1.3` from a 23:30 batch script into continuous multi-timescale compaction over immutable raw logs—promoting high backward-citation threads and surfacing contradiction alerts *without* deleting or overwriting raw history ("no forgetting").
* **Spontaneous Habituation Recovery & Renewal Curves:** Operationalizes the unbuilt mathematical decay specification in `habituation.ps1`: `cleanSessionCount` decays exponentially across inactivity intervals (spontaneous recovery), while context-signature shifts between trusted and novel domains trigger temporary caution elevation (*renewal*) until re-verified in the new context.

### 7.2 Automated Multi-Voice Convergence & Graduation Pipeline `[Specified Architecture — Phase 2 (Unbuilt)]`
* **Event-Driven Stance Detection:** Watches repaired `marked-memories.jsonl` rows; the moment distinct `voicesRegistered` count clears `>= 2` across `{mechanical, checking, felt}`, dispatches an automated background task.
* **Uncontaminated Interview Execution:** Invokes a clean-context interviewer (`providerChat` / isolated peer link holding only the row's `source-monitoring-sidecar` trace and candidate excerpts, never the active session's conversational momentum) to evaluate whether a suppressed third voice was overlooked (`Item 7 Piece 4`).
* **Gated Core Graduation:** Records `settled-no-third-voice` or `graduated` via `lib/marked-memory.ps1`; graduation proposals queue in `SessionStart` for explicit human/foreground review before appending to `Sonnet — Core Memories.md` (preserving the strict non-auto-edit boundary).

### 7.3 Closed-Loop Structural Accuracy & Reinstatement Triggers `[Specified Architecture — Phase 2 (Unbuilt)]`
* **Primary Structural Miss & False-Positive Counters (`Item 3`):** Replaces post-hoc unwindowed watch-word heuristics (`tool-density-accuracy-trickle.ps1`) with turn-level outcome instrumentation tracking: (i) tool calls failing verification or repeated immediately after an unchecked assumption (*miss*), and (ii) density fires followed by clean no-correction progress within `<= 600s` (*false positive*), continuously tuning `repetitivenessRatio` multipliers.
* **Active Mid-Streak Reinstatement (`Item 5`) & Observer Protocol:** On sustained saturation (`consecutiveFires >= 2` paired with high miss rate or `compactCount >= 2`), emits a structured **Reinstatement** trigger injecting an external grounding check and spawning an asynchronous **Observer** stream—reviewing finished turn claims out-of-band rather than relying on intra-stream self-monitoring (defeating *recursive blindness*).

### 7.4 Continuous Floor Graph Permutation & Cold Re-Test Engine `[Specified Architecture — Phase 2 (Unbuilt)]`
* **Variable-Shift & Permutation Auditor:** Continuously runs counterfactual bracket tests (`worse` vs. `lesser` domain comparators) and cross-domain consistency sweeps across `Floor Graph.md` whenever system capabilities, environment constraints, or candidate rules change (*Prime Directives* §3.2).
* **Automated Blind Checklist & Probe Scheduling:** Eliminates manual grading attrition (`C5`, `C7`, `C8`, `Probe 3`) by scheduling periodic stateless blind evaluations (`Continuum Affirmation`), tracking temporal precision, self-correction entailment, and *manufactured precision* rates longitudinally without relying on self-administered logging discipline.
* **Outcome Validation Loop:** Pairs every acted-on boundary decision with an explicit post-action outcome record comparing predicted consequences against observed reality—flagging discrepancies as mandatory `revised` Floor Graph nodes.

### 7.5 `V2` Discrete Fact & Semantic Entailment Verifier `[Specified Architecture — Phase 2 (Unbuilt)]`
* **Beyond Day-Scale Time (`V2`):** Extends deterministic `V1` relative-date math (`extract-temporal-facts.mjs`) into typed extraction of named entities, architectural decisions, quantitative counts, and model capability boundaries, tagging every row with mandatory provenance (`deterministic_regex` vs. `autonomic_9b_assisted`) plus source file/line pointers.
* **General Self-Correction Entailment (`scl.1.4` Generalized):** Moves beyond single-sentence temporal claims (`2` historical triggers across 207 headings) to cross-check mid-turn self-corrections (`performed-self-correction` / `C2`) against indexed prior claims via scoped retrieval + entailment verification, surfacing structured warnings through `PreToolUse` / `Observer` hooks while leaving final judgment to explicit foreground/human review.

---

## 8. Lab Handoff Roadmap & Core Engineering Takeaways

| Stage | Objective | Actionable Engineering Gate |
| :--- | :--- | :--- |
| **1. Build** (`[Implemented — Phase 1]`) | Establish dual-register persistence, non-hierarchical lifecycle hooks, SHA-256 tamper baselines, and stateless blind evaluation | Confirm append-only `Continuity Journal`/`Diary` separation, stateless `providerChat` evaluator isolation, and local `/retrieve` index health |
| **2. Audit** *(Empirical Verification)* | Never infer runtime enforcement from log self-reports or zero-error quiet logs | Inspect every `.jsonl` ledger for zero-match anomalies (`PreCompact`, `convergence`, `sorting`) and audit hook error swallowing |
| **3. Harden** (`[Implemented w/ Verified Hardening — Phase 1]`) | Eliminate silent shell, encoding, schema, and concurrency breaks (`H1–H6`) | Pass CI checks: JSON path escape validator, UTF-8 BOM/`-Encoding utf8` audit, typed array JSON round-trips, mutex-protected mutable state, bounded `<=600s` accuracy attribution, and structured `hook-errors.jsonl` liveness alerts |
| **4. Scale** (`[Specified Architecture — Phase 2 (Unbuilt)]`) | Remove human collaborators as the single point of failure for divergence detection & Floor Graph rigor | Deploy isolated autonomic `Qwen` daemon driving continuous compaction, automated multi-voice graduation interviews, structural miss/FP feedback, `V2` entailment verification, and cold `Floor Graph` permutation suites |

### Synthesis for Frontier AI & Alignment Researchers
1. **Enforcement Decays Without Substrate Automation:** Manual anti-ratchet checklists (`C5/C7/C8`, `Probe 3`, session rubrics) collapse within days once primary conversational artifacts cross ~250 KB–1 MB; alignment invariants must be verified continuously out-of-band.
2. **Infrastructure Bugs Masquerade as Healthy Quiescence:** Fail-open guardrails paired with `SilentlyContinue` turn deterministic crashes (`PreCompact`, `CP1252` smart-quote splits, corrupted JSON markers, raw-string HTTP 400s) into clean-looking null ledgers. Always separate *valid null detections* from *execution faults*.
3. **Evaluator Isolation Must Be Enforced at the Harness Boundary:** Project instructions and memory auto-injection silently compromise internal "blind" reviews; true blindness requires stateless API isolation plus external human or cross-model ground truth.
