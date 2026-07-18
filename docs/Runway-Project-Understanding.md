---
title: Runway — Project Understanding
subtitle: What it is, how it works, and why it fits the ACL Caregiver AI Prize Challenge
date: July 2026
contact: github.com/manjula25/Runaway · Track 1
---

# Runway — Project Understanding

A plain-language companion to the technical build spec (`SPEC.md`). This document explains **what Runway is, how it works, and why it wins** — for a reader meeting the project for the first time.

---

## 1. The problem, as families actually live it

Progressive conditions — Alzheimer's and related dementias, Parkinson's, ALS — unfold on a slow, roughly knowable arc. But the systems a family must use to keep someone home run on long, mostly invisible lead times, and the two clocks are out of sync:

- A Medicaid home-care waiver with a **months-to-years waitlist**, discovered only at the crisis.
- A power of attorney that can **only be signed while the person still has capacity** — discovered after capacity is gone.
- A hospital bed or transfer lift with an **ordering lead time**, needed the day of an unsafe-transfer injury.
- Respite grants with **annual funding windows** that quietly close.

Each missed lead time is an avoidable crisis, and each crisis pushes a person closer to premature institutional placement — exactly the outcome ACL's mission works against. The person doing the scrambling is the **family caregiver**, usually with no training in benefits law or procurement timelines.

---

## 2. What Runway does

A caregiver describes their situation in plain words. Runway returns the **few things worth starting now** so benefits, legal documents, equipment, and services are ready **before** the condition needs them — instead of assembled in a panic. Every item says *why now*, links to a dated source, and names a real human to call for the consequential steps.

It is **not** a clinical predictor, a surveillance tool, or an eligibility screener. Its novelty is the **temporal choreography of non-clinical logistics** — lining up the paperwork against the disease's timeline, which no existing tool does.

---

## 3. The one idea

> **If the wait is longer than the time you've got, start now.**

Think of ordering winter boots. Snow usually comes in about 2 months; the boots take 3 months to ship. Three is bigger than two — so if you wait, you're in snow in socks. **Order now.** Runway does exactly this, for every benefit, document, and piece of equipment a family will need.

---

## 4. How it works, in plain terms

Runway is a smart benefits counselor holding a very strict rulebook. Two facts feed every decision:

- **When will help be needed?** — from an *illness-timeline library* (e.g. "at this stage, a paid aide is usually needed within about a year").
- **How long does it take to get?** — from a *programs library* (e.g. "this waiver runs an 8–10 month waitlist").

The counselor compares the two and surfaces what to start now. Crucially, the AI is load-bearing **only at the two doors**, and fenced out of the middle:

| Step | Who does it | Could plain code do it? |
|---|---|---|
| Understand a messy, half-finished human story | **The AI** | No — never |
| Do the timing math and apply the rules | Plain code | Yes — and it should |
| Explain the plan in kind, plain language | **The AI** | No — never |

Removing the AI leaves a rulebook nobody can talk to that answers in legalese — so the AI is genuinely essential (the "ablation test"). But it is deliberately kept away from the numbers, because an AI that invents a Medicaid income limit is dangerous. *Sophistication includes knowing when not to use an LLM.*

---

## 5. Why it won't make things up

This is the heart of the design, and it matters most for a vulnerable population:

> **No number, date, dollar, or deadline reaches a caregiver unless a dated, cited source supports it. If we can't cite it, we don't show it.**

- Every action ties to real sources; the AI's explanation is **checked against those sources** before it ships — it can't smuggle in a fact.
- When a figure genuinely can't be sourced, the item degrades honestly to *"verify with the program"* — never a fabricated number.
- When something is out of scope or uncertain, Runway **routes to a named human** rather than guessing. Crisis signals jump straight to 911 / 988.

The research proved this out: 11 waitlist figures had no citable source, so they render as *"verify"* instead of invented numbers — the safety design validating itself.

---

## 6. A day in the life

Maria cares for her father, who has moderate Parkinson's, in a rural county. After a short intake, Runway surfaces **three timed moves she didn't know to make**:

1. **Start the Medicaid in-home aide waiver now** — aide hours are usually needed within about a year, and the waiver takes months. *(Talk to: your Area Agency on Aging.)*
2. **Set up a durable power of attorney now** — it can only be signed while he still makes his own decisions, and that window doesn't reopen. *(Talk to: Legal Services.)*
3. **Reserve respite funding before the yearly window closes** — so a break is there when she needs one. *(Talk to: 211.)*

Each shows *why now*, cites its source, and names a human. None of it is a clinical prediction. All of it is the choreography that decides whether Maria's father stays home or is placed in a crisis eighteen months from now.

---

## 7. Why it fits the ACL challenge

| ACL priority | How Runway meets it |
|---|---|
| The **caregiver** is the user | Runway reduces the caregiver's research and logistics load; it never surveils the care recipient. |
| **Trust & safety** (a disqualifying gate) | Grounding-by-construction, human escalation, crisis path, and a reproducible refusal of a fake instruction. |
| **AI is load-bearing**, not decorative | The AI does the two things only AI can — understand messy input, explain in plain language — with deterministic guardrails around it. |
| **Innovation** | A genuinely new mechanism: anticipatory timing of non-clinical logistics, not another reminder or screening app. |
| **Fits the ecosystem** | Routes families *into* the existing aging network (AAAs, ADRCs, 211) earlier, rather than around it. |

---

## 8. Scope & status

- **This phase:** a complete build spec (design), not yet running software.
- **Scope:** two conditions (ADRD + Parkinson's), two states — California (deep) and Montana (rural contrast).
- **Done:** all design decisions resolved, an interactive UI mockup, and cited data for both knowledge libraries.

## 9. Go deeper

- **Technical build spec:** `docs/SPEC.md`
- **Full concept & plan:** `Runway_Detailed_Plan.md`
- **Interactive UI mockup:** https://claude.ai/code/artifact/57127fe2-93a0-4948-9f14-b71d88d78037
- **Decision record:** the Wayfinder map and tickets on `manjula25/Runaway`
