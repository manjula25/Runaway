# Evaluation Framework & Rubric
## ACL Caregiver AI Prize Challenge

**Version:** 1.0 | **Prepared:** July 2026
**Applies to:** Track 1 (AI Tools for Caregivers) and Track 2 (AI Tools for Extending the Caregiver Workforce), across Phases 1–3 (Design → Implementation → Scaling)

---

## 1. Design Philosophy

This rubric rests on four principles:

1. **AI-leverage is a multiplier, not a pillar.** A solution can score well on outcomes yet be a workflow tool with AI sprinkled on top. Rather than making "innovative use of AI" one pillar among many (where it gets diluted), the depth and necessity of AI is scored separately and applied as a **multiplier** on the weighted base score. Solutions where AI is load-bearing are rewarded; solutions where AI is decorative are structurally capped.
2. **Outcomes over demos.** Caregiving is a domain drowning in pilot-ware. The rubric weights *evidence of transformation* (burden reduced, hours returned, turnover lowered, adverse events prevented) above polish.
3. **The caregiver is the user, not the patient.** Both tracks target the *caregiver* (family or paid). Solutions are scored on what they do for the person providing care — a common failure mode is drifting into care-recipient clinical tooling.
4. **Phase-appropriate expectations.** A Phase 1 design concept cannot show longitudinal data; a Phase 3 scaling entry must. Pillar weights shift by phase (Section 6).

**Scoring formula:**

```
Final Score = (Σ Pillar Score × Pillar Weight) × AI-Leverage Multiplier
```

Each pillar is scored 1–5. Base score is normalized to 100. Multiplier range: 0.6× – 1.3×.

---

## 2. Core Pillars (Base Score)

### Pillar A — Problem Fit & Caregiver-Centeredness (15%)

*Does this solve a real, painful, prevalent caregiving problem — as caregivers actually experience it?*

| Score | Anchor |
|---|---|
| 5 | Targets a top-tier, well-evidenced burden (e.g., care coordination chaos, documentation load, respite gaps, medication management, night-time monitoring anxiety, navigating benefits/services). Co-designed with caregivers/direct care workers; evidence of user research with the actual population, including low-tech-literacy, non-English-speaking, and rural users. |
| 4 | Clear, significant problem; some direct caregiver input; persona work is credible. |
| 3 | Real problem but generic framing; caregiver input is anecdotal or assumed. |
| 2 | Problem is marginal, or the solution actually serves clinicians/payers with caregivers as an afterthought. |
| 1 | Solution in search of a problem; no evidence the target population wants this. |

**Red flags:** conflating care recipient with caregiver; "caregivers will love this" with no contact with caregivers; assuming smartphone/broadband ubiquity.

### Pillar B — Effectiveness & Outcome Transformation (20%)

*Does it deliver a step-change — in the number and quality of outcomes — not a marginal improvement?*

| Score | Anchor |
|---|---|
| 5 | Quantified, credible evidence (or in Phase 1, a rigorous measurement plan with validated instruments — e.g., Zarit Burden Interview, caregiver strain index, turnover/retention rates, time-use studies) of ≥30–50% improvement on a primary outcome. Counterfactual thinking is explicit: what happens without the tool. |
| 4 | Meaningful measured improvement (10–30%) or strong pilot signal with sound methodology. |
| 3 | Plausible mechanism of benefit; measurement plan exists but weak (self-report only, no baseline). |
| 2 | Benefits asserted, not designed to be measured. |
| 1 | No theory of change connecting features to caregiver outcomes. |

**Track lens:** Track 1 → burden, stress, confidence, hours reclaimed, care quality, delayed institutionalization. Track 2 → effective workforce capacity added, retention/turnover, time-per-visit efficiency, ratio of clients served safely, onboarding/training time compressed.

### Pillar C — Superlative Experience & Accessibility (12%)

*Is it genuinely usable by exhausted, time-poor, often older or disabled users — and delightful enough to be retained?*

| Score | Anchor |
|---|---|
| 5 | Near-zero-friction adoption (works via channels users already have: phone call, SMS, voice); WCAG 2.2 AA+; multilingual; cognitive-load-aware design; evidence of sustained engagement/retention, not just downloads. Degrades gracefully offline/low-bandwidth. |
| 4 | Strong UX with accessibility deliberately engineered; some retention evidence. |
| 3 | Competent app-grade UX; accessibility is checkbox-level; retention untested. |
| 2 | Requires training or tech fluency the population lacks. |
| 1 | Adds burden (yet another app, another login, more data entry). |

**Key test:** Does the tool *remove* work or *relocate* it? Tools that shift documentation burden from agency to caregiver score ≤2 here regardless of polish.

### Pillar D — Cost, Efficiency & Economic Viability (13%)

*Is the unit economics compatible with a sector that runs on Medicaid rates and unpaid labor?*

| Score | Anchor |
|---|---|
| 5 | Cost-per-caregiver-served is trivially low or reimbursable through an identified mechanism (Medicaid HCBS waivers, OAA Title III-E, MA supplemental benefits, employer benefits); credible ROI model (e.g., cost of tool vs. cost of one avoided ER visit, one month of delayed nursing home placement, or one avoided direct-care-worker replacement at ~$4–6K turnover cost). Inference/AI costs modeled and sustainable. |
| 4 | Sound cost model; payer path plausible but not yet secured. |
| 3 | Costs understood; business model is "grants then figure it out." |
| 2 | Unit economics require pricing the target population out. |
| 1 | No cost thinking; AI compute costs would sink it at scale. |

### Pillar E — Trust, Safety, Ethics & Responsible AI (15%)

*Can a vulnerable population depend on this without being harmed by it?*

| Score | Anchor |
|---|---|
| 5 | Explicit safety architecture: hallucination containment (guardrails, grounding/RAG on vetted sources, escalation to humans for medical/legal/financial advice), crisis-detection pathways, privacy-by-design (HIPAA posture where applicable, clear data ownership, no dark-pattern data monetization), bias evaluation across demographics, transparency about AI's role, human-in-the-loop for consequential actions. Failure modes enumerated with mitigations. |
| 4 | Strong safety design; most failure modes addressed; independent review planned. |
| 3 | Standard disclaimers and basic guardrails; no adversarial thinking. |
| 2 | Safety treated as a legal disclaimer; unbounded LLM advice to vulnerable users. |
| 1 | Actively risky: unsupervised medical guidance, surveillance without consent, exploitative data practices. |

**Non-negotiable gate:** A score of 1 on Pillar E disqualifies the submission regardless of total score.

### Pillar F — Scalability, Sustainability & Ecosystem Fit (13%)

*Can it reach millions, plug into the existing aging/disability network, and survive after the prize money?*

| Score | Anchor |
|---|---|
| 5 | Architecture scales technically and organizationally; integrates with the existing infrastructure (AAAs, ADRCs, CILs, home care agencies, EVV systems, 211 networks) rather than bypassing it; interoperability via standards where relevant (FHIR, HL7, open APIs); credible distribution strategy; team capacity and partnerships to execute. |
| 4 | Scales technically; distribution strategy identified; partnerships forming. |
| 3 | Works as standalone; scaling is aspirational. |
| 2 | Bespoke deployment per site; no ecosystem integration. |
| 1 | Demo-only architecture; no path beyond pilot. |

### Pillar G — Innovation & Differentiation (12%)

*Is this new — or a re-skin of what already exists?*

| Score | Anchor |
|---|---|
| 5 | Novel mechanism, not just novel packaging: a genuinely new way of solving the problem (new interaction paradigm, new data leverage, new workforce model enabled by AI). Clearly differentiated from the existing caregiver-app graveyard; team can articulate why incumbents haven't/can't do this. |
| 4 | Meaningful novelty in approach or population reached. |
| 3 | Competent recombination of known parts. |
| 2 | Feature-level tweaks on existing category (yet another reminder/scheduling app + chatbot). |
| 1 | Direct clone of existing tools. |

> Note: raw novelty is deliberately only 12% — in this domain, *boring technology deployed superbly* can beat exotic technology deployed poorly. The AI-leverage multiplier (below) is where AI-specific innovation is rewarded.

---

## 3. AI-Leverage Multiplier (0.6× – 1.3×)

*Assessed independently after base scoring. Question: is AI the load-bearing element, and is it applied in a way uniquely enabled by modern AI/GenAI?*

| Multiplier | Level | Description |
|---|---|---|
| **1.3×** | **AI-Native** | The solution is *impossible* without modern AI. AI performs the core value-creating work: e.g., agentic coordination across fragmented services; multimodal understanding (voice + vision + sensor) for passive burden reduction; LLM-powered just-in-time training that adapts to each direct care worker; synthesis of unstructured care context into actionable plans. Removing the AI removes the product. Architecture shows sophistication: appropriate model choice, grounding, evals, cost-aware inference, deterministic guardrails around probabilistic components. |
| **1.15×** | **AI-Differentiated** | AI provides the decisive advantage over non-AI alternatives, though a degraded non-AI version could exist. Thoughtful application beyond a wrapped chatbot. |
| **1.0×** | **AI-Enabled** | AI meaningfully improves a solution that would still function without it. Competent but conventional use (summarization, Q&A, transcription). |
| **0.8×** | **AI-Adjacent** | AI is peripheral — a chatbot bolted onto a directory, scheduling, or CRM product. The pitch says AI; the product says software. |
| **0.6×** | **AI-Washing** | AI claims are cosmetic, misrepresented, or the "AI" is rules/keyword matching rebranded. |

**Evaluator probes:** Ablate the AI — what remains? Is the AI doing judgment work or garnish work? Do they have evals? Can they explain their model/architecture choices and failure rates? Is GenAI used where deterministic logic would be safer and cheaper (a *negative* signal — sophistication includes knowing when *not* to use an LLM)?

---

## 4. Track-Specific Emphasis

| Dimension | Track 1: AI Tools for Caregivers | Track 2: Extending the Caregiver Workforce |
|---|---|---|
| Primary outcome family | Caregiver burden, wellbeing, confidence, hours reclaimed, sustained caregiving capacity, delayed institutionalization | Effective capacity added, retention/turnover, training time, safe client-to-worker ratios, documentation time, job quality |
| Pillar A lens | Family caregiver realities: sandwich generation, distance caregiving, dementia care, benefits navigation | Direct care worker realities: low wages, high churn (~65–80% in some segments), fragmented scheduling, EVV compliance load |
| Pillar D lens | Affordability to families / OAA & Medicaid funding streams | Agency ROI: cost of tool vs. cost of turnover, missed visits, compliance penalties |
| Pillar F lens | Distribution through AAAs, ADRCs, caregiver support programs | Integration with agency systems, EVV, state Medicaid HCBS infrastructure, training/credentialing bodies |
| Caution flag | Tools that surveil the care recipient in the name of helping the caregiver | "Extending the workforce" framings that mean *replacing* workers or intensifying workloads without improving job quality |

---

## 5. Scoring Mechanics

- **Scale:** 1–5 per pillar, whole or half points.
- **Base score:** Σ(pillar × weight) → normalized to 100.
- **Final score:** base × AI-leverage multiplier (theoretical max 130).
- **Panel calibration:** each submission scored by ≥3 evaluators; discuss any pillar with ≥2-point spread; report median.
- **Gates (disqualifying regardless of score):**
  - Pillar E = 1 (safety/ethics failure)
  - Fabricated or unverifiable evidence claims
  - Solution does not materially involve AI (multiplier 0.6 + Pillar G ≤ 2 should trigger review)

**Interpretation bands (post-multiplier):**

| Band | Score | Meaning |
|---|---|---|
| Exceptional | ≥ 95 | Fund and fast-track; likely category-defining |
| Strong | 80–94 | Fund; monitor identified gaps |
| Promising | 65–79 | Conditional advance; require remediation of weakest pillar |
| Developing | 50–64 | Do not advance; provide structured feedback |
| Weak | < 50 | Do not advance |

---

## 6. Phase-Adjusted Weights

Expectations shift as the challenge moves from concept to scale:

| Pillar | Phase 1: Design | Phase 2: Implementation | Phase 3: Scaling |
|---|---|---|---|
| A — Problem Fit & Caregiver-Centeredness | **20%** | 15% | 10% |
| B — Effectiveness & Outcomes | 15% | **25%** | **25%** |
| C — Experience & Accessibility | 12% | **15%** | 12% |
| D — Cost & Economic Viability | 10% | 12% | **18%** |
| E — Trust, Safety & Responsible AI | **18%** | 15% | 13% |
| F — Scalability & Ecosystem Fit | 10% | 8% | **17%** |
| G — Innovation & Differentiation | **15%** | 10% | 5% |

**Phase evidence expectations:**

- **Phase 1 (Design):** rigor of thinking. Judged on problem evidence, theory of change, measurement plan, safety architecture on paper, and a working prototype/demo of the AI core. No outcome data expected; a *credible plan to produce it* is.
- **Phase 2 (Implementation):** proof in the field. Real users, baseline-vs-post measurements, retention data, safety incidents log (and honesty about them), early cost-per-user actuals.
- **Phase 3 (Scaling):** proof of replication. Multi-site results, durability of outcomes, payer/partner commitments, unit economics at volume, evidence the ecosystem (AAAs, agencies, states) can adopt without heroics.

---

## 7. Evaluator Worksheet (per submission)

```
Submission: ____________  Track: 1 / 2   Phase: 1 / 2 / 3

Pillar A  Problem Fit ............... __ /5  × weight → ____
Pillar B  Outcomes .................. __ /5  × weight → ____
Pillar C  Experience/Accessibility .. __ /5  × weight → ____
Pillar D  Cost/Economics ............ __ /5  × weight → ____
Pillar E  Safety/Responsible AI ..... __ /5  × weight → ____   [Gate: score of 1 = DQ]
Pillar F  Scalability/Ecosystem ..... __ /5  × weight → ____
Pillar G  Innovation ................ __ /5  × weight → ____

Base Score (normalized /100): ______
AI-Leverage Multiplier: 0.6 / 0.8 / 1.0 / 1.15 / 1.3
FINAL SCORE: ______

Strongest pillar & why: ______________________________________
Weakest pillar & required remediation: _______________________
One-sentence verdict: ________________________________________
```

---

## 8. Cross-Cutting Probes for Judges

1. **The ablation test:** Remove the AI. What's left? (Multiplier calibration.)
2. **The 2 a.m. test:** An exhausted caregiver at 2 a.m. — does this help in under 60 seconds, or does it demand cognition they don't have?
3. **The Medicaid test:** Can the economics survive public-payer rates and unpaid family budgets?
4. **The graveyard test:** Why did the last ten caregiver apps in this category die, and why won't this one?
5. **The harm test:** Describe the worst realistic thing this tool could do to a vulnerable person. Did the team already know the answer?
6. **The workforce dignity test (Track 2):** Does this make direct care work *better*, or just more monitored?
7. **The ecosystem test:** Does this strengthen the existing aging/disability network or route around it?
