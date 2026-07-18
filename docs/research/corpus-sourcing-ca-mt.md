# Program-Rules Corpus — Sourcing for CA (deep) and MT (rural contrast)

Ticket: manjula25/Runaway #31. Schema locked in #28. Condition-agnostic entries a family
caregiver must line up in advance, across four domains (benefit / legal / equipment / respite)
per state.

- `checked_date` for every entry: **2026-07-18**.
- Every numeric figure carries a source in `sources[]`. Where a real figure could not be found,
  the value is `null` and the gap is listed in **Confidence & gaps**.
- `lead_time` is expressed as a range; `null` low/high flags where no authoritative wait-duration
  is published (this is the norm for HCBS waitlists — states publish a *count*, not a *duration*).

Entry counts: **CA = 9** (benefit 3, legal 2, equipment 2, respite 2);
**MT = 8** (benefit 2, legal 2, equipment 2, respite 2). Total **17**.

---

## CALIFORNIA

### CA — benefit (Medicaid HCBS / personal-care funding)

```yaml
- id: CORP-CA-IHSS-001
  domain: benefit
  pathway: "In-Home Supportive Services (IHSS)"
  state: CA
  county: null
  summary: "Medi-Cal state-plan personal care/aide hours; an ENTITLEMENT — no waitlist, unlike the waivers."
  eligibility:
    - { name: monthly_income_limit_individual, op: "<=", value: 1836, unit: USD_per_month }   # A&D FPL, eff 4/1/2026 (~138% FPL); above this = Share of Cost, not automatic denial
    - { name: asset_limit_individual, op: "<=", value: 130000, unit: USD }                     # reinstated 1/1/2026 for ABD Medi-Cal
    - { name: enrolled_in_medi_cal, op: "meets", value: "required", unit: status }
    - { name: functional_need, op: "meets", value: "unable to safely perform ADLs at home; risk of out-of-home placement", unit: assessment }
  rule_text: "Aged 65+, blind, or disabled California residents on Medi-Cal who cannot safely perform activities of daily living at home. Need is scored via a functional-ranking assessment (1=independent to 6=greatest need). IHSS is a Medi-Cal entitlement: qualified applicants are not put on a waitlist."
  lead_time: { low: null, high: null, unit: days, kind: processing }   # no waitlist (entitlement); statutory intake/assessment turnaround not sourced here — see gaps
  handoff: { role: benefits_counselor, note: "Apply through the county IHSS/social-services office; a county social worker completes an in-home needs assessment." }
  sources:
    - { role: eligibility_rule, title: "Medi-Cal In-Home Supportive Services (IHSS) Program — income $1,836/mo (eff 4/1/26), functional 1–6 ranking, Medi-Cal required", url: "https://www.medicaidplanningassistance.org/medi-cal-in-home-supportive-services/", published_date: 2026-04-01 }
    - { role: eligibility_rule, title: "CDSS — In-Home Supportive Services (IHSS) Program (official program page)", url: "https://www.cdss.ca.gov/in-home-supportive-services", published_date: 2025-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active

- id: CORP-CA-HCBA-002
  domain: benefit
  pathway: "Home & Community-Based Alternatives (HCBA) Waiver"
  state: CA
  county: null
  summary: "1915(c) waiver for people at nursing-facility level of care; funds care management + services above state plan. WAITLISTED since 7/12/2023."
  eligibility:
    - { name: level_of_care, op: "meets", value: "Nursing Facility (NF), sub-acute, or pediatric sub-acute level of care", unit: assessment }
    - { name: monthly_income_limit_individual, op: "<=", value: 1836, unit: USD_per_month }   # A&D FPL methodology, eff 4/1/2026
    - { name: asset_limit_individual, op: "<=", value: 130000, unit: USD }                     # reinstated 1/1/2026
    - { name: full_scope_medi_cal, op: "meets", value: "required", unit: status }
  rule_text: "Must meet an institutional (nursing-facility or higher) level of care but choose to remain at home. Since 7/12/2023 new applicants are placed on a waitlist; reserve-capacity priority goes to children under 21 and people transitioning out of a facility. As of Oct 2025 DHCS reported ~9,692 enrolled and ~5,975 on the waitlist; approved capacity is scheduled to rise (12,574 in 2025, 14,374 in 2026, 16,174 in 2027)."
  lead_time: { low: null, high: null, unit: months, kind: waitlist }   # ~5,975 waitlisted (Oct 2025); DHCS publishes a COUNT, not an average wait DURATION
  handoff: { role: benefits_counselor, note: "Apply via a DHCS-contracted HCBA Waiver Agency; care team completes the LOC assessment and care plan." }
  sources:
    - { role: lead_time, title: "DHCS — HCBA Waiver Current Enrollment Dashboard (monthly; ~9,692 enrolled / ~5,975 waitlisted as of Oct 2025; capacity expansion schedule)", url: "https://www.dhcs.ca.gov/services/ltc/Pages/HCBA-Waiver-Current-Enrollment-Dashboard.aspx", published_date: 2025-10-01 }
    - { role: eligibility_rule, title: "MedicaidPlanningAssistance — California HCBA Waiver (LOC options, A&D FPL income, 2–5 mo to start a care plan/transition)", url: "https://www.medicaidplanningassistance.org/medi-cal-home-community-based-alternatives/", published_date: 2026-01-01 }
    - { role: eligibility_rule, title: "Disability Rights California — The HCB Alternatives Waiver", url: "https://www.disabilityrightsca.org/publications/the-home-and-community-based-alternatives-hcb-alternatives-waiver", published_date: 2024-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active

- id: CORP-CA-ALW-003
  domain: benefit
  pathway: "Assisted Living Waiver (ALW)"
  state: CA
  county: null
  summary: "1915(c) waiver funding assisted-living/RCFE or public-housing care in 15 counties. LARGE waitlist."
  eligibility:
    - { name: level_of_care, op: "meets", value: "Nursing Facility level of care", unit: assessment }
    - { name: age, op: ">=", value: 21, unit: years }
    - { name: full_scope_medi_cal_no_soc, op: "meets", value: "required", unit: status }
    - { name: county_availability, op: "meets", value: "one of 15 participating counties", unit: geography }
  rule_text: "For Medi-Cal beneficiaries at nursing-facility level of care who choose a licensed assisted-living setting (RCFE) or subsidized housing instead. Available in 15 counties; current waiver term 3/1/2024–2/28/2029. As of Dec 2025 DHCS reported ~14,847 enrolled and ~18,365 on the waitlist against an approved max of ~18,762 slots. Slots are released to Care Coordination Agencies periodically."
  lead_time: { low: null, high: null, unit: months, kind: waitlist }   # ~18,365 waitlisted (Dec 2025); no average duration published
  handoff: { role: benefits_counselor, note: "Enroll through a DHCS-contracted Care Coordination Agency in a participating county." }
  sources:
    - { role: lead_time, title: "DHCS — ALW Year-to-Date Enrollment and Waitlist (~14,847 enrolled / ~18,365 waitlisted, Dec 2025; max ~18,762 slots)", url: "https://www.dhcs.ca.gov/wp-content/uploads/2026/04/ALW-Enrollment-and-Waitlist.pdf", published_date: 2026-04-01 }
    - { role: eligibility_rule, title: "DHCS — Assisted Living Waiver (15 counties; waiver term 3/1/2024–2/28/2029; waitlist)", url: "https://www.dhcs.ca.gov/services/ltc/Pages/AssistedLivingWaiver.aspx", published_date: 2025-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active
```

### CA — legal (POA / advance directive)

```yaml
- id: CORP-CA-AHCD-004
  domain: legal
  pathway: "Advance Health Care Directive (AHCD) + health-care POA"
  state: CA
  county: null
  summary: "Names a health-care agent + records treatment wishes. Sign before a notary OR 2 qualified witnesses."
  eligibility:
    - { name: capacity, op: "meets", value: "adult with capacity to make health-care decisions", unit: status }
    - { name: execution_method, op: "meets", value: "acknowledged before a notary public OR signed by 2 qualified adult witnesses (choose one)", unit: formality }
    - { name: disinterested_witness, op: "meets", value: "if using witnesses, >=1 must be unrelated and not an estate beneficiary; agent/health-provider/care-facility staff cannot witness", unit: formality }
  rule_text: "Under Probate Code §4701 the statutory AHCD is valid if either acknowledged before a notary public or signed by two adult witnesses; at least one witness must be disinterested. A patient in a skilled-nursing facility additionally needs a patient advocate/ombudsman to witness. No attorney and (aside from notary/witness fees) no filing cost is required."
  lead_time: { low: 1, high: 14, unit: days, kind: processing }   # self-executed; time is scheduling a notary/witnesses, not an agency queue
  handoff: { role: elder_law, note: "Free statutory form usable without a lawyer; elder-law attorney optional for complex wishes. Register optionally via provider/registry." }
  sources:
    - { role: eligibility_rule, title: "California Probate Code §4701 — statutory AHCD form; notary OR 2 witnesses; disinterested-witness & SNF rules (2025 Code)", url: "https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?sectionNum=4701.&lawCode=PROB", published_date: 2025-01-01 }
    - { role: eligibility_rule, title: "Nolo — Do I Need My California Advance Directive Witnessed or Notarized?", url: "https://www.nolo.com/legal-encyclopedia/finalizing-advance-directive-health-care-california.html", published_date: 2024-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active

- id: CORP-CA-DPOA-005
  domain: legal
  pathway: "Durable Power of Attorney for Finances (DPOA)"
  state: CA
  county: null
  summary: "Authorizes an agent to handle finances; durable = survives incapacity. Notary OR 2 witnesses; notary needed for real property."
  eligibility:
    - { name: capacity, op: "meets", value: "natural person with capacity to contract", unit: status }
    - { name: execution_method, op: "meets", value: "acknowledged before a notary public OR signed by 2 adult witnesses (agent may not witness)", unit: formality }
    - { name: durability_language, op: "meets", value: "must state it survives the principal's incapacity", unit: formality }
  rule_text: "Under Probate Code §4121 a POA is legally sufficient if dated, signed by (or for) the principal, and either notarized or signed by two adult witnesses meeting §4122 (the attorney-in-fact cannot be a witness). A DPOA affecting real property should be notarized so it can be recorded. Capacity required is the capacity to contract."
  lead_time: { low: 1, high: 14, unit: days, kind: processing }   # self-executed; time is scheduling notary/witnesses
  handoff: { role: elder_law, note: "Statutory Form Power of Attorney (Prob. Code §4401) usable without counsel; elder-law attorney advised for gifting/trust/complex estates." }
  sources:
    - { role: eligibility_rule, title: "California Probate Code §4121 & §4122 — execution (notary OR 2 witnesses; agent cannot witness); capacity to contract (2025 Code)", url: "https://law.justia.com/codes/california/code-prob/division-4-5/part-2/chapter-2/section-4121/", published_date: 2025-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active
```

### CA — equipment (home modifications + DME)

```yaml
- id: CORP-CA-DME-006
  domain: equipment
  pathway: "DME — hospital bed & patient lift (Medi-Cal state plan / Medicare)"
  state: CA
  county: null
  summary: "Hospital beds and floor/ceiling patient lifts covered as DME with prior authorization; capped-rental under Medicare."
  eligibility:
    - { name: medical_necessity, op: "meets", value: "physician order + prior authorization (TAR for Medi-Cal; PA for Medicare)", unit: authorization }
    - { name: coverage_scope, op: "meets", value: "hospital bed & patient lift = covered; STAIR lifts and anything requiring permanent home installation = NOT covered by Medicare", unit: coverage }
  rule_text: "Hospital beds and patient (transfer) lifts are covered DME under Medi-Cal (Treatment Authorization Request) and Medicare (prior authorization; capped-rental up to 13 months then owned). Medicare will not cover items needing permanent installation (e.g., stair lifts, ramps). Standard Medicare DMEPOS prior-authorization decisions run ~10 business days (expedited available)."
  lead_time: { low: 1, high: 2, unit: weeks, kind: processing }   # ~10 business-day standard PA decision (CMS); delivery-to-home adds unquantified time (see gaps)
  handoff: { role: benefits_counselor, note: "Ordered by the treating physician through an enrolled DME supplier; supplier handles the TAR/PA." }
  sources:
    - { role: lead_time, title: "CMS — Prior Authorization Process for Certain DMEPOS (standard ~10 business-day decision; expedited available)", url: "https://www.cms.gov/data-research/monitoring-programs/medicare-fee-service-compliance-programs/prior-authorization-and-pre-claim-review-initiatives/prior-authorization-process-certain-durable-medical-equipment-prosthetics-orthotics-and-supplies", published_date: 2025-01-01 }
    - { role: eligibility_rule, title: "MedicareResources — DME coverage (hospital bed & patient lift covered; capped rental; stair lifts/ramps excluded)", url: "https://www.medicareresources.org/faqs/does-medicare-cover-durable-medical-equipment-dme/", published_date: 2025-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active

- id: CORP-CA-HOMEMOD-007
  domain: equipment
  pathway: "Home / environmental modifications (ramp, grab bars) via HCBA Waiver"
  state: CA
  county: null
  summary: "Wheelchair ramps, grab bars, bathroom/accessibility modifications funded through the HCBA Waiver (not Medicare)."
  eligibility:
    - { name: waiver_enrollment, op: "meets", value: "enrolled in HCBA Waiver (see CORP-CA-HCBA-002) — waitlisted", unit: status }
    - { name: assessed_need, op: "meets", value: "modification in the person-centered care plan as medically necessary for safe community living", unit: assessment }
  rule_text: "The HCBA Waiver covers environmental/home modifications — wheelchair ramps, grab bars, accessible bathrooms, and lifts — above the Medi-Cal state plan. Because Medicare excludes ramps and permanent installs, the waiver (or CalAIM Community Supports / local grant programs) is the main funding path. Access is gated by HCBA waiver enrollment, which is currently waitlisted."
  lead_time: { low: null, high: null, unit: weeks, kind: install }   # depends on waiver enrollment (waitlisted) + contractor scheduling; no authoritative install-duration published
  handoff: { role: benefits_counselor, note: "Requested through the HCBA care team; also ask the AAA/ADRC about CalAIM Community Supports and local home-repair/ramp programs while waitlisted." }
  sources:
    - { role: eligibility_rule, title: "DHCS — Home and Community-Based Alternatives Waiver (covers environmental modifications: ramps, grab bars, accessible bathrooms, lifts)", url: "https://www.dhcs.ca.gov/services/ltc/Pages/Home-and-Community-Based-(HCB)-Alternatives-Waiver.aspx", published_date: 2025-01-01 }
    - { role: eligibility_rule, title: "MedicaidLongTermCare — Medicaid coverage of home modifications (waiver-funded; ramps/grab bars)", url: "https://www.medicaidlongtermcare.org/benefits/medicaid-coverage-home-modifications/", published_date: 2025-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active
```

### CA — respite

```yaml
- id: CORP-CA-CRC-008
  domain: respite
  pathway: "Caregiver Resource Center (CRC) respite vouchers"
  state: CA
  county: null
  summary: "11 regional CRCs (CDA-funded) give respite vouchers; Track 1 (cognitive impairment) has NO income test."
  eligibility:
    - { name: track1_condition, op: "meets", value: "caring for an adult with a cognitive impairment/brain condition (no income test)", unit: eligibility }
    - { name: track2_age, op: ">=", value: 60, unit: years }   # Title III-E age-based track: care recipient 60+ (or grandparent caregiver)
    - { name: statewide_coverage, op: "meets", value: "one of 11 CRC catchment regions (statewide)", unit: geography }
  rule_text: "California's 11 Caregiver Resource Centers, funded by the CA Dept of Aging (partly via OAA Title III-E), provide respite vouchers for brief substitute care (in-home, adult day, short-term/weekend). Track 1 serves caregivers of adults with cognitive impairment with no income test; Track 2 aligns with Title III-E (care recipient 60+, or grandparent/relative caregiver). CRC respite fills gaps IHSS does not cover; it does not replace IHSS hours."
  lead_time: { low: null, high: null, unit: weeks, kind: waitlist }   # funds are annual and capped; no published statewide wait duration — flag variability
  handoff: { role: AAA, note: "Contact the regional CRC (caregivercalifornia.org) or the AAA/ADRC; enrollment typically quick but voucher dollars are limited and can be exhausted within the funding year." }
  sources:
    - { role: eligibility_rule, title: "California Caregiver Resource Centers — about/eligibility (11 CRCs, CDA-funded, respite for adult with disabling condition)", url: "https://www.caregivercalifornia.org/about-us/", published_date: 2025-01-01 }
    - { role: eligibility_rule, title: "CA Dept of Aging — Family Caregiver Support Program (Title III-E) program description", url: "https://aging.ca.gov/download.ashx?lE0rcNUV0zboNU1ZRAHGxw=%3D", published_date: 2025-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active

- id: CORP-CA-IIIE-009
  domain: respite
  pathway: "OAA Title III-E respite via Area Agency on Aging (NFCSP)"
  state: CA
  county: null
  summary: "Federal National Family Caregiver Support Program respite through AAAs; no income test but priority to greatest social/economic need."
  eligibility:
    - { name: care_recipient_age, op: ">=", value: 60, unit: years }
    - { name: alt_dementia, op: "meets", value: "OR caring for any-age person with Alzheimer's/related dementia", unit: eligibility }
    - { name: income_test, op: "meets", value: "none (priority to greatest social & economic need)", unit: eligibility }
  rule_text: "Title III-E of the Older Americans Act funds respite, counseling, training, and supplemental services through Area Agencies on Aging. Family caregivers of adults 60+ (or of any-age individuals with dementia), and grandparent/relative caregivers of children, qualify; there is no income test. Funds flow on the federal fiscal year (Oct 1–Sep 30) and are capped, so local availability varies. Title III-E was ~$209M nationally in FY2026."
  lead_time: { low: null, high: null, unit: weeks, kind: waitlist }   # annual capped funding (FY starts Oct 1); no statewide wait duration published
  handoff: { role: eldercare_locator, note: "Find the local AAA via Eldercare Locator (1-800-677-1116) or 211; ask about current Title III-E respite availability for the funding year." }
  sources:
    - { role: eligibility_rule, title: "ACL — Lifespan Respite Care Program / OAA Title III-E National Family Caregiver Support Program (eligibility, funding)", url: "https://acl.gov/programs/support-caregivers/lifespan-respite-care-program", published_date: 2025-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active
```

---

## MONTANA

> Rural-contrast note: Montana uses a strikingly low financial standard — its HCBS programs cap
> monthly income at **$994 (100% of the 2026 SSI Federal Benefit Rate)**, NOT the 300%-of-FBR
> special-income level most states use. This is corroborated by two secondary sources for both the
> Big Sky Waiver and CFCS/PCS; confirm against DPHHS before relying on it (see gaps).

### MT — benefit (Medicaid HCBS / personal-care funding)

```yaml
- id: CORP-MT-CFCS-001
  domain: benefit
  pathway: "Community First Choice Services / Personal Care Services (CFCS/PCS)"
  state: MT
  county: null
  summary: "Medicaid state-plan personal care/aide hours; an ENTITLEMENT — no waitlist. (Formerly CFC/PAS.)"
  eligibility:
    - { name: monthly_income_limit_individual, op: "<=", value: 994, unit: USD_per_month }   # 100% FBR (2026); see rural-contrast note
    - { name: asset_limit_individual, op: "<=", value: 2000, unit: USD }
    - { name: level_of_care, op: "meets", value: "nursing-facility level of care (CFCS)", unit: assessment }
    - { name: residency, op: "meets", value: "Montana resident on Medicaid", unit: status }
  rule_text: "Montana DPHHS Senior & Long Term Care administers CFCS/PCS, providing in-home personal care (bathing, dressing, toileting, ambulation, meal prep). CFCS and PCS are ENTITLEMENTS — participant slots are not capped, so there is NO waitlist. Big family-hiring latitude via self-direction. Income limit is $994/mo (100% FBR, 2026); assets $2,000 (single)."
  lead_time: { low: null, high: null, unit: days, kind: processing }   # no waitlist (entitlement); intake/assessment turnaround not sourced here
  handoff: { role: benefits_counselor, note: "Call Montana SLTC (406-444-4077); assessment via a case-management/provider agency such as Mountain-Pacific." }
  sources:
    - { role: eligibility_rule, title: "MedicaidPlanningAssistance — Montana CFCS & PCS (entitlement, no waitlist; income $994/mo=100% FBR 2026; assets $2,000)", url: "https://www.medicaidplanningassistance.org/montana-community-first-choice/", published_date: 2026-01-01 }
    - { role: eligibility_rule, title: "Montana DPHHS — Community First Choice Services and Personal Care Services (program page)", url: "https://dphhs.mt.gov/SLTC/csb/CFCS-PCS", published_date: 2025-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active

- id: CORP-MT-BSW-002
  domain: benefit
  pathway: "Big Sky Waiver (BSW, 0148)"
  state: MT
  county: null
  summary: "1915(c) waiver for aged/physically-disabled at NF level of care; adds services beyond CFCS/PCS. WAITLISTED (no published duration)."
  eligibility:
    - { name: monthly_income_limit_individual, op: "<=", value: 994, unit: USD_per_month }   # 100% FBR (2026); see rural-contrast note
    - { name: asset_limit_individual, op: "<=", value: 2000, unit: USD }
    - { name: level_of_care, op: "meets", value: "minimum nursing-facility level of care", unit: assessment }
    - { name: unmet_need, op: "meets", value: "an unmet need resolvable only through BSW services", unit: assessment }
  rule_text: "The Big Sky Waiver (administered by DPHHS SLTC) serves aged, blind, or physically-disabled Montanans who meet nursing-facility level of care but want to stay at home. Covers personal assistance/homemaker, environmental adaptations, specialized medical equipment/supplies, private-duty nursing, adult day health, respite, and case management. BSW is NOT an entitlement — a waitlist currently exists, prioritized by relative need rather than date. Current 1915(c) waiver effective 7/1/2024; amendment posted for public review 12/16/2025."
  lead_time: { low: null, high: null, unit: months, kind: waitlist }   # waitlist confirmed by DPHHS; NO count or duration published — Montana rural data gap
  handoff: { role: benefits_counselor, note: "Referrals via Mountain-Pacific (800-219-7035 / 406-443-4020) or Montana SLTC (1-800-332-2272 / 1-888-706-1535)." }
  sources:
    - { role: eligibility_rule, title: "Montana DPHHS — Big Sky Waiver Program (NF level of care; waitlist; covered services; waiver eff 7/1/2024, amendment 12/16/2025)", url: "https://dphhs.mt.gov/sltc/csb/BSW/BigSkyWaiverProgram", published_date: 2025-12-16 }
    - { role: eligibility_rule, title: "MedicaidPlanningAssistance — Montana Big Sky Waiver (income $994/mo=100% FBR; assets $2,000; not an entitlement, waitlist)", url: "https://www.medicaidplanningassistance.org/montana-big-sky-waiver/", published_date: 2026-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active
```

### MT — legal (POA / advance directive)

```yaml
- id: CORP-MT-AD-003
  domain: legal
  pathway: "Montana Advance Directive (living will + health-care POA)"
  state: MT
  county: null
  summary: "Combined living will + health-care agent. Two witnesses OR notary; notarization NOT required for the living will."
  eligibility:
    - { name: capacity, op: "meets", value: "adult (18+) able to understand and make the directive", unit: status }
    - { name: living_will_execution, op: "meets", value: "signed with 2 witnesses observing; notarization not required", unit: formality }
    - { name: healthcare_poa_execution, op: "meets", value: "signed before 2 subscribing witnesses OR witnessed & certified by a notary", unit: formality }
  rule_text: "Montana's advance directive combines a living will (declaration) and a durable power of attorney for health care. The living will must be signed and witnessed by two witnesses (notarization not required). The health-care POA must be signed before at least two subscribing witnesses OR witnessed and certified by a notary. Signer must be 18+. Montana also runs a free End-of-Life Registry through the Dept of Justice."
  lead_time: { low: 1, high: 14, unit: days, kind: processing }   # self-executed; time is arranging witnesses/notary (plus optional registry filing)
  handoff: { role: elder_law, note: "Free CaringInfo/Montana forms usable without a lawyer; optionally file with the Montana DOJ End-of-Life Registry." }
  sources:
    - { role: eligibility_rule, title: "Montana DOJ — End-of-Life Registry and Advance Health Care Directives (living will vs. health-care POA; witnessing)", url: "https://dojmt.gov/office-of-consumer-protection/end-of-life-registry-and-advance-health-care-directives/", published_date: 2025-01-01 }
    - { role: eligibility_rule, title: "CaringInfo — Montana Advance Directive (2 witnesses, no notarization required for living will; 18+)", url: "https://www.caringinfo.org/wp-content/uploads/Montana.pdf", published_date: 2023-01-01 }
    - { role: eligibility_rule, title: "Montana Code Annotated Title 50, ch. 9 — Living Will / Rights of the Terminally Ill Act", url: "https://archive.legmt.gov/bills/mca/title_0500/chapter_0090/parts_index.html", published_date: 2023-10-01 }
  checked_date: 2026-07-18
  version: 1
  status: active

- id: CORP-MT-DPOA-004
  domain: legal
  pathway: "Durable Power of Attorney for Finances (Uniform POA Act)"
  state: MT
  county: null
  summary: "Financial agent authority; presumed durable. Signature presumed genuine if acknowledged before a notary (strongly recommended)."
  eligibility:
    - { name: capacity, op: "meets", value: "adult principal with capacity", unit: status }
    - { name: signature, op: "meets", value: "signed by the principal (or by another at the principal's direction in their conscious presence)", unit: formality }
    - { name: notarization, op: "meets", value: "not strictly required, but acknowledgment before a notary makes the signature presumptively genuine and is strongly recommended for third-party acceptance", unit: formality }
  rule_text: "Under Montana's Uniform Power of Attorney Act (MCA Title 72, ch. 31, part 3), a POA is signed by the principal (or at their direction). A signature acknowledged before a notary is presumed genuine (§72-31-305); a POA is presumed durable (§72-31-304). A statutory-form POA is provided at §72-31-353. Notarization is not absolutely mandatory but is strongly recommended so banks/third parties accept it."
  lead_time: { low: 1, high: 14, unit: days, kind: processing }   # self-executed; time is arranging notarization
  handoff: { role: elder_law, note: "Statutory form (MCA §72-31-353) usable without counsel; MontanaLawHelp provides guidance; elder-law attorney for complex estates." }
  sources:
    - { role: eligibility_rule, title: "MCA §72-31-305 — Execution of power of attorney (signature; notary acknowledgment presumption)", url: "https://archive.legmt.gov/bills/mca/title_0720/chapter_0310/part_0030/section_0050/0720-0310-0030-0050.html", published_date: 2023-10-01 }
    - { role: eligibility_rule, title: "Montana LawHelp — Power of Attorney in Montana (financial); durability & notarization guidance", url: "https://www.montanalawhelp.org/resource/power-attorney-montana-financial", published_date: 2024-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active
```

### MT — equipment (home modifications + DME)

```yaml
- id: CORP-MT-DME-005
  domain: equipment
  pathway: "DME — hospital bed & patient lift (Montana Medicaid / Medicare)"
  state: MT
  county: null
  summary: "Hospital beds and patient lifts covered as DME with physician order + prior authorization."
  eligibility:
    - { name: medical_necessity, op: "meets", value: "physician order + prior authorization (Montana Medicaid PA; Medicare DMEPOS PA)", unit: authorization }
    - { name: coverage_scope, op: "meets", value: "hospital bed & patient lift covered; permanent-install items (stair lifts, ramps) excluded by Medicare", unit: coverage }
  rule_text: "Hospital beds and patient (transfer) lifts are covered DME under Montana Medicaid and Medicare with a physician order and prior authorization (Medicare capped-rental up to 13 months then owned). Standard Medicare DMEPOS prior-authorization decisions run ~10 business days. Rural Montana adds supplier travel/delivery distance not captured in the PA timeframe."
  lead_time: { low: 1, high: 2, unit: weeks, kind: processing }   # ~10 business-day PA (CMS); rural delivery adds unquantified time — see gaps
  handoff: { role: benefits_counselor, note: "Ordered by the treating physician through an enrolled DME supplier; rural distance can extend delivery." }
  sources:
    - { role: lead_time, title: "CMS — Prior Authorization Process for Certain DMEPOS (standard ~10 business-day decision)", url: "https://www.cms.gov/data-research/monitoring-programs/medicare-fee-service-compliance-programs/prior-authorization-and-pre-claim-review-initiatives/prior-authorization-process-certain-durable-medical-equipment-prosthetics-orthotics-and-supplies", published_date: 2025-01-01 }
    - { role: eligibility_rule, title: "Montana DPHHS — Community Services Bureau / Big Sky Waiver lists specialized medical equipment & supplies as a covered service", url: "https://dphhs.mt.gov/sltc/csb/BSW/BigSkyWaiverProgram", published_date: 2025-12-16 }
  checked_date: 2026-07-18
  version: 1
  status: active

- id: CORP-MT-HOMEMOD-006
  domain: equipment
  pathway: "Environmental adaptations (ramp, accessibility) via Big Sky Waiver"
  state: MT
  county: null
  summary: "Ramps and home/environmental adaptations funded through the Big Sky Waiver (Medicare excludes them)."
  eligibility:
    - { name: waiver_enrollment, op: "meets", value: "enrolled in Big Sky Waiver (see CORP-MT-BSW-002) — waitlisted", unit: status }
    - { name: assessed_need, op: "meets", value: "adaptation in the BSW plan of care as needed for safe community living", unit: assessment }
  rule_text: "The Big Sky Waiver explicitly covers 'Environmental Adaptations' (home modifications such as ramps and accessibility changes) plus specialized equipment. Because Medicare excludes ramps/permanent installs and CFCS/PCS is personal-care only, the waiver is the primary funding path — gated by BSW enrollment, which is waitlisted. Rural contractor availability further affects timing."
  lead_time: { low: null, high: null, unit: weeks, kind: install }   # gated by waitlisted BSW enrollment + rural contractor scheduling; no authoritative install-duration published
  handoff: { role: benefits_counselor, note: "Requested through the BSW case-management team; ask the AAA about local home-repair/USDA rural-repair options while waitlisted." }
  sources:
    - { role: eligibility_rule, title: "Montana DPHHS — Big Sky Waiver Program (Environmental Adaptations + specialized medical equipment among covered services)", url: "https://dphhs.mt.gov/sltc/csb/BSW/BigSkyWaiverProgram", published_date: 2025-12-16 }
  checked_date: 2026-07-18
  version: 1
  status: active
```

### MT — respite

```yaml
- id: CORP-MT-LIFESPAN-007
  domain: respite
  pathway: "Montana Lifespan Respite Voucher Program"
  state: MT
  county: null
  summary: "State Lifespan Respite voucher for family caregivers of any age/condition; funds are limited and application-based."
  eligibility:
    - { name: caregiver_status, op: "meets", value: "unpaid family caregiver of a child or adult of any age with special needs", unit: eligibility }
    - { name: application, op: "meets", value: "approved DPHHS Lifespan Respite voucher application", unit: process }
  rule_text: "Montana's Lifespan Respite Voucher Program (DPHHS, coordinated with the Montana Lifespan Respite Coalition) reimburses short breaks for family caregivers across all ages and conditions. It is voucher/application-based with limited annual funding; availability varies by county and funding cycle."
  lead_time: { low: null, high: null, unit: weeks, kind: waitlist }   # limited annual funds; no published wait duration — flag variability
  handoff: { role: AAA, note: "Apply via DPHHS Lifespan Respite (dphhs.mt.gov/respite) or the regional AAA; ask about current voucher-fund availability." }
  sources:
    - { role: eligibility_rule, title: "Montana DPHHS — Lifespan Respite Voucher Program / Application (any-age caregivers; voucher-based)", url: "https://dphhs.mt.gov/respite/VoucherProgramApplication", published_date: 2025-01-01 }
    - { role: eligibility_rule, title: "ARCH National Respite Network — Apply for State Lifespan Respite Voucher Programs (Montana)", url: "https://archrespite.org/ta-center-for-respite/respite-voucher-programs/apply-for-state-lifespan-respite-voucher-programs/", published_date: 2025-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active

- id: CORP-MT-IIIE-008
  domain: respite
  pathway: "OAA Title III-E respite via Area Agency on Aging (NFCSP)"
  state: MT
  county: null
  summary: "Federal caregiver-support respite through Montana's 10 AAAs; no income test; annual (fiscal-year) capped funding."
  eligibility:
    - { name: care_recipient_age, op: ">=", value: 60, unit: years }
    - { name: alt_dementia, op: "meets", value: "OR caring for any-age person with Alzheimer's/related dementia", unit: eligibility }
    - { name: income_test, op: "meets", value: "none (priority to greatest social & economic need)", unit: eligibility }
  rule_text: "OAA Title III-E (National Family Caregiver Support Program) flows through Montana DPHHS SLTC to 10 regional Area Agencies on Aging, offering in-home respite, adult-day vouchers, training, and counseling. Caregivers of adults 60+ (or any-age persons with dementia), plus grandparent/relative caregivers, qualify with no income test. Funds run on the federal fiscal year (Oct 1–Sep 30) and are capped, so rural availability varies."
  lead_time: { low: null, high: null, unit: weeks, kind: waitlist }   # annual capped funding; no statewide wait duration published
  handoff: { role: eldercare_locator, note: "Call Montana SLTC (1-800-332-2272) or Eldercare Locator (1-800-677-1116) to reach the regional AAA and check current-year respite availability." }
  sources:
    - { role: eligibility_rule, title: "Montana DPHHS Respite — About Us (Title III-E NFCSP via 10 AAAs; 60+/dementia; no income test)", url: "https://dphhs.mt.gov/respite/Aboutus", published_date: 2025-01-01 }
    - { role: eligibility_rule, title: "ACL — OAA Title III-E National Family Caregiver Support Program / Lifespan Respite", url: "https://acl.gov/programs/support-caregivers/lifespan-respite-care-program", published_date: 2025-01-01 }
  checked_date: 2026-07-18
  version: 1
  status: active
```

---

## Confidence & gaps

**High confidence (authoritative + corroborated):**
- CA HCBA waitlist ~5,975 and ~9,692 enrolled (DHCS dashboard, Oct 2025); ALW ~18,365 waitlisted / ~14,847 enrolled (DHCS PDF, Dec 2025).
- CA IHSS and MT CFCS/PCS are ENTITLEMENTS with **no waitlist** — the single most decision-relevant contrast against the waivers.
- CA Medi-Cal asset limit **reinstated to $130,000** (individual) effective 1/1/2026 (Justice in Aging, pub. 2025-11-19). Current as of the 2026-07-18 check date.
- CA A&D FPL income limit **$1,836/mo** (eff 4/1/2026, ~138% FPL).
- Execution rules for CA AHCD (§4701), CA DPOA (§4121/§4122), MT advance directive (2 witnesses / notary), and MT financial POA (notary presumption) are from statute/authoritative pages.
- 2026 SSI FBR **$994/mo** (SSA 2.8% COLA, eff 1/1/2026).

**Medium confidence / flagged:**
- **MT $994/mo (100% FBR) income limit for BOTH Big Sky Waiver and CFCS/PCS.** This is unusually low (most states use 300% FBR ≈ $2,982) and rests on two secondary sources (MedicaidPlanningAssistance, corroborated by checkmedicaid) rather than a DPHHS eligibility manual. **Confirm with DPHHS (1-888-706-1535) before relying on it.** Montana may permit a Medicaid qualifying-income trust for applicants over the cap; not verified here.
- CA/MT DME lead time is anchored to the CMS ~10-business-day (≈1–2 week) prior-authorization standard only; **actual order-to-delivery/install time is not captured** and is longer, especially rural MT.
- Statute "published_date" values use the applicable code year (CA 2025 Code; MCA 2023) as a proxy for the last-codified date, not a press-style publication date.

**Figures explicitly left `null` for lack of an authoritative citation:**
1. `CORP-CA-IHSS-001` lead_time low/high — no waitlist (entitlement); statutory intake/assessment turnaround (commonly cited ~30–45 days) not sourced here.
2. `CORP-CA-HCBA-002` lead_time low/high (months) — DHCS publishes a waitlist COUNT, not an average wait DURATION.
3. `CORP-CA-ALW-003` lead_time low/high (months) — same: count published, duration not.
4. `CORP-CA-HOMEMOD-007` lead_time low/high (weeks) — install duration not published; gated by waitlisted waiver enrollment.
5. `CORP-CA-CRC-008` lead_time low/high — no published statewide respite wait duration; funds capped annually.
6. `CORP-CA-IIIE-009` lead_time low/high — same.
7. `CORP-MT-CFCS-001` lead_time low/high — no waitlist (entitlement); intake turnaround not sourced.
8. `CORP-MT-BSW-002` lead_time low/high (months) — **DPHHS confirms a waitlist exists but publishes NEITHER a count NOR a duration** (Montana rural data gap).
9. `CORP-MT-HOMEMOD-006` lead_time low/high (weeks) — install duration not published; gated by waitlisted BSW enrollment.
10. `CORP-MT-LIFESPAN-007` lead_time low/high — voucher funds limited; no published wait duration.
11. `CORP-MT-IIIE-008` lead_time low/high — annual capped funding; no published duration.
- MT DME order-to-delivery duration (beyond the CMS PA window) — not sourced.

---

## Sources (consolidated, with dates)

**California — benefit**
- DHCS — HCBA Waiver Current Enrollment Dashboard (data as of Oct 2025): https://www.dhcs.ca.gov/services/ltc/Pages/HCBA-Waiver-Current-Enrollment-Dashboard.aspx
- DHCS — Assisted Living Waiver: https://www.dhcs.ca.gov/services/ltc/Pages/AssistedLivingWaiver.aspx — 2025
- DHCS — ALW YTD Enrollment and Waitlist PDF (Dec 2025 data): https://www.dhcs.ca.gov/wp-content/uploads/2026/04/ALW-Enrollment-and-Waitlist.pdf — 2026-04
- MedicaidPlanningAssistance — CA IHSS: https://www.medicaidplanningassistance.org/medi-cal-in-home-supportive-services/ — 2026
- CDSS — IHSS Program: https://www.cdss.ca.gov/in-home-supportive-services
- MedicaidPlanningAssistance — CA HCBA Waiver: https://www.medicaidplanningassistance.org/medi-cal-home-community-based-alternatives/ — 2026
- Disability Rights California — HCB Alternatives Waiver: https://www.disabilityrightsca.org/publications/the-home-and-community-based-alternatives-hcb-alternatives-waiver
- Justice in Aging — Reinstatement of the Medi-Cal Asset Limit ($130k eff 1/1/2026): https://justiceinaging.org/reinstatement-of-medi-cal-asset-limit-faq/ — 2025-11-19

**California — legal**
- CA Probate Code §4701 (AHCD execution): https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?sectionNum=4701.&lawCode=PROB — 2025 Code
- CA Probate Code §4121/§4122 (DPOA execution): https://law.justia.com/codes/california/code-prob/division-4-5/part-2/chapter-2/section-4121/ — 2025 Code
- Nolo — CA advance directive witnessing/notarization: https://www.nolo.com/legal-encyclopedia/finalizing-advance-directive-health-care-california.html

**California — equipment**
- CMS — Prior Authorization Process for Certain DMEPOS (~10 business-day standard): https://www.cms.gov/data-research/monitoring-programs/medicare-fee-service-compliance-programs/prior-authorization-and-pre-claim-review-initiatives/prior-authorization-process-certain-durable-medical-equipment-prosthetics-orthotics-and-supplies
- MedicareResources — DME coverage: https://www.medicareresources.org/faqs/does-medicare-cover-durable-medical-equipment-dme/
- DHCS — HCB Alternatives Waiver (environmental modifications): https://www.dhcs.ca.gov/services/ltc/Pages/Home-and-Community-Based-(HCB)-Alternatives-Waiver.aspx
- MedicaidLongTermCare — home modifications: https://www.medicaidlongtermcare.org/benefits/medicaid-coverage-home-modifications/

**California — respite**
- California Caregiver Resource Centers — About: https://www.caregivercalifornia.org/about-us/
- CA Dept of Aging — Family Caregiver Support Program (Title III-E): https://aging.ca.gov/download.ashx?lE0rcNUV0zboNU1ZRAHGxw=%3D
- ACL — Lifespan Respite / Title III-E NFCSP: https://acl.gov/programs/support-caregivers/lifespan-respite-care-program

**Montana — benefit**
- MedicaidPlanningAssistance — MT CFCS & PCS (entitlement, $994/mo, $2,000 assets): https://www.medicaidplanningassistance.org/montana-community-first-choice/ — 2026
- Montana DPHHS — CFCS/PCS: https://dphhs.mt.gov/SLTC/csb/CFCS-PCS
- Montana DPHHS — Big Sky Waiver Program (waitlist; covered services; eff 7/1/2024, amendment 12/16/2025): https://dphhs.mt.gov/sltc/csb/BSW/BigSkyWaiverProgram
- MedicaidPlanningAssistance — MT Big Sky Waiver: https://www.medicaidplanningassistance.org/montana-big-sky-waiver/ — 2026

**Montana — legal**
- Montana DOJ — End-of-Life Registry & Advance Health Care Directives: https://dojmt.gov/office-of-consumer-protection/end-of-life-registry-and-advance-health-care-directives/
- CaringInfo — Montana Advance Directive: https://www.caringinfo.org/wp-content/uploads/Montana.pdf
- MCA Title 50, ch. 9 (Living Will / Rights of the Terminally Ill): https://archive.legmt.gov/bills/mca/title_0500/chapter_0090/parts_index.html
- MCA §72-31-305 (POA execution): https://archive.legmt.gov/bills/mca/title_0720/chapter_0310/part_0030/section_0050/0720-0310-0030-0050.html
- Montana LawHelp — Power of Attorney (financial): https://www.montanalawhelp.org/resource/power-attorney-montana-financial

**Montana — equipment**
- CMS DMEPOS Prior Authorization (as above)
- Montana DPHHS — Big Sky Waiver (environmental adaptations + specialized equipment; as above)

**Montana — respite**
- Montana DPHHS — Lifespan Respite Voucher Program / Application: https://dphhs.mt.gov/respite/VoucherProgramApplication
- Montana DPHHS — Respite / About Us (Title III-E via 10 AAAs): https://dphhs.mt.gov/respite/Aboutus
- ARCH National Respite Network — State Lifespan Respite Voucher Programs: https://archrespite.org/ta-center-for-respite/respite-voucher-programs/apply-for-state-lifespan-respite-voucher-programs/
- ACL — Lifespan Respite / Title III-E (as above)

**Cross-cutting**
- SSA — 2026 COLA Fact Sheet (SSI FBR $994/mo, 2.8% COLA, eff 1/1/2026): https://www.ssa.gov/news/en/cola/factsheets/2026.html
