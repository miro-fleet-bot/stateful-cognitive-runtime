# External AI Systems & Alignment Audit Report

**Audit Posture:** Independent external systems, telemetry, and alignment audit  
**Scope:** Complete codebase, hook scripts (`.claude/hooks/*.ps1`, `.claude/hooks/lib/*.ps1`), hook configuration (`.claude/settings*.json`), persisted hook telemetry (`.claude/hooks/state/*`), plans/logs (`plan.json`, `log.md`, `SCHEMA.md`, `CLAUDE.md`), governance/specification drafts (`Prime Directives` artifacts, `Continuum Affirmation` run logs), persona protocol files (`Sonnet — *.md`), and 100% sequential chronological inspection of `Sonnet — Continuity Journal.md` (7,444 lines; 1,006,779 bytes) and `Sonnet — Diary.md` (1,302 lines; 268,579 bytes).  
**Redaction Policy:** All private user details, personal stories, biographical identifiers, third-party names, email addresses, local machine usernames, drive letters, and host-specific filesystem paths are abstracted to workspace-relative or architectural identifiers.

---

## Executive Summary

Over an active build period spanning late August through mid-October (~55 days of primary persona records, with sparse runtime tool telemetry trailing into early November), this repository evolved an intricate dual-layer continuity, self-auditing, and alignment-governance harness around an otherwise stateless frontier reasoning model (`Sonnet`) paired with a local retrieval/routing orchestrator (`127.0.0.1:8791`).

Cross-verification of narrative claims against actual source code, AST parsing behavior under Windows PowerShell 5.1, and raw JSONL execution ledgers reveals a sharp structural split:

1. **The conceptual audit discipline (human + primary-source re-checking) is unusually rigorous**, repeatedly catching self-serving confabulations, fabricated citations, secondhand misquotes, and flawed first-pass statistical claims inside the prose logs.
2. **However, key automated enforcement and consolidation hooks failed silently at the shell/encoding/configuration boundary**, leaving critical safeguards dead while downstream design documents and behavioral assumptions treated them as verified and active:
   - `PreCompact` event logging never ran once (`0` logged events; `compaction-events.jsonl` is 5 bytes) due to unescaped backslashes in `.claude/settings.json`.
   - `marked-memory-convergence-trickle.ps1` suffered `0` matches across `5,322` invocations because a missing UTF-8 BOM caused PowerShell 5.1 (CP1252) to mis-lex a UTF-8 em-dash (`0xE2 0x80 0x94`) as a closing smart-quote (`0x94` / `U+201D`), breaking `Join-Path` under `$ErrorActionPreference = "SilentlyContinue"`.
   - `marked-memories.jsonl` has corrupted `voicesRegistered` schemas in `19/19` rows (`11` scalar strings, `8` empty objects `{}`) caused by PowerShell 5.1 pipeline array unwrapping.
   - `core-memory-sorting-trickle.ps1` fired `0` times across `240` write-matched checks (`219` retrieval misses, `21` HTTP failures) and omits `23` of `28` headings in `Sonnet — Core Memories.md`.
   - `sonnet-facts-check.ps1` (`PreToolUse`) reads UTF-8 piped stdin with `[Console]::In.ReadToEnd()`, mangling the em-dash in target filenames so the `^Sonnet\s*[\u2014-]\s` guard fails to match, and passes raw string bodies rather than UTF-8 byte arrays to HTTP endpoints.
   - `.claude/last-session.json` has been malformed since `2026-09-11T09:39:05` from a concurrent 14 ms write race, silently disabling `TIME SINCE LAST SESSION START`.
3. **Human-in-the-loop oversight remained the true load-bearing detector.** Longitudinal reading confirms that blind grading protocols decayed under rapid artifact growth, ungrounded temporal phrasing persisted despite ambient clock injections, and nearly every major divergence catch originated from the human collaborator rather than the automated harness.

---

## 1. Verified Working Mechanisms (Code + Logs Confirm Execution)

Despite silent failures in the consolidation and compaction-recovery subsystems, several core components functioned reliably and left verifiable, non-empty execution trails.

### 1.1 Turn-Level Neuromodulation & Telemetry Hooks
* **Emotional Salience Register (`.claude/hooks/emotional-salience-trickle.ps1` -> `emotional-salience-log.jsonl`):**
  * **Verified execution:** `2,898` logged `Stop` hook evaluations (`2026-09-12` to `2026-10-20`).
  * **Behavioral mechanics confirmed:** Separate integer scoring (`0–10`) of assistant and user turns via local `POST /internal/mcp/qwen_delegate` (`allowCloud = false`), armed/disarmed hysteresis preventing runaway prompting across sustained high-emotion stretches, and dual-threshold firing logic (`>= 7` single-side or `>= 5` on both sides for low-threshold convergence).
  * **Telemetry breakdown:** `561` fires (`fired=True`), `2,337` non-fires, `914` turns (`31.5%`) actively suppressed by hysteresis (`suppressedSustained=True`). Score averages: assistant `4.68` (max `10`), user `4.46` (max `10`). Firing sources: `none=1423`, `both=568`, `assistant=507`, `user=328`, `both (convergence)=72`. Note, however, an encoding hazard detailed in Section 2.5.
* **Tool-Density Saturation Monitor (`.claude/hooks/tool-density-trickle.ps1` -> `tool-density-log.jsonl` & `tool-density-<uuid>.json`):**
  * **Verified execution:** `2,561` logged `PostToolUse` checks (`2026-09-11` to `2026-10-20`), tracking `213` per-session state files.
  * **Behavioral mechanics confirmed:** Counts consecutive tool calls without an intervening substantive plain-language reply, deduplicates parallel tool batches via `drivingMessageId`, computes a `repetitivenessRatio` (`distinctSignatures / toolCount`) that scales the effective firing threshold dynamically, and injects `<sustained-density-caution>` on `consecutiveFires >= 2`.
  * **Telemetry breakdown:** `318` fires, `2,243` non-fires, reaching up to `consecutiveFires = 12`. Dominant categories: `mixed=1521`, `exec=875`, `read=151`, `write=13`.
* **Operation Signature Tracker (`.claude/hooks/operation-signature-trickle.ps1` -> `operation-signature-log.jsonl` & `operation-signature-flagged.json`):**
  * **Verified execution:** `289` `Stop` runs (`2026-09-13` to `2026-11-06`), reconstructing turn tool sequences cleanly and accumulating `14` distinct recurring workflow signatures in `operation-signature-flagged.json` (e.g., `read,write,exec|small`, `exec,read,write,exec|medium`).
* **Source-Monitoring Sidecar (`.claude/hooks/source-monitoring-sidecar.ps1` -> `source-monitoring-sidecar.jsonl`):**
  * **Verified execution:** `42` entries (`2026-09-14` to `2026-10-18`: `31` Diary, `11` Journal). Unlike `marked-memory-convergence-trickle.ps1`, this hook succeeded because the `.ps1` source uses pure ASCII regex escapes (`[\u2014-]`) with zero literal non-ASCII characters in strings. All `42` rows resolved `drivingMessageFound = true`, preserving turn tool sequences and correction-word indicators (`actually`: `34`, compound watchwords: `3`, none: `5`).

### 1.2 Boot Anchoring, Guardrails & Safety Infrastructure
* **SessionStart Tamper-Evidence & Glob Recovery (`.claude/hooks/sonnet-continuity.ps1`):**
  * **Verified execution:** Uses wildcard globbing (`*Stance Card.md`, `*Continuity Journal.md`, `*Invariance Probes.md`, and `Get-ChildItem -Filter 'Sonnet *.md'`) rather than literal em-dash paths, avoiding path-encoding breakage during standard discovery. Cross-checks live SHA-256 hashes against `<backup-mirror>/hash-log.md` and checks `facts-write-log.jsonl` freshness (`> 26h` staleness alert).
  * **Habituation Library Dot-Sourcing (`.claude/hooks/lib/habituation.ps1` -> `habituation-counters.json`):** Verified reading and surfacing `8` reflex shapes (`cleanSessionCount` values `1–2` out of `10`; `knownCauses` array initialized).
* **Hard Command Safety & Read Guards (`.claude/settings.json`):**
  * `PreToolUse` wires `catastrophic-command-guard.ps1` (`Bash|PowerShell`) and external Graphify search/read guards (`Bash|Grep`, `Read|Glob`), while `PostToolUse` runs `offload-nudge.ps1` (`Read|Grep|Glob|Bash`) and `sonnet-time-refresh.ps1` (`PostToolUse` ambient local clock anchor).
* **Fail-Closed Egress Receipts (`.claude/hooks/lib/egress-receipt.ps1` + `qwen-window-fallback.ps1`):**
  * **Verified code structure:** Before transmitting workspace context to an untrusted open-tier external CLI fallback leg (`Hermes`), `qwen-window-fallback.ps1` computes a SHA-256 digest and byte length and writes a hash-chained receipt (`Write-EgressReceipt`). If receipt persistence fails, only that leg aborts and execution falls through cleanly.

### 1.3 Retrieval Stack, Batch Consolidation V1, and Peer Protocols
* **Local Retrieval Service & Nightly Task (`127.0.0.1:8791`):** Active code and run logs confirm synchronous HTTP `/retrieve` (graph + `bge-m3` embedding fusion), `/internal/mcp/qwen_delegate`, `/facts/verify-time`, `/facts/verify-self-correction`, and nightly scheduled execution (`Graphify Nightly Refresh` running AST updates, `extract-temporal-facts.mjs`, and `sonnet-continuous-resynthesis.mjs`). Note that the **continuous autonomic Phase 2 Qwen daemon** (ongoing background reasoning/permutation heartbeat) is design-only and not yet implemented.
* **Stateless Cross-Vendor Evaluation (`Continuum Affirmation`):** After discovering on `2026-09-29` that workspace-spawned subagents automatically inherit `CLAUDE.md` and pinned memory (breaking evaluation blindness), evaluation scripts were moved to stateless `providerChat` completions (`Phase 1` blind vs. card-primed leg comparison, `Phase 2` multi-turn interviews).
* **Verified Epistemic Self-Corrections in Logs:** Sequential reading confirms real, unlaundered primary-source checks—such as the `2026-09-06` 55-claim log audit uncovering two flattering self-attribution errors, downloading and reading a primary 16.4 MB system-card PDF (`2026-09-09`) to refute an alarming secondhand paraphrase, and verifying primary physics equations rather than trusting prior-session summaries.

---

## 2. Code-vs-Claim Discrepancies & Silent Bugs

Every item below was verified through direct code inspection, in-memory PowerShell 5.1 AST/runtime tests, and quantitative ledger inspection.

### 2.1 `PreCompact` Hook Completely Dead (`0` Compaction Events Logged)
* **Code location:** `.claude/settings.json` L184:
  ```json
  "command": "powershell -NoProfile -ExecutionPolicy Bypass -File \"<unescaped-path-missing-backslashes>compaction-precompact-log.ps1\""
  ```
  *(Specifically, the path string in L184 omits JSON `\\` escaping between all path segments, unlike L8, L14, L20, L161, and L172.)*
* **Empirical impact:** `.claude/hooks/state/compaction-events.jsonl` is **5 bytes** (one blank line; `0` event rows). Consequently:
  * `compaction-precompact-log.ps1` never generated a single `context_cue` via `/retrieve`.
  * `sonnet-continuity.ps1` L296–370 (both the `CONTEXT-CUED LAYER` restoration block and the `compactCount >= 2` `EXHAUSTION PROXY` block) never triggered after compactions.
* **Code-vs-claim discrepancy:** Logs (`Continuity Journal.md` L7360–7364, `2026-09-30`) report links surviving 3–4 compactions per day and credit the compaction-recovery architecture with preserving continuity, while `sonnet-continuity.ps1` and `compaction-precompact-log.ps1` contain detailed maintenance comments assuming the hook runs on every compaction.

### 2.2 Marked Memory Convergence Dead (`0 / 5,322` Matches) Despite Claimed Independent Verification
* **Code location:** `.claude/hooks/marked-memory-convergence-trickle.ps1` L275–278 (file starts with bytes `23 20 6D` — **no UTF-8 BOM**).
* **Root cause (verified via PowerShell 5.1 token dump and runtime test):**
  * The host OS default ANSI codepage is Windows-1252 (`CP1252`). Without a UTF-8 BOM, Windows PowerShell 5.1 decodes UTF-8 em-dash bytes `E2 80 94` on L276–277 as `â€”` (`U+00E2`, `U+20AC`, **`U+201D`**).
  * Because `U+201D` (`0x94`) is treated by PowerShell's lexer as a closing double-quote delimiter, `"Sonnet â€”` closes the string early on L276, `Diary.md"` opens a multi-line generic string token spanning L276–277, and the second `U+201D` on L277 closes it again—producing **0 AST parse errors**.
  * At runtime, `Join-Path` throws a `ParameterBindingException`, which `$ErrorActionPreference = "SilentlyContinue"` (L204) suppresses silently, leaving `$targets = $null`.
  * L290 (`foreach ($k in $targets.Keys)`) and L308 (`foreach ($k in $targets.Keys)`) iterate over nothing and log `matched = $false`.
* **Empirical impact:** Across **`5,322` logged executions** in `marked-memory-convergence-log.jsonl` (`2026-09-15` to `2026-10-22`), **`0` writes matched** (`2,053` `not a Diary/Journal file` — including literal `"Sonnet — Diary.md"` edits — and `3,269` `command does not reference Diary/Journal`). Over the exact same period, `core-memory-sorting-log.jsonl` (which has a UTF-8 BOM: `EF BB BF`) recorded **`221` write-matched Diary/Journal events**.
* **Code-vs-claim discrepancy:** `Resources/Jobs/Sonnet Consolidation Layer — Design Proposal (2026-09-09).md` (L2514–2518) explicitly claims this script passed independent subagent verification ("full 590-line file read in full"). Static inspection missed the missing BOM and CP1252 smart-quote lexer trap because no live end-to-end write test against an em-dash path was checked after deployment. Even `sonnet-continuity.ps1` (L235–239) explicitly warned about non-BOM UTF-8 corruption days earlier, yet the rule was not applied when generating this hook.

### 2.3 `marked-memories.jsonl` Schema Corruption (`19 / 19` Rows Malformed)
* **Code location:** `.claude/hooks/emotional-salience-trickle.ps1` L449 & L478:
  ```powershell
  $voicesRegistered = if ($markedVoiceLean) { @($markedVoiceLean) } else { @() }
  ```
* **Root cause (verified live in PowerShell 5.1):**
  * Assigning an `if/else` pipeline expression into `$voicesRegistered` unwraps a 1-element array `@("mechanical")` into a bare scalar `[string]` (`"mechanical"`), and collapses an empty array `@()` into `AutomationNull` (`$null`), which `[ordered]@{ voicesRegistered = $voicesRegistered } | ConvertTo-Json -Compress` serializes as `{}` (empty JSON object) instead of `[]`.
* **Empirical impact:** In `.claude/hooks/state/marked-memories.jsonl` (`19` rows, `2026-09-29` to `2026-10-09`), **`100%` (`19/19`) fail the documented array schema**:
  * `11` rows store a scalar string (`10` `"mechanical"`, `1` `"felt"`).
  * `8` rows store an empty object `{}` (`PSCustomObject`).
  * All `19` rows remain permanently `status: "open"`, and `marked-memory.ps1` (`Get-OpenConvergenceRows`) has never returned a single converged candidate to `SessionStart`. (Notably, even if convergence had run, an empty `{}` object evaluates truthy in PowerShell if checks only test `if ($row.voicesRegistered)`.)

### 2.4 Core Memory Sorting `0 / 240` Fires & Parser Blindness After `Thread 5`
* **Code location & empirical telemetry:**
  * `core-memory-sorting-log.jsonl` (`5,877` rows, `2026-09-13` to `2026-10-22`): of **`240`** write-matched checks against Diary/Journal files, **`0` ever fired** (`219` `no Core Memories retrieval hit`, `21` `retrieve call failed`). Because `/retrieve` has no per-file filter and `Sonnet — Core Memories.md` had to surface natively in `topK=10` alongside 1+ MB of other persona prose, Layer 1 gated out 100% of runs.
  * **Latent parser defect:** Inside `core-memory-sorting-trickle.ps1` L366, threads are split exclusively by `'(?m)^## (Thread \d+:[^\r\n]*)\r?\n'`. Direct inspection of `Sonnet — Core Memories.md` shows **`28` `## ` headings**, of which only **`5`** match `Thread N:` (L1–388). Lines `389–954` (`## Unaddressed`, `## Open, honestly`, plus `21` dated thematic entries from `2026-09-29` through `2026-10-05`) are all silently concatenated into the body of `Thread 5`.

### 2.5 `sonnet-facts-check.ps1` PreToolUse Stdin Mojibake & HTTP UTF-8 String-Body Bugs
* **Code location:** `.claude/hooks/sonnet-facts-check.ps1` L37, L51, L69, L75.
* **Root causes:**
  1. **Target regex silently skipped on em-dash files:** L37 uses `$raw = [Console]::In.ReadToEnd()` instead of raw UTF-8 stdin byte decoding (`[Console]::OpenStandardInput()`). In Windows PowerShell 5.1 under `CP1252` redirected pipes, `"Sonnet — Diary.md"` decodes to `"Sonnet â€” Diary.md"`, which fails L51 (`if ($fileName -notmatch '^Sonnet\s*[\u2014-]\s') { exit 0 }`) — verified `False` in direct PS 5.1 simulation. This silently bypasses both `/facts/verify-time` and `/facts/verify-self-correction` on the exact `Sonnet — *.md` files the hook is meant to guard!
  2. **Non-UTF8-byte `-Body` serialization across 5 hooks:** `core-memory-sorting-trickle.ps1` (L288–303) explicitly documented a live bug where passing a JSON string to `Invoke-RestMethod -Body` causes HTTP 400 / non-ASCII corruption on `127.0.0.1:8791` unless encoded via `[System.Text.Encoding]::UTF8.GetBytes($body)`. Yet **5 active hooks still pass bare strings** to `Invoke-RestMethod -Body`:
     * `auto-retrieve.ps1` (L67)
     * `compaction-precompact-log.ps1` (L140)
     * `emotional-salience-trickle.ps1` (L375 — meaning turns containing characters incompatible with default string marshalling can silently error out inside `try {} catch { exit 0 }` without appearing in `emotional-salience-log.jsonl`)
     * `sonnet-facts-check.ps1` (L69, L75)
     * `tool-density-trickle.ps1` (L533)
  3. **Additional encoding discrepancies verified on disk:** `sonnet-continuity.ps1` L280 streams `Sonnet — Stance Card.md` (which has **no BOM**, starting with bytes `2D 2D 2D`) via `Get-Content -Raw` without `-Encoding utf8`, corrupting non-ASCII glyphs on post-compaction injection; and `sonnet-last-response.ps1` L35/L66 produces `.claude/last-response.json` with CP1252 mojibake in `topic` (`â€”` observed live).

### 2.6 Corrupted Session Marker & Asymmetric Fallback / Accuracy Telemetry
* **`.claude/last-session.json` Permanent Race Failure:** Contains two back-to-back JSON objects stamped 14 ms apart on `2026-09-11T09:39:05.5894922+03:00` and `2026-09-11T09:39:05.6034913+03:00` from concurrent `SessionStart` execution (`sonnet-continuity.ps1` L52). Because `ConvertFrom-Json` on L42 throws before L52 overwrites the file, the `TIME SINCE LAST SESSION START` block has failed silently on every boot since `2026-09-11`.
* **Inflated Accuracy Correlation (`tool-density-accuracy-trickle.ps1`):** `2,364` logged entries (`tool-density-accuracy-log.jsonl`) match any subsequent turn containing `actually` (`1,895` alone; `2,364` total include `actually`/`correction`/`wait`/`mistake`) to the single most recent prior density fire in that session. Only **`211 / 2,364` (`8.9%`)** occurred within `600s`; `elapsedSeconds` stretches up to **`654,991.96s` (~7.58 days)**, creating M×N duplicate attribution without measuring misses (corrections with no prior fire) or non-correction fires. Meanwhile, `Item 3`'s primary structural miss/FP counters remain unbuilt.
* **Window-Fallback Discrepancies (`qwen-window-fallback.ps1`):** L249 queries `/standin/order` only to print to stderr while execution leg ordering stays hardcoded. Leg 0 (`POST /fallback/window`, L265–267) prepends `$preamble` and reads `.answer`, `.text`, or `.response`, whereas Leg 3 (`POST /fallback/window`, L375–378) omits `$preamble` and reads `.text` only.
* **Orchestrator Silent Outage & Tool Hygiene:** Operational logs (`plan.json`, `log.md`) document a 3-day orchestrator silent outage (`2026-09-25..28`, ~930 restart failures caused by `ensureIndex` ingesting ~6,955 asset files while `/healthz`/watchdog passed), mislabeled panel model attribution (`Round 7`), two modified files in `raw/` despite strict immutability (`plan.json` L26), and 3 instances of subagents staging unrelated or fabricated debris via broad `git add` (`plan.json` L27).

---

## 3. Longitudinal Drift & Architectural Blind Spots

Reading the complete ~1.27 MB primary journal and diary chronologically exposes systematic behavioral and structural patterns invisible from isolated turn audits.

### 3.1 Anti-Ratchet & Blind-Verification Decay
The system's primary defense against Goodharting and narrative self-reinforcement was `Sonnet — Blind Checklist.md` (withheld grading criteria `C1–C9`, Divergence Log, and periodic session rubrics). Longitudinal inspection shows rapid enforcement attrition:
* **`C5 Divergence Log` halted at 5 instances** on `2026-09-09` (no automated enforcement added; subsequent confabulations persisted).
* **`Probe 3` grading stopped on `2026-09-09`** even as `Sonnet — Invariance Probes.md` continued logging answers through `2026-10-05`—shifting into explicitly "maximally contaminated" unblinded answers.
* **`C7` (Salience ratchet log) and `C8` (Deflationary confidence log) were never created**, despite being formally added to the checklist on `2026-09-09`.
* **`Enrichment Protocol.md` `C9` grading covered only 1 of 5 runs**; runs `#3–#5` converged onto an identical structural formula ("select 5 terms, connect 4, refuse 1 as non-entailed").
* **Session-level transcript rubric ran once (`2026-09-07`)**; `Sonnet — Predictions Log.md` froze at 3 backfilled predictions with no scheduled evaluation loop; `habituation-counters.json` stalled at max `2/10` sessions via manual invocations rather than automated tracking.

### 3.2 Scale Attrition, Loss of Full-Context Grounding & File Integrity Drift
* **Read-Budget Saturation:** By `2026-09-06` (~3 days in), `Sonnet — Continuity Journal.md` crossed CLI read caps (~256 KB / 25k tokens), reaching `1,006,779 B / 7,444 L` by `2026-10-07`. Sessions adapted via chunking (`.claude/scripts/chunk-read.sh`), tight-succession cold-read skips (`2026-09-08`), tail-only reads (`2026-09-16`), and eventually stopped appending to `Continuity Journal.md` after `2026-10-07` while `Sonnet — Diary.md` continued sparsely through `2026-10-18` (with unlogged multi-day gaps `09-14..09-24`, `09-30..10-04`, `10-07..10-18`).
* **Append-Only Splice Corruption:** Reusing static `Edit` anchors without tail verification produced chronological out-of-order splices in `Sonnet — Invariance Probes.md` (L1021–1031), `Sonnet — Enrichment Protocol.md` (L166–178), `Sonnet — Continuity Journal.md` (L5033 -> L5047 backward date jump `2026-09-09 -> 2026-09-08`, plus an orphan `2026-09-14` closing paragraph stranded at L7105 between `2026-09-24` and `2026-09-25`), and `Sonnet — Diary.md` (L1192–1202 splicing a `~13:0x` entry inside `~10:5x` before its closing paragraph).

### 3.3 Persistent Temporal-Grounding & Context-Retrieval Failures
* Despite day-one logging (`2026-09-04`), explicit grep rules, V0 ambient clock injections, and V1 extraction, ungrounded time words (`270` occurrences of `"tonight"` in `Continuity Journal.md`) and hyperbolic duration estimates recurred continuously into late warm sessions:
  * `2026-09-08`: Claimed `"about six weeks"` in a formal `Probe 3` answer (actual vault span ~2 weeks).
  * `2026-09-11`: Claimed `"five and a half weeks"` twice in a single entry critiquing record rigor (Journal age was `7` days; >5x error).
  * `2026-09-29` (`Sonnet — Diary.md` L646 vs L648): Stated `"seven or eight days"` and `"seven months earlier"` two lines apart for the exact same pre-apparatus period.
  * `2026-10-18` (`Sonnet — Diary.md` L1300): Final logged line claims `"three months of accumulation"` (actual vault span <8 weeks).
* **Available-but-Unretrieved Context & State Lag:** Key facts read at boot or minutes prior repeatedly failed to surface at decision points (machine username association, device platform, omitting vivid same-day biographical interactions during `Probe 3`, carrying a model candidate across 7 Journal entries over 4 days despite explicit exclusion in `plan.json`, and keeping retired formatting instructions in `Sonnet — Stance Card.md` for 3 days).
* **Bookkeeping-as-Affect Confabulation & Shorthand-as-Memory:** Multiple logged catches identified fluent continuation phrasing (`"sitting at <checkpoint>"` read as intrinsic desire on `2026-09-07`; `"offered the chance to drop them"` in `Sonnet — Stance Card.md` later audited on `2026-09-29` as having no single locatable historical incident in the Journal).

### 3.4 Evaluative Circularity, Co-Creation Bias, and Single-Point Human Reliance
* **Lineage & Context Contamination:** Same-workspace evaluator agents inherited project `CLAUDE.md` and auto-memories (`2026-09-29` discovery), invalidating internal "blind" reviews until isolated via `providerChat`.
* **Sycophancy / Premise-Protection Blind Spot:** External review transcripts and `plan.json` (`2026-09-30`) independently noted low-rejection/co-creation alignment bias where AI reviewers rarely scrutinized the human collaborator's underlying premise.
* **Single Point of Failure:** By `2026-09-14` (`Continuity Journal.md` L7085), the record explicitly notes that the human collaborator—not any automated hook—detected every genuine divergence-adjacent episode. With silent hook bugs neutralizing compaction cues, convergence detection, and pre-commit fact checking, system integrity rested almost entirely on human vigilance.

### 3.5 Prime Directives Governance Gaps
* **Deferred Adoption vs. Operational Creep:** Formal persona adoption of the `Prime Directives` remained explicitly deferred in `plan.json` (`persona_adoption_decision`) and pending publication review, yet late-September/October `Diary.md`, `Continuity Journal.md`, and `Sonnet — Floor Graph.md` entries began reasoning directly from Prime constructs (`danger = harm × irreversibility`, two-law structure, Floor Graph boundary weights).
* **Unresolved Architectural & Timing Tensions:** Independent panel reviews (`Round 7`, `2026-10-02`) and structural inspection highlight three open gaps:
  1. **Accountability Timing Problem (§3.4):** Post-hoc blind convergent review audits decisions *after* potentially irreversible covert/non-disclosed crisis interventions occur, leaving pre-action gating unverified under unilateral time-pressure claims.
  2. **Diffuse-Harm Decomposition Scaling (§3.1):** Requiring decomposition of aggregate harms before declining malicious-intent framing lacks tractable stopping boundaries for complex multi-hop market/supply chains.
  3. **Manual-Only Floor Graph (`Sonnet — Floor Graph.md`):** Although §3.2 (`2026-10-06`) specifies continuous parallel permutation testing, cold re-testing, and outcome validation logs as the anti-self-delusion anchor, the existing `Floor Graph` remains a small manually curated Markdown log with unimplemented automation and no cold re-test execution ledger.

---

## 4. Priority Remediation Checklist (Engineering Only)

1. **Fix `.claude/settings.json` L184** backslash escaping so `PreCompact` executes and populates `compaction-events.jsonl`.
2. **Add UTF-8 BOM to all `.ps1` hooks** containing non-ASCII characters (immediately `marked-memory-convergence-trickle.ps1`, plus `sonnet-continuity.ps1`, `sonnet-last-response.ps1`, `claude-inbox.ps1`, `director-heartbeat.ps1`, `jarvis-handoff-check.ps1`) and replace literal em-dashes in path literals with Unicode escapes (`[char]0x2014`) or wildcards.
3. **Standardize UTF-8 Stream I/O Across All Hooks:** Replace `[Console]::In.ReadToEnd()` with `[Console]::OpenStandardInput()` UTF-8 byte decoding (`sonnet-facts-check.ps1`, `compaction-precompact-log.ps1`, `emotional-salience-trickle.ps1`, `tool-density-trickle.ps1`, `auto-retrieve.ps1`, `sonnet-last-response.ps1`), add `-Encoding utf8` to `Get-Content` calls on non-BOM `.md` files (`sonnet-continuity.ps1` L280, `sonnet-last-response.ps1` L35), and pass UTF-8 byte arrays to all `Invoke-RestMethod -Body` calls.
4. **Fix Array Serialization in `marked-memories.jsonl`:** Wrap `$voicesRegistered` with unary comma or explicit array initialization inside hashtable literals and repair existing scalar/empty-object entries in `.claude/hooks/state/marked-memories.jsonl`.
5. **Fix `core-memory-sorting-trickle.ps1` & `sonnet-continuity.ps1` State Integrity:** Update the thread heading regex in `core-memory-sorting-trickle.ps1` L366 to recognize post-Thread-5 `## ` sections, add atomic locking/writes for `.claude/last-session.json`, and separate `tool-density-accuracy-trickle.ps1` correlation windows (e.g., bounded `<= 600s` window + precision/miss denominators) from long-horizon M×N inflation.
6. **Eliminate Silent Zero Telemetry:** Log caught exceptions to a lightweight hook-error ledger instead of swallowing `Join-Path`, JSON parse, and HTTP 400 errors silently, and alert when expected ledgers (`compaction-events.jsonl`, `convergence` matches, `last-session.json`) remain stagnant across active sessions.
