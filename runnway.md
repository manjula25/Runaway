Warm Handoff — Detailed Plan

A verified continuity brief for home-care coverage visits
Target: ACL (Administration for Community Living) Caregiver AI Prize Challenge — Track 2 (AI Tools for Extending the Caregiver Workforce)
Version: draft 1 · for team review


0. Assumptions this plan is built on

State these openly; change them as facts firm up.


The customer is a US home-care agency (Medicaid HCBS and/or private-pay) that coordinates many clients across many workers.
We are writing for Phase 1 (Design), due July 31, 2026, then building toward Phase 2 field testing.
We start read-only: the tool reads the agency's existing records; it does not write back into their system at first.
The AI runs on a commodity large-language model via API, with retrieval strictly scoped to one client at a time.
The tool is decision support with a human sign-off — not an autonomous medical device.
Partner agency = [TBD] (placeholder — this must become a real name before submission; the TRL 3+ gate depends on it).



1. What it is, in one paragraph

When a home-care client's regular aide is out and a substitute covers, the substitute walks in blind. Warm Handoff reads that one client's own scattered records and produces a one-screen, plain-language brief for the incoming worker — recent changes and safety cautions first, routines and preferences below. Every line links to the source record it came from. Anything the records don't clearly support is shown as "not documented" instead of guessed. A supervisor confirms before it reaches the worker, and the worker can flag anything wrong from the field.

What it is NOT (say this too — it protects you from scope creep and from the "medical device" trap):


Not a clinical diagnosis or treatment tool.
Not a monitoring/surveillance tool aimed at the aide.
Not a replacement for the care plan, the supervisor, or the worker's judgment.
Not a chatbot the worker "asks questions" of (that invites hallucination). It produces one reviewed brief.



2. Users and the core job

UserWhat they need from itSubstitute / covering worker (primary)"In 60 seconds, tell me who this client is, what could hurt them, and what changed — and only tell me things I can trust."Supervisor / scheduler"Let me confirm the brief quickly and stop fielding panicked phone calls from subs."Agency operations / owner"Fewer bad first visits, less re-work, workers who don't quit, and a cost I can defend at Medicaid rates."Client & family (indirect)Safer, calmer visits from someone who isn't a total stranger to their needs.

The core job: turn fragmented, inconsistent notes written by different people over time into one trustworthy, short, safe brief at the exact moment of a coverage visit.


3. Phase 1 scope (the MVP)

Keep it small and real. The rubric rewards a working core, not a wish list.

In scope for the prototype:


Ingest one client's recent visit notes + care plan + standing alerts (read-only).
Extract atomic facts, each tagged to its source.
Detect and surface recent changes.
Draft → verify → safety-check the brief.
Pull hard facts (meds, allergies, compliance status) by rule, not by generation.
Render a one-screen brief with visible citations and "not documented" labels.
Supervisor confirm step + field "flag as wrong" button.


Explicitly out of scope for Phase 1 (name these so judges see discipline):


Writing data back into the agency system.
Real-time sensors / ambient monitoring in the home.
Predicting falls or hospitalizations (that's a different, higher-regulation product).
Multi-language generation beyond your first target language (plan for it; don't build it yet).
A free-form Q&A chatbot.



4. The end-to-end workflow


Trigger. Scheduler assigns a substitute to a client (or a regular aide calls out). The system knows a coverage visit is about to happen.
Gather. System pulls only that client's records.
Build. The AI pipeline (Section 6) drafts the brief, verifies each line, and runs the safety check.
Confirm. Supervisor sees the draft with citations and any "low-confidence / not documented" flags. They approve or edit in under a minute. (Two-key safety: AI drafts, human releases.)
Deliver. Worker opens a one-screen brief on their phone before or at the door. Risks and changes on top.
Correct. Worker taps "this was wrong / this is outdated" on any line. That feedback is logged and routed to the supervisor, and feeds our accuracy tracking.
Learn. Corrections improve both the specific client record and our evaluation data over time.



5. Data plan

Inputs (all already existing in the agency):


Visit / shift notes (mostly free text — this is the messy gold).
Care plan fields (structured-ish).
Standing alerts / flags (allergies, fall risk, behaviors).
Medication list.
Schedule + worker assignment + EVV status.


Scoping and privacy (this is also a safety control):


Retrieval is locked to one client at a time — the model can never pull another client's data into a brief.
Minimum-necessary: only fields needed for a safe visit.
Client/family data-control and consent honored per the agency's existing agreements.
Security-by-design narrative (encryption in transit/at rest, access controls, audit logs). Phase 1 does not require formal SOC 2 / HITRUST — but you must describe the architecture.


The dirty-data reality (address it head-on):


Home-care notes are thin, inconsistent, and sometimes contradictory.
Our answer is abstain-by-default: when records are silent or conflicting, the brief says so instead of inventing.
Side benefit: because better notes visibly produce better briefs, the tool gently rewards good documentation — a real workforce win to mention.



6. AI / technical architecture

The design test a judge runs is the ablation test: remove the AI — what's left? Here, without the AI you're back to a substitute reading 30 raw notes at the door (today's failure). That's what makes the AI load-bearing. But we use plain rules wherever plain rules are safer — that discipline earns points too.

Pipeline, step by step:


Scoped retrieval. Pull only this client's records. No cross-client access.
Fact extraction with attribution. The model breaks records into small atomic facts (e.g., "uses walker since ~last week," "dislikes morning showers"). Each fact carries: source ID, date, and author. A fact with no clean source is dropped, not smoothed over.
Change detection (temporal diff). Compare recent notes to the client's established baseline and surface what's different (mobility change, new evening confusion, family stopped visiting). Changes and risks float to the top; stable routine sinks to the bottom. This is the part humans miss and old software can't do. (Note: this is the honest home for the "causal" instinct — it's a change diff, not causal-discovery machinery, which would be overkill and read as AI-washing.)
Drafter → Verifier → Safety Critic (right-sized "debate").

Drafter writes the brief.
Verifier re-reads each line against its cited source and deletes anything unsupported, stale, or contradicted by a newer note.
Safety Critic does one job: hunt for high-harm items (fall risk, allergies, wandering/elopement, choking/swallowing, meds) and refuse any safety claim without a citation.
Keep it to these 2–3 roles. A sprawling multi-agent debate would be slow, costly, and theatrical — and right-sizing signals engineering maturity.



Deterministic firewall for hard facts. Medications, allergies, EVV status, certification checks are pulled by rules, not generated by the model. The most dangerous facts never depend on model fluency.
Output assembly. One screen: risks + changes first, then routine/preferences, every line cited, gaps labeled "not documented." Sized for a basic phone, no broadband assumption, plain language.


Model choices:


A general commodity LLM for extraction/drafting/verification is fine for Phase 1; you don't need a custom-trained model.
Log prompts, outputs, and citations for evaluation and auditing.
Have a fallback: if the model is unavailable or low-confidence, show the raw structured facts + care plan rather than nothing.



7. Honesty & safety engineering

Reframe the goal from "eliminate hallucinations" (impossible, and a scoring red flag) to "make unsupported claims structurally hard, and catch the ones that slip."


Citation-or-silence. No source → the statement does not appear.
Abstain by default. Missing/thin info shows as "not documented / ask the family," so the worker knows what they don't know.
Verification pass. The drafter→verifier step is a real, useful chain-of-verification: re-check each line against its source, drop the unsupported.
Grounding to real IDs, realistically. Cite FHIR resource IDs where the agency exposes FHIR; cite the agency system's note/field IDs where it doesn't (many home-care systems aren't full FHIR). Don't overclaim universal FHIR — judges catch that.
Deterministic firewall (Section 6, step 5).
Human-in-the-loop. Supervisor releases; worker corrects.
Measured, not promised. Report a supported-claim rate and an error rate from testing. Publishing real numbers clears the "no fabricated/unverifiable claims" gate and turns honesty into a scoring asset.



8. Measurement & evaluation plan

You don't need results in Phase 1 — you need a credible plan to produce them. Two families of metrics:

A. Product/outcome metrics (before vs. after):

MetricWhy it matters (Track 2)Time to orient on a coverage visitWorker burden, job qualityFirst-visit missed-task rateCare quality, safetyFirst-visit incidents / complaintsSafety, client wellbeingSupervisor phone-calls / interruptions per coverage visitWorkforce efficiencyWorker confidence score (short survey)Job quality → retentionCoverage-visit acceptance / no-show rateEffective capacity addedTurnover (longer horizon)The headline Track 2 outcome

B. AI-quality metrics (your honesty evidence):

MetricDefinitionSupported-claim rate% of brief lines correctly tied to a real sourceError rate% of lines unsupported, wrong, or stale that slipped throughSafety-item recall% of true safety facts the brief surfacedAbstention correctnesswhen it said "not documented," was that right?Field-correction ratehow often workers flag a line as wrong

How you'll measure: build a small evaluation set — real (de-identified) client records paired with a human-written "gold" brief and a checklist of must-catch safety items. Run the pipeline against it, score automatically + with expert review. This is also your TRL 3+ evidence.


9. Integration & interoperability


Start read-only against one or two named agency-management / EVV systems (design partners).
Ingest via whatever the partner offers: API, FHIR (where present), or an export.
Realistic interoperability statement: FHIR resource citations where the system exposes FHIR; note/field IDs otherwise. Say this plainly.
Later phases: optional write-back (e.g., logging the confirmed brief), more systems, more clients.
Design goal: an agency should be able to turn this on without a heroic IT project — that's what killed past tools.



10. Risks & mitigations

RiskMitigationNotes too sparse to briefAbstain-by-default; show structured facts + care plan; the tool nudges better notesWorker distrust / "it's watching me"Frame and build it as helping the worker, never scoring them; no aide-performance metrics in the productWrong/stale fact causes harmVerifier + safety critic + deterministic firewall + human sign-off + field correctionFDA medical-device classificationPosition as decision-support to a human decision-maker; check FDA/DICE guidance; avoid predictive/diagnostic claims in Phase 1HIPAA / privacy exposureClient-scoped retrieval, minimum-necessary, encryption, access controls, audit logs, security-by-design narrativeCost can't survive Medicaid ratesTiny per-brief compute cost measured against avoided incidents, re-work, and turnoverIntegration frictionRead-only start, 1–2 named partners, no deep custom hookups required"Pilot-ware" that never shipsTRL 3+ prototype + named partner + concrete measurement plan


11. Timeline & milestones

Phase 1 — Design (now → July 31, 2026 submission)


Lock partner agency + de-identified sample records.
Build working prototype of the AI core (extraction → change detection → drafter/verifier/safety critic → cited one-screen brief).
Build the evaluation set + score it (this is TRL 3+ proof).
Run user research with direct care workers + supervisors (feeds top-weighted pillar).
Write the 15-page narrative + ≤250-word abstract + appendices.
Milestone: submit by July 31, 2026, 5:00 p.m. ET to CaregiverAI@acl.hhs.gov.


Phase 2 — Implementation & Testing (~1 year, Phase 1 winners only)


Deploy read-only with the partner agency.
Collect baseline-vs-post metrics on real coverage visits.
Track safety incidents honestly + iterate.
Report early cost-per-brief actuals and worker feedback.


Phase 3 — Scaling


Multi-agency / multi-system replication.
Durable outcome + turnover data.
Unit economics at volume; partner/payer commitments.
Proof the aging/disability network can adopt it without heroics.



12. Team & roles needed


Product / caregiving domain lead — owns user research and the "does this actually help a worker" judgment.
ML / NLP engineer — builds retrieval, extraction, verification, evaluation harness.
Backend / integration engineer — ingestion, security, agency-system hookups.
Design / UX — the one-screen brief, the 60-second-at-2-a.m. experience.
Clinical / safety advisor — defines the must-catch safety items; reviews harm cases.
Agency partner champion — real users, real records, real deployment path.
PI / grant lead — narrative, compliance, eligibility, submission.


Short bios with affiliation and contribution are required in the narrative.


13. Rough resourcing (Phase 1 context)

Phase 1 awards up to ~$100K base (+ up to ~$50K meritorious) per track. Frame the budget around: prototype build, evaluation-set creation, user research, and security architecture — not a big infrastructure spend. Emphasize that per-brief inference cost is low, which is central to the affordability principle.


14. Rubric alignment (quick map)

Rubric pillar (Phase 1 weight)Where this plan earns itA — Problem Fit & Caregiver-Centeredness (20%)Sections 1–3, user researchB — Effectiveness & Outcomes (15%)Section 8 measurement planC — Experience & Accessibility (12%)60-second one-screen brief, low-end phoneD — Cost / Economics (10%)Low per-brief cost vs. turnover/incidentsE — Trust, Safety & Responsible AI (18%)Section 7, deterministic firewall, HITL, 7 principlesF — Scalability & Ecosystem Fit (10%)Read-only, few-partner, no-heroics integrationG — Innovation & Differentiation (15%)Precise, defensible novelty; load-bearing AIAI-leverage multiplier (×0.6–×1.3)Ablation test survives; rules used where safer


15. Open decisions (need your input)


Partner agency — who? This unblocks records, TRL proof, and the deployment story.
First target software system — which agency-management/EVV platform do you integrate with first?
First language — English only for Phase 1, or a second language for your population?
Meritorious focus area — do you want to claim one (e.g., direct-care-worker focus, responsible AI)?
Safety item list — who is the clinical advisor who signs off on the must-catch list?



Next steps I can take: draft the full Section 1 (Understanding of Need & Solution Design) narrative, build the evaluation-set spec (what a "gold brief" looks like + the safety checklist), or write the user-research plan (who to interview and what to ask) so your Pillar A evidence is real, not assumed.