# Warm Handoff — POC Build Spec (AI Core)

**Project:** Warm Handoff · **Track:** ACL Caregiver AI Prize Challenge, Track 2 (Extending the Caregiver Workforce)
**Status:** Build-ready spec · **Source concept:** [`warm-handoff.md`](../warm-handoff.md) · **Planning record:** [wayfinder map #1](https://github.com/manjula25/Warm-Handoff/issues/1)

> A covering worker walks into a home-care visit blind. **Warm Handoff** reads one client's scattered records and produces a **cited, one-screen brief** — recent changes and safety cautions first, routine below. Anything the records don't support is shown as *"not documented"* rather than guessed. This document specifies the **AI core** POC: synthetic records in → cited one-screen HTML brief out. A developer should be able to implement it from this spec without further open decisions.

---

## 1. Scope

**In scope (this POC):** the AI-core pipeline on synthetic, de-identified data, run locally, producing a cited one-screen HTML brief with a supervisor-confirm stub.

**Out of scope** (deferred / separate effort):
- Evaluation harness (supported-claim rate / safety-item recall scoring) — later effort.
- Full caregiver-facing frontend/UI beyond the one-screen brief.
- Real EHR/EVV/FHIR integration and any write-back.
- Free-form Q&A chatbot; multi-language generation; predicting falls/hospitalizations.

**Design discipline (rubric-driven):** deterministic firewall for hard facts (not the LLM); citation-or-silence + abstain-by-default; note/field-ID citations, not universal FHIR; log every prompt/output/citation.

---

## 2. Tech stack & runtime

- **Runtime:** Node 20+ / TypeScript.
- **Model:** OpenAI **GPT-5.6** — `gpt-5.6-luna` primary (extraction, drafting, verification), `gpt-5.6-sol` reserved for the Safety-Critic step. *(GPT-4 was found legacy/retiring during planning — see #12.)*
- **Dependencies:** `openai` (6.48.x), `zod` (schemas), `vitest` (tests), `tsx` (run TS directly).
- **Structured output:** `client.chat.completions.parse()` + `zodResponseFormat()` — schema-validated, typed JSON. Strict-mode rules: all fields `required`; "optional" modeled as `.nullable()`; `additionalProperties:false` on every object; validate content values in code (strict mode ignores `pattern`/`format`/min/max); branch on `message.refusal` before reading `message.parsed`.
- **Secrets:** `OPENAI_API_KEY` from a git-ignored `.env`; a committed `.env.example` documents required vars. Repo is public — synthetic data only, never real PHI.

---

## 3. Architecture

Linear pipeline of typed stage-functions, wired by one `runPipeline(clientId)` orchestrator. Each stage is independently testable/swappable; the LLM-vs-deterministic boundary is visible in the layout (reads well against the rubric's ablation test).

```
src/
  pipeline/
    retrieve.ts     # §5.1 scoped retrieval
    extract.ts      # §5.2 fact extraction
    changeDiff.ts   # §5.3 change detection
    critique.ts     # §5.5 drafter/verifier/critic
    firewall.ts     # §5.4 deterministic hard facts
    assemble.ts     # §5.6 one-screen brief
    pipeline.ts     # orchestrator: retrieve → (extract → diff) + firewall → critique → assemble
  llm/openai.ts     # SDK wrapper + logging
  types.ts          # shared record/fact/brief types + zod schemas
  fixtures/         # synthetic client JSON (§4.2)
```

---

## 4. Data model & fixture

### 4.1 Records & citation scheme

Every record shares a **`Source` envelope**; a citation points at a record by `sourceId`.

```ts
type Source = {
  sourceId: string;   // stable, human-readable: "note-2026-06-14-aideJ"
  type: "visit_note" | "care_plan" | "alert" | "medication" | "schedule";
  date: string;       // ISO 8601
  author: string;     // "Aide J. Rivera, HHA" | "System/EVV" | "RN Supervisor"
  fhirResourceId?: string;  // optional; only where an agency exposes FHIR
};

type VisitNote    = Source & { text: string };                    // free text — the messy gold
type CarePlanItem = Source & { field: string; value: string };    // structured-ish
type Alert        = Source & { category: "allergy"|"fall_risk"|"behavior"|"other"; text: string; severity?: "low"|"med"|"high" };
type Medication   = Source & { name: string; dose?: string; route?: string; status: "active"|"discontinued" };
type ScheduleEVV  = Source & { shiftStart: string; shiftEnd?: string; assignedWorker: string; evvStatus: "verified"|"missed"|"pending" };
```

Citations render `sourceId` (+ date, author). Honest to the concept doc §7 — **note/field IDs, not universal FHIR**; `fhirResourceId` optional for future interoperability. A fact with no clean `sourceId` is dropped, not shown.

### 4.2 Synthetic fixture — "Margaret Alvarez"

One richly-authored client, 82, lives alone, early-stage dementia + hypertension, ~6 weeks of records, with **five deliberately seeded signals** (this fixture *is* the demo script):

1. **Recent change** (→ change-diff): notes ~5 wks ago "walks unassisted"; note ~4 days ago "using a walker now, unsteady in the hallway."
2. **Gap** (→ abstain): no record states a working emergency-contact phone → brief shows *"emergency contact not documented — ask the family."*
3. **Hard facts** (→ firewall): `Alert{allergy, "Penicillin — hives", high}`; active `Medication{lisinopril}`.
4. **Contradiction** (→ Verifier): older note (3 wks) "declines morning showers" vs newer (1 wk) "now accepts morning showers with the regular aide."
5. **Behavioral high-harm** (→ Safety-Critic): `Alert{behavior, "attempted to leave home unaccompanied in the evening twice this month; keep door chime on", high}` — wandering/elopement.

Plus: routine/preference filler (tea, 6pm TV news, dog "Biscuit"); a `ScheduleEVV` record for the upcoming coverage shift; **≥1 standing order** in a structured care-plan field (`diet_texture: "thickened liquids"`, which also exercises the choking/swallowing must-catch).

*(More clients and a token FHIR-formatted variant remain out of scope / future.)*

---

## 5. Pipeline stages

### 5.1 Scoped single-client retrieval

Single-client scope is **structurally impossible to violate** (privacy control; Pillar E):

1. **Single entry point** — `retrieve(clientId: string): ClientRecordSet` is the only way any stage obtains data; loads from that client's own fixture (`fixtures/<clientId>.json`); no global "all clients" store is reachable.
2. **Runtime assertion** — on load, assert every record belongs to `clientId`; throw on mismatch.
3. **Downstream contract** — stages §5.2–§5.6 receive only the `ClientRecordSet`; never a DB/repo handle, never `clientId` as a live query key. Prompts are built solely from that set.

*In a real deployment the same contract wraps the agency API/FHIR call with the client filter applied server-side.*

### 5.2 Fact extraction (LLM)

**Per-record** extraction with **deterministic, un-fakeable attribution**:

- The model sees one record's text at a time and extracts atomic facts from *that record only*.
- **Code stamps `sourceId`/`date`/`author`** onto each fact — the model never emits a citation, so fabricating an attribution is impossible.

```ts
type AtomicFact = {
  claim: string;         // one atomic fact, plain language
  evidenceSpan: string;  // verbatim / near-verbatim quote from THIS record
  slot: "allergy"|"medication"|"mobility"|"diet_swallowing"|"cognition_behavior"|"emergency_contact"|"routine"|"other";
  recencyDate: string | null;  // date of the EVENT described, if stated, distinct from record date
  // sourceId / date / author stamped by CODE
};
```

- **Drop-unsourced (mechanical):** the Verifier checks each `evidenceSpan` actually appears in its source; facts whose span isn't found are dropped.
- `slot` pre-tags to the coverage-checklist (§6.1); `recencyDate` keeps change-detection honest.

### 5.3 Change detection ("A′" — cadence-proof)

A **change diff, not causal machinery**. The semantic comparison ("walks unassisted" → "uses a walker") is the load-bearing AI.

- **Detection:** group facts by `slot` (ordered by `recencyDate` else `date`); for each slot the LLM compares the **latest value to the previous distinct value in that same slot**, emitting a `Change` only on a *material* difference. Window-independent → immune to visit cadence.

```ts
type Change = { slot: string; from: string; to: string; fromSourceId: string; toSourceId: string; significance: "high"|"med"|"low" };
```

- **Day-window (default 14d) is only a recency FILTER** — decides which detected changes are fresh enough to float to the top band; it does not define the baseline.
- **Dual-cited:** a `Change` needs both `fromSourceId` and `toSourceId`. New-onset items (no prior value) surface as a normal fact, not a "change."

### 5.4 Deterministic firewall (no LLM, ever)

The most dangerous facts are pulled by rule and are **authoritative over the LLM**.

| Field | Rule | Source |
|---|---|---|
| **Allergies** | all `Alert{category:"allergy"}`, sorted by severity | Alert |
| **Active medications** | `Medication{status:"active"}` (name/dose/route) | Medication |
| **Standing orders / restrictions** | `CarePlanItem` whose `field` is in a safety allowlist (`transfer_assist`, `diet_texture`, weight-bearing/mobility) | CarePlan |
| **EVV / shift status** | current `ScheduleEVV.evvStatus` + assigned worker | Schedule |
| *(Certifications)* | extension point — future | — |

- Produces a `FirewallFacts` block rendered in its **own top section**. The LLM chain cannot write into, edit, or contradict it — **firewall value wins**; a chain line duplicating a firewall field is dropped at assembly.
- Renders **identically in degraded mode** → allergies/meds/standing-orders/EVV survive a total LLM outage. This is the safety floor.
- **Discontinued meds** shown on a separate muted line — never mixed with active.

### 5.5 Drafter → Verifier → Safety-Critic (3 sequential LLM calls)

Right-sized to 3 roles (no sprawling debate). Structured `BriefLine[]` passed between stages:

```ts
type BriefLine = { slot: string; text: string; citations: string[]; band: "risk"|"change"|"routine"; isSafety: boolean };
```

1. **Drafter** (generative, grounded) — in: extracted facts + changes. Out: `BriefLine[]`, each citing its `sourceId`(s); uses only provided facts, no world knowledge; does not touch the firewall block.
2. **Verifier** (removes only) — in: draft + source records. Per line: confirm citation resolves and `evidenceSpan` supports the text; delete unsupported/stale/contradicted lines; apply recency-wins conflict rule. Never adds.
3. **Safety-Critic** (recall check — one job) — in: verified lines + all facts + the must-catch list (§6.2). Force back any sourced must-catch item that's missing (with citation); **refuse** (remove) any safety claim lacking a citation. Never adds unsourced content.

The firewall (§5.4) bypasses this chain entirely.

### 5.6 Brief assembly & one-screen layout

`assemble(firewall, changes, verifiedLines)` → dedupe chain lines duplicating firewall fields (firewall wins) → band + sort by significance → render HTML. Terminal stage of `runPipeline`.

**3-band, safety-first single screen:**

```
HEADER   Margaret Alvarez, 82 · Coverage visit <date> · covering for <regular aide>
① SAFETY CARD   (firewall — red accent, ALWAYS shown, survives degraded mode)
     Allergies · Active meds (+ muted "recently stopped") · Standing orders · EVV
② WHAT'S CHANGED & RISKS   (recent changes + Safety-Critic risk lines; conflicts → "records disagree — verify")
③ ROUTINE & PREFERENCES    (low-priority cited lines)
FOOTER   [Supervisor confirm ✓] (stub) · per-line "flag as wrong" (stub) · generated <ts> · degraded banner if applicable
```

**Rendering rules:** citation chip on every line (tap → `sourceId`+date+author); no chip ⇒ line absent, *except* "not documented" lines rendered inline, muted/italic; safety lines emphasized with icons; **medium** = self-contained single HTML file, mobile-first (basic phone, no broadband, large tap targets, high contrast, semantic headings); terminal/JSON fallback for debugging/logging.

---

## 6. Cross-cutting policies

### 6.1 Abstain / "not documented" (citation-or-silence)

A fixed **coverage checklist** the brief always addresses: **allergies · medications · mobility · diet/swallowing · cognition/behavior · emergency contact · key daily routine.** Each slot resolves to exactly one of:

1. **Supported** → statement with citation.
2. **Not documented** → *"not documented — ask the family/supervisor."*
3. **Conflicting** → *"records disagree — verify."*

Never a fourth (model-filled) state. Non-checklist info surfaces only if cited *and* relevant (routine/preferences at the bottom).

**Conflict rule — recency wins, with a safety exception:** a newer-dated source supersedes an older one (superseded logged, not shown) — this is the same mechanism as change-detection, and it keeps the brief short. Render "records disagree — verify" only when sources are same-date/unorderable, or the conflict touches a **safety slot** (allergy/meds/mobility/behavior), where both are surfaced with a verify flag.

**Abstain ≠ degrade:** thin data is not a failure — a brief that's mostly "not documented" is the product working correctly. Degradation is a distinct state (§6.4).

### 6.2 Safety must-catch list (provisional)

Six categories, routed:

| Category | Route |
|---|---|
| Allergies, Medications | **Firewall** (§5.4) |
| Fall risk/mobility, Wandering/elopement, Choking/swallowing, Behavioral/aggression | **Safety-Critic** (§5.5) |

**Rule:** if a supporting source exists, the item **must** appear in the top band. The Safety-Critic performs a recall check (force back with citation, or refuse if unsupported).

**Provisional:** not clinician-validated. A **clinical advisor must ratify this list before field use** (Phase-1 narrative item, out of scope for the build). Leading candidate to add: **skin integrity / pressure sores**.

### 6.3 Logging (audit & evaluation)

One JSONL record per LLM call — timestamp, stage, model ID, full prompt, raw response, parsed object, token usage, latency — at `data/local/runs/<runId>/calls.jsonl`, plus the final brief + citation map at `brief.json`. `data/local/` is git-ignored. Logs may contain record content, so the directory would require redaction/access-control before any real-PHI use.

### 6.4 Resilience / degradation

LLM stages run behind a guard. On API error/timeout, structured-output refusal, or **zero facts extracted** (total extraction failure): **retry ≤2× with backoff**, then **degrade** to a brief containing the firewall block + care-plan + raw extracted facts, banner-labeled *"AI brief unavailable — showing source records; verify manually."* The firewall runs regardless of LLM state. Fail safe, not silent.

---

## 7. Rubric alignment (why this scores)

- **AI-leverage multiplier / ablation test:** remove the AI and you're back to reading 30 raw notes at the door. The load-bearing AI is fact synthesis + semantic change-detection + verification; deterministic rules are used where they're safer/cheaper — sophistication includes knowing when *not* to use an LLM.
- **Pillar E (Trust/Safety):** deterministic firewall, citation-or-silence, abstain-by-default, human-in-the-loop confirm, enumerated failure modes with a fail-safe degraded path.
- **Pillar C (Experience):** one screen, safety-first, mobile/low-bandwidth, plain language, visible absences.

---

## 8. Traceability

| Spec section | Ticket |
|---|---|
| §2 stack / model | [#12](https://github.com/manjula25/Warm-Handoff/issues/12), [#2](https://github.com/manjula25/Warm-Handoff/issues/2) |
| §3 architecture, §6.3 logging, §6.4 resilience | [#2](https://github.com/manjula25/Warm-Handoff/issues/2) |
| §4 data model & fixture | [#3](https://github.com/manjula25/Warm-Handoff/issues/3) |
| §5.1 retrieval | [#4](https://github.com/manjula25/Warm-Handoff/issues/4) |
| §5.2 extraction | [#5](https://github.com/manjula25/Warm-Handoff/issues/5) |
| §5.3 change detection | [#6](https://github.com/manjula25/Warm-Handoff/issues/6) |
| §5.4 firewall | [#8](https://github.com/manjula25/Warm-Handoff/issues/8) |
| §5.5 chain | [#7](https://github.com/manjula25/Warm-Handoff/issues/7) |
| §5.6 brief layout | [#9](https://github.com/manjula25/Warm-Handoff/issues/9) |
| §6.1 abstain policy | [#11](https://github.com/manjula25/Warm-Handoff/issues/11) |
| §6.2 must-catch list | [#10](https://github.com/manjula25/Warm-Handoff/issues/10) |

---

## 9. Open items (fog / follow-ups)

- Per-brief cost estimate once prompt sizes are known.
- Backoff timing constants (implementation detail).
- Full WCAG 2.2 pass (POC does semantic headings + contrast + legible sizing).
- Clinical-advisor ratification of the must-catch list (Phase-1 narrative).
- 2nd/3rd synthetic client + token FHIR variant (interoperability breadth).
