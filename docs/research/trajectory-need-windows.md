# Research: Trajectory Need-Windows for ADRD & Parkinson's Disease

**Ticket:** manjula25/Runaway #30 — "Research: trajectory need-windows for ADRD & Parkinson's."
**Purpose:** Surface population-level, stage-based *typical need windows* that a deterministic trajectory table can encode, feeding a planner that aligns anticipated care-milestones against benefit/equipment lead-times.
**Date compiled:** 2026-07-18

> **Scope & safety framing.** Everything below is **population-level decision-support, not individual clinical prediction.** Ranges are typical time-from-stage windows with **wide variance**. Progression is highly heterogeneous — especially across Parkinson's subtypes and dementia etiologies (Alzheimer's vs. vascular vs. Lewy body vs. frontotemporal). These numbers must never be surfaced to a family as "your relative will need X in N months." They exist to pre-stage benefits and equipment so a resource is *ready before* the need-window opens, not to forecast an individual.

---

## 1. Alzheimer's Disease & Related Dementias (ADRD)

**Staging anchors used:** Reisberg **FAST** (Functional Assessment Staging Tool, 7 stages with substages 6a–e, 7a–f) and the parallel **GDS** (Global Deterioration Scale). Cross-referenced to **CDR** (Clinical Dementia Rating: 0 / 0.5 / 1 / 2 / 3) and MMSE for the capacity milestone. FAST/GDS are the most useful axes for a logistics planner because they are **functionally defined** (dressing, bathing, toileting, ambulation), which maps directly to equipment and supervision needs. FAST 4 ≈ CDR 1 (mild); FAST 5–6 ≈ CDR 2 (moderate); FAST 7 ≈ CDR 3 (severe).

| Milestone | Stage range (FAST / GDS) | Typical time-window | Citation |
|---|---|---|---|
| **1. Supervision needed** (can't be safely left alone for long) | Onset of **FAST 5 / GDS 5** (early–middle stage); consolidates through FAST 6 | Begins ~**2–4 yrs** after mild-dementia onset (FAST 4 averages ~2 yrs; FAST 5 follows). Alzheimer's Assoc.: "early in the middle stages… too difficult or dangerous to be left alone." | [Alzheimer's Association — Middle-Stage Caregiving](https://www.alz.org/help-support/caregiving/stages-behaviors/middle-stage); [DementiaCareCentral — GDS durations](https://www.dementiacarecentral.com/aboutdementia/facts/stages/) |
| **2. 24-hour supervision** needed | **FAST 6 / GDS 6** (moderately severe → severe) | FAST 6 typically lasts ~**3.5–9.5 months** as a distinct stage; 24-hr supervision becomes a "medical necessity" by late middle / late stage | [DementiaCareCentral](https://www.dementiacarecentral.com/aboutdementia/facts/stages/); [Alzheimer's Association — Middle-Stage](https://www.alz.org/help-support/caregiving/stages-behaviors/middle-stage) |
| **3. Unsafe transfers** (fall/transfer risk needing equipment or 2nd person) | **FAST 7c and later (7c–7f)** — loss of independent ambulation; heightened fall risk builds from FAST 6 | Ambulation loss (FAST 7c) is a **late-stage** event; FAST 7 as a whole averages ~**1–2.5 yrs**. Transfer/fall risk rises through FAST 6 (incontinence, mobility decline) | [Compassus — FAST Scale (2023)](https://www.compassus.com/healthcare-professionals/determining-eligibility/functional-assessment-staging-tool-fast-scale-for-dementia/); [DementiaCareCentral](https://www.dementiacarecentral.com/aboutdementia/facts/stages/) |
| **4. Capacity likely lost** (POA window closing) | Financial capacity impaired **already in mild AD (FAST 4 / CDR 1)**; broad decisional capacity generally lost by **moderate dementia (CDR 2 / FAST 5–6, MMSE ≲ 19)** | **Contested / not sharply timed** — see gaps. Financial capacity measurably impaired at MMSE mean ~22 (mild AD). MMSE ≤ 19 "robustly predicts incapacity." Capacity is decision-specific and requires reassessment. | [Giannouli & Tsolaki, *Neurology International* 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC8788522/); [Darby & Dickerson, *Harvard Rev Psychiatry* 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5711478/) |

**Duration backbone (GDS/FAST, DementiaCareCentral averages):** FAST/GDS 4 ≈ 2 yrs → 5 ≈ 1.5 yrs → 6 ≈ 2.5 yrs (FAST-6 substages ~3.5–9.5 mo) → 7 ≈ 1.5–2.5 yrs. These are *averages with wide spread*, useful only for relative sequencing, not absolute forecasting.

### Confidence & gaps — ADRD
- **Highest confidence:** the *ordering* of milestones (supervision → 24-hr → incontinence → ambulation loss). FAST ordinality is validated by Guttman scalogram analysis (Sclan & Reisberg 1992).
- **Moderate confidence:** stage durations. Widely cited caregiver-education averages (DementiaCareCentral aggregates GDS/FAST); not a single peer-reviewed cohort. Real durations vary with etiology, age, and comorbidity.
- **Thin / contested — capacity-loss timing.** There is **no clean stage boundary**. Financial capacity is impaired even in *mild* AD, while some other decisional capacities persist into moderate dementia. Capacity is context- and decision-specific and must be individually assessed. Encode as a **wide, early-opening advisory window**, not a point. The planner's job is "start the POA conversation while capacity likely remains," not "predict the loss date."
- **Etiology caveat:** FAST/GDS were derived on Alzheimer's-type dementia. Vascular, Lewy body (fluctuating, earlier motor/fall risk), and frontotemporal (early behavioral/judgment loss) dementias deviate from this ordering.

---

## 2. Parkinson's Disease (PD)

**Staging anchors used:** **Hoehn & Yahr (H&Y)** stages 1–5 (original 1967 clinical-disability scale), with **MDS-UPDRS** as the granular motor/ADL axis. Note PD progression is **highly variable**; many people remain at H&Y 2 for years-to-decades and some never progress past H&Y 3. Time-from-diagnosis windows below draw on Parkinson's Foundation synthesis and the Sydney Multicentre longitudinal cohort.

| Milestone | Stage range (H&Y) | Typical time-window | Citation |
|---|---|---|---|
| **1. Supervision needed** (can't be safely left alone) | **H&Y 3 → 4** (postural instability present; independence eroding). Driven by fall risk and, later, PD dementia | Postural instability / falls emerge ~**7–10 yrs** post-diagnosis (median to H&Y 3); "independent living no longer safe" around **H&Y 4, ~8–15 yrs** | [Parkinson's Foundation — Progression (updated Mar 2026)](https://parkinsons.org/disease/progression); [Parkinson's Foundation — Stages](https://www.parkinson.org/understanding-parkinsons/what-is-parkinsons/stages) |
| **2. 24-hour supervision** needed | **H&Y 5** (wheelchair-bound or bedridden unless aided) | ~**12–20+ yrs** post-diagnosis; "full-time nursing care is typical" | [Parkinson's Foundation — Progression](https://parkinsons.org/disease/progression); [Parkinson's Foundation — Stages](https://www.parkinson.org/understanding-parkinsons/what-is-parkinsons/stages) |
| **3. Unsafe transfers** (fall/transfer risk needing equipment or 2nd person) | **H&Y 3** onset (postural instability is the *hallmark*; falls "a real and serious risk"), intensifying through **H&Y 4** (cane/walker for safety) | Balance loss / falls typically ~**10 yrs** post-diagnosis (median to H&Y 3 reported ~**7–10 yrs**). **Earliest actionable equipment-lead milestone in PD.** | [Parkinson's Foundation — Stages](https://www.parkinson.org/understanding-parkinsons/what-is-parkinsons/stages); [Parkinson's Foundation — Progression](https://parkinsons.org/disease/progression) |
| **4. Capacity likely lost** (POA window closing) | Tied to **PD dementia (PDD)**, not a single H&Y stage; risk rises in advanced disease (H&Y 4–5) | **Mean ~10 yrs** from PD onset to dementia; **≥75%** of those surviving >10 yrs develop dementia; cumulative incidence ~**48% by 15 yrs, ~83% by 20 yrs** (Sydney cohort). Older-onset PD progresses to dementia faster. | [Sydney Multicentre Study (Hely et al.), *Mov Disord* 2008](https://pubmed.ncbi.nlm.nih.gov/18307261/); [Epidemiology of PD dementia, *J Neurol Sci* 2010](https://www.jns-journal.com/article/S0022-510X(09)00819-3/abstract) |

### Confidence & gaps — PD
- **Highest confidence:** postural instability / fall risk arrives at **H&Y 3** and is the single most planner-relevant PD milestone (drives grab bars, transfer equipment, second-person transfers). Well-established across Parkinson's Foundation and clinical literature.
- **Moderate confidence:** time-from-diagnosis windows. The "postural instability ~10 yrs" and "H&Y 3 median 7–10 yrs" figures are cohort medians with **very wide spread**; newer therapy may shift them favorably (noted by Parkinson's Foundation). Many patients never reach H&Y 4–5.
- **Thin / contested — supervision timing & capacity.** PD "supervision needed" is **dual-driver** (motor fall-risk *and* cognitive/PDD) and doesn't map to one H&Y stage; treat as a range spanning H&Y 3–4. Capacity loss follows PDD onset, which is a probabilistic long-horizon event (mean ~10 yrs, but highly age-dependent), not a stage boundary.
- **Subtype caveat:** PD is heterogeneous — tremor-dominant courses progress slower; postural-instability/gait-difficulty (PIGD) and older-onset courses reach falls/dementia sooner. Dementia with Lewy bodies (a related α-synucleinopathy) presents cognitive/fall risk much earlier and should not be encoded with the PD timeline.

---

## 3. How to encode (proposed shape for the trajectory table)

Encode each row as a **(condition, staging_system, stage_or_range) → need_window** record. The need-window is a *relative-time band*, not an absolute date, and always carries provenance.

```
TrajectoryRow {
  condition:        "ADRD" | "PD"
  staging_system:   "FAST" | "GDS" | "CDR" | "HY" | "MDS-UPDRS"
  stage_range:      { from: <stage>, to: <stage> }          // e.g. FAST 5 -> 6
  milestone:        "supervision" | "24h_supervision"
                    | "unsafe_transfers" | "capacity_loss"
  window:           { low: <months>, high: <months>,
                      anchor: "from_diagnosis" | "from_stage_onset",
                      variance: "wide" }                      // never a point
  citation_ids:     [ ... ]                                  // required, >=1
  confidence:       "high" | "moderate" | "thin_contested"
}
```

**Rules for the planner:**
1. **Ranges only, never points.** Every window is `{low, high}` with `variance: "wide"`. If a planner needs a single number to sort against a lead-time, use the *low* bound (plan early) — never present it as a prediction.
2. **Citation is mandatory.** A row with no `citation_ids` is invalid and must not ship. No uncited numbers.
3. **Out-of-corpus is explicit, never guessed.** If a family's condition, stage, or milestone is not represented in this corpus (e.g., frontotemporal dementia transfer timing, atypical parkinsonism, an unstaged patient), the lookup returns a sentinel `OUT_OF_CORPUS` — the planner surfaces "no population window available; consult clinician," and must **never interpolate or invent** a window. Unknown stage → `UNKNOWN_STAGE`, treated the same way.
4. **Confidence propagates to the UI.** `thin_contested` rows (all capacity-loss milestones; PD supervision) render as advisory ranges with an explicit heterogeneity caveat, and open their planning window *early* rather than pretending to time the event.
5. **Lead-time alignment is the point.** The value delivered is `window.low − resource_lead_time`: e.g., if unsafe-transfer risk (PD, H&Y 3) opens ~7 yrs out and a Medicaid DME/grab-bar authorization takes ~3 months, the planner flags the paperwork trigger accordingly. The table supplies the need-window; lead-times live elsewhere.

---

## 4. Sources (full list, with dates)

1. Alzheimer's Association — **Middle-Stage Caregiving** (accessed 2026-07-18). https://www.alz.org/help-support/caregiving/stages-behaviors/middle-stage — 24-hr supervision / "unsafe to be left alone" in middle stage.
2. DementiaCareCentral — **Stages of Alzheimer's & Dementia: Durations & Scales (GDS/FAST)** (accessed 2026-07-18). https://www.dementiacarecentral.com/aboutdementia/facts/stages/ — GDS/FAST stage durations (Stage 4 ~2 yr, 5 ~1.5 yr, 6 ~2.5 yr / FAST-6 substages 3.5–9.5 mo, 7 ~1.5–2.5 yr).
3. Compassus — **Functional Assessment Staging Tool (FAST Scale) for Dementia** (2023). https://www.compassus.com/healthcare-professionals/determining-eligibility/functional-assessment-staging-tool-fast-scale-for-dementia/ — FAST substage definitions (6a–e incontinence, 7c ambulation loss).
4. VITAS Healthcare — **Understanding the FAST Scale for Alzheimer's** (accessed 2026-07-18). https://www.vitas.com/family-and-caregiver-support/support-by-medical-condition/understanding-the-fast-scale-for-alzheimers-disease — FAST 6 = constant supervision, substage descriptions.
5. Sclan S.G., Reisberg B. — **Functional assessment staging (FAST) in Alzheimer's disease: reliability, validity, and ordinality.** *Int Psychogeriatr* 1992. (FAST ordinality validated via Guttman scalogram; developed by Reisberg 1984.)
6. Giannouli V., Tsolaki M. — **Financial Incapacity of Patients with Mild Alzheimer's Disease.** *Neurology International* 2022. https://pmc.ncbi.nlm.nih.gov/articles/PMC8788522/ — financial capacity severely impaired in mild AD (MMSE mean ~22).
7. Darby R.R., Dickerson B.C. — **Dementia, Decision Making, and Capacity.** *Harvard Review of Psychiatry* 2017. https://pmc.ncbi.nlm.nih.gov/articles/PMC5711478/ — capacity is decision-specific, progressive, requires reassessment; no clean threshold. (MMSE ≤19 predicts incapacity, per capacity-tools literature.)
8. Parkinson's Foundation — **Stages of Parkinson's (Hoehn & Yahr)** (accessed 2026-07-18). https://www.parkinson.org/understanding-parkinsons/what-is-parkinsons/stages — H&Y stage descriptions; postural instability = H&Y 3 hallmark; H&Y 5 = around-the-clock care.
9. Parkinson's Foundation — **Parkinson's Disease Progression: Timeline & Stages** (page updated Mar 2026). https://parkinsons.org/disease/progression — median to H&Y 3 ~7–10 yr; H&Y 4 "independent living no longer safe" ~8–15 yr; H&Y 5 ~12–20+ yr.
10. Hely M.A., Reid W.G., et al. — **The Sydney Multicentre Study of Parkinson's disease: the inevitability of dementia at 20 years.** *Movement Disorders* 2008. https://pubmed.ncbi.nlm.nih.gov/18307261/ — dementia cumulative incidence ~83% at 20 yr.
11. **The epidemiology of dementia associated with Parkinson disease.** *Journal of the Neurological Sciences* 2010. https://www.jns-journal.com/article/S0022-510X(09)00819-3/abstract — >=75% of PD patients surviving >10 yr develop dementia; mean onset-to-dementia ~10 yr.

> **Provenance note.** Several caregiver-education aggregators (VITAS, Compassus, DementiaCareCentral) restate primary staging work (Reisberg FAST/GDS) rather than being primary sources themselves. They are cited for the *functional stage definitions and commonly-quoted durations*; the underlying clinical anchor is Reisberg's FAST/GDS and Hoehn & Yahr. For any figure that would drive an automated decision, re-verify against the primary literature before shipping.
