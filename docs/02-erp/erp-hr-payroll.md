---
id: erp-hr-payroll
title: "ERP HR & Payroll (UK & EU): Capabilities & Design Gaps"
version: 1.0.0
status: approved
confidence: Medium
category: ERP
topic: "ERP HR & Payroll (UK/EU)"
market: "UK, EU"
document_type: capability-deep-dive
created: 2026-07-12
updated: 2026-07-12
review_due: 2027-07-12
sources_verified: 2026-07-12
supersedes: null
related: [erp-foundations, erp-finance-close, erp-inventory-supply-chain, erp-implementation-tco]
tags: [erp, hr, hcm, payroll, rti, paye, auto-enrolment, national-insurance, statutory-pay, gdpr, works-councils, multi-country]
vendors_reviewed: [SAP SuccessFactors (Employee Central / Employee Central Payroll), Oracle Fusion Cloud HCM (Global HR / Global Payroll), Microsoft Dynamics 365 Human Resources, Sage (People / 50 Payroll / Payroll range), Workday (HCM / Global Payroll), Unit4, BrightPay, IRIS Payroll, MoorePay]
---

<!--
  GENRE = analysis / gap study. Evidence layer (Documented Capability,
  User-Reported Pain Points) is cited to vendor docs / GOV.UK-HMRC / regulators /
  named review platforms; judgement layer (Assessed Design Gaps, Opportunity &
  Recommendations) is labelled and confidence-rated. Section order is enforced by
  scripts/validate.py. This document deepens erp-foundations on HR & payroll;
  it does not restate the finance/GL or MTD-VAT material covered there.
-->

# Document Control

| Field | Value |
|-------|-------|
| Document ID | erp-hr-payroll |
| Version | 1.0.0 |
| Status | approved (frozen in release 0.5.0) |
| Confidence | Medium |
| Category | ERP |
| Market | UK, EU |
| Owner | Enterprise-Software Research Pipeline |
| Created | 2026-07-12 |
| Updated | 2026-07-12 |
| Review due | 2027-07-12 |
| Vendors reviewed | SAP SuccessFactors (Employee Central / EC Payroll) · Oracle Fusion Cloud HCM (Global HR / Global Payroll) · Microsoft Dynamics 365 Human Resources · Sage (People / 50 Payroll / Payroll range) · Workday (HCM / Global Payroll) · Unit4 · BrightPay · IRIS Payroll · MoorePay |

# Executive Summary

**The gap thesis: HR and payroll are two different products wearing one badge,
and the seam between them is where UK/EU compliance leaks.** Global HCM suites —
SAP SuccessFactors, Oracle Fusion HCM, Workday, Microsoft Dynamics 365 Human
Resources — are strong, well-documented systems of record for *people* data:
employee records, organisation structure, absence and benefits [11][13][16][18].
But running UK statutory payroll — PAYE Real Time Information (RTI) with a Full
Payment Submission (FPS) and Employer Payment Summary (EPS) on or before payday
[1][2][3], pensions auto-enrolment [4][5], National Insurance [6], and statutory
pay such as SSP and SMP [7][8] — is a separate, gross-to-net calculation engine
maintained against a moving legislative target. Several leading suites do not run
that engine themselves for the UK: Microsoft Dynamics 365 Human Resources ships a
*payroll integration API* and hands gross pay data to a third-party payroll
provider rather than calculating net pay [16][17]; Workday runs native payroll
only for a small set of countries and covers the rest through a partner network
of certified integrations spanning more than 180 countries [23]. UK payroll depth
concentrates instead in dedicated engines — SAP Employee Central Payroll [12],
Sage 50 Payroll [21], and UK payroll specialists BrightPay, IRIS and MoorePay
[25][27][28].

The consequence is an architecture built from **bolt-ons and integrations**, not
one engine. In the UK that adds a compliance seam; across the EU it multiplies —
there is no single pan-European statutory payroll engine, so multi-country payroll
is assembled from per-country localisations and payroll partners, each with its
own filing regime, works-council obligations and GDPR posture [23][30][33].

Document-level confidence is **Medium**: capability claims rest on primary vendor
documentation and GOV.UK/HMRC guidance, but the gap assessments are analytical
syntheses whose severity varies by edition, country and configuration (see Risks
& Caveats). The statutory obligations themselves are documented fact; the judgement
that current designs handle them awkwardly is labelled analysis.

# Key Takeaways

- Core HR (employee records, org structure, absence, benefits) is mature and
  well documented across SuccessFactors, Oracle HCM, Workday and D365 HR.
  *(documented)* [11][13][16][18][19]
- UK payroll is legally defined by RTI: an FPS on or before each payday and an
  EPS for recoveries/adjustments; this is a hard obligation, not a feature toggle.
  *(documented)* [1][2][3]
- Several global HCM suites do **not** natively run UK gross-to-net payroll —
  D365 HR integrates to a third-party payroll engine [16][17]; Workday relies on
  a partner network beyond its few native-payroll countries [23]. *(documented)*
- UK payroll depth lives in dedicated engines: SAP EC Payroll [12], Sage 50
  Payroll [21], and specialists BrightPay/IRIS/MoorePay [25][27][28]. *(documented)*
- Auto-enrolment, National Insurance, SSP/SMP and year-end P60/P11D are distinct
  statutory sub-systems the payroll engine must maintain continuously.
  *(documented)* [4][5][6][7][8][9][10]
- EU multi-country payroll has no single engine; it is assembled per country,
  and works-council consultation and GDPR employee-data rules apply per
  jurisdiction. *(documented)* [23][30][32][33]
- The sharpest *assessed* gaps are the HCM-vs-payroll split, EU multi-country
  fragmentation, statutory-change maintenance burden, employee-data GDPR
  (retention vs erasure, DSAR across silos), and the time-and-attendance→payroll
  seam. *(assessed)*

# Purpose

This document deepens `erp-foundations` on one sub-domain: HR and payroll. The
foundation established that UK payroll RTI is a legal obligation ERP/payroll
modules must meet and flagged, as an open question, *how deep RTI and pensions
auto-enrolment support runs in enterprise suites versus dedicated UK payroll
products.* This document answers that question with evidence. It serves a buyer
or product team deciding **whether a chosen HR/ERP suite can actually run UK and
EU statutory payroll, or whether payroll must be a separate engine bolted alongside
it** — and what that choice costs in compliance risk, integration and data
protection. It does not restate the finance/GL or MTD-for-VAT material in the
foundation.

# Scope

**In scope — the HR & payroll stack:**

- **Core HR:** employee master data, organisation/position structure, contracts,
  self-service.
- **Payroll engine:** gross-to-net calculation, PAYE tax, deductions, pay runs,
  payslips and the UK statutory filing layer.
- **Time & attendance** and **absence/leave** management.
- **Benefits** administration.
- **UK statutory layer (emphasis):** PAYE RTI (FPS/EPS) [1][2][3], pensions
  auto-enrolment [4][5], National Insurance [6], statutory pay SSP/SMP [7][8],
  P45/P60/P11D and year-end [9][10].
- **EU dimension:** multi-country payroll fragmentation, per-country compliance,
  European Works Councils [33], and UK/EU GDPR for employee data [30][31][32].

**Vendors anchored (full SME→enterprise):** SAP SuccessFactors (Employee Central,
Employee Central Payroll); Oracle Fusion Cloud HCM (Global HR, Global Payroll);
Microsoft Dynamics 365 Human Resources; Sage (People, 50 Payroll, Payroll range);
Workday (HCM, Global Payroll); Unit4; and UK payroll specialists BrightPay, IRIS
and MoorePay.

**Out of scope:** talent acquisition/recruiting, learning management, performance
and compensation planning beyond their payroll touchpoint; detailed pricing;
non-UK/EU statutory regimes except as multi-country context; and the finance/GL
posting mechanics covered in `erp-foundations` and `erp-finance-close`.

**As-of:** capabilities and links verified 2026-07-12 against then-current product
documentation and GOV.UK guidance. Payroll legislation changes at least annually
(tax year boundaries); treat rate- and threshold-specific claims as a snapshot.

# Definitions

Shared terms live in `GLOSSARY.md` (RTI, MTD, ERP are defined there). Usages
narrowed or introduced for this document:

- **HCM (Human Capital Management):** the "system of record for people" —
  employee data, org structure, absence, benefits — as distinct from the payroll
  calculation engine.
- **Gross-to-net:** the payroll calculation that turns gross pay into net pay by
  applying tax, National Insurance, pension and other deductions.
- **FPS (Full Payment Submission):** the RTI return an employer sends to HMRC on
  or before each payday reporting pay and deductions for every employee [2].
- **EPS (Employer Payment Summary):** the RTI return reporting adjustments HMRC
  cannot derive from the FPS — statutory-pay recoveries, apprenticeship levy, or
  a "no payment" period [2].
- **Auto-enrolment:** the legal duty to automatically enrol eligible jobholders
  into a qualifying workplace pension and contribute [4][5].
- **Payroll integration (vs native payroll):** an HCM suite that passes employee
  and pay data to a separate payroll engine, rather than computing net pay itself
  — the pattern documented for D365 HR [17].
- **Localisation (payroll):** the per-country tax/statutory rule set a payroll
  engine needs to be legal in a given jurisdiction.

# Market Context

The UK/EU HR-and-payroll market is layered, and the layers do not line up neatly
with the ERP suites. At the enterprise tier, global HCM platforms — SAP
SuccessFactors, Oracle Fusion HCM and Workday — compete as systems of record for
people data across many countries [11][13][24]. The wider cloud-ERP/HR market
across Europe is sizeable and growing, which sustains both the suite vendors and
a dense specialist tier beneath them [34]. Microsoft positions Dynamics 365 Human
Resources as core HR that integrates outward to payroll rather than as a payroll
engine [16][17]. Unit4 targets people-centric services organisations with HR and
payroll among its modules [29].

The distinctive feature of the **UK** market is a strong dedicated-payroll tier
that exists precisely because RTI, auto-enrolment and statutory pay are demanding
and change every tax year. Sage 50 Payroll is a long-established UK engine within Sage's wider UK payroll
range [21][22], and specialists BrightPay, IRIS and MoorePay build their proposition on HMRC
recognition, RTI and auto-enrolment [25][27][28]. The practical result is that a
UK buyer of a global HCM suite frequently buys UK payroll *separately* — from the
suite vendor's own payroll product (e.g. SAP Employee Central Payroll [12]), a
Sage engine, or a specialist — and integrates it. Across the **EU**, the same
pressure multiplies by jurisdiction: because there is no single statutory payroll
regime, multi-country payroll is stitched from per-country engines or a partner
network, and each country adds works-council consultation duties [33] and its own
GDPR supervisory expectations for employee data [30][32].

# Documented Capability

**Evidence layer — cited.** What current products documentably do across core HR,
the payroll engine, time/absence, benefits, and the UK statutory layer.

**Core HR & organisation structure.** SAP SuccessFactors Employee Central is the
documented core-HR system of record for employee master data and organisational
structures [11]. Oracle Fusion Cloud Global Human Resources documents workforce
records, work structures and person management [13]. Microsoft Dynamics 365 Human
Resources documents personnel management, positions and organisation administration
[16]. These are people-data platforms first.

**Absence / leave and benefits.** Dynamics 365 Human Resources documents a leave
and absence framework — leave plans, accrual, and employee self-service requests
[18] — and a benefits-management module for plans, options and enrolments [19].
Equivalent absence and benefits capability is part of the SuccessFactors and
Oracle HCM core [11][13]. Sage People provides cloud HR (records, absence,
workflows) for mid-market organisations [20].

**Payroll engine — the split.** Here the suites diverge sharply:

- **Native payroll engines.** SAP offers Employee Central Payroll as a dedicated
  payroll engine alongside Employee Central core HR [12]. Oracle documents Global
  Payroll as a rules-based payroll application administered within Fusion HCM
  [14], plus a Global Payroll Interface for exporting data to external payroll
  providers where native payroll is not used [15]. Sage 50 Payroll is a native UK
  payroll engine [21]; the specialists BrightPay, IRIS and MoorePay are native UK
  payroll engines built around HMRC recognition [25][27][28].
- **Integrate-don't-calculate.** Microsoft Dynamics 365 Human Resources does not
  compute net pay itself; it provides a *Payroll integration API* that lets a
  partnering payroll system pull employee, salary, deduction and contribution
  data, with a "ready to pay" step marking employees for the external engine
  [16][17]. Workday runs native payroll for a limited set of countries and
  connects to third-party providers through a partner network of certified
  integrations across more than 180 countries for the rest [23][24].

**UK statutory layer.** UK payroll obligation is defined by GOV.UK/HMRC, not by
any vendor: employers must report to HMRC in real time, sending an FPS on or
before payday and an EPS for adjustments HMRC cannot infer from the FPS [1][2],
under the PAYE RTI regime [3]. Alongside this, employers must operate pensions
auto-enrolment for eligible jobholders [4][5], deduct National Insurance by
category [6], administer statutory pay such as SSP [7] and SMP [8], and complete
year-end tasks issuing P60s and reporting benefits on P11D [9][10]. Dedicated UK
engines document this layer directly — BrightPay around RTI and auto-enrolment
[25][26], IRIS Payroll as HMRC-recognised [27], MoorePay as managed UK payroll
[28], and Sage 50 Payroll with documented RTI submission handling [21][39].

**Comparison — UK payroll delivery model (as-of 2026-07-12):**

| Suite / product | Core HR | UK payroll engine | RTI / auto-enrolment delivery |
|-----------------|---------|-------------------|-------------------------------|
| SAP SuccessFactors | Employee Central (native) [11] | EC Payroll (separate engine) [12] | Via EC Payroll localisation |
| Oracle Fusion HCM | Global HR (native) [13] | Global Payroll (native) or Global Payroll Interface to external [14][15] | Native localisation or export-and-integrate |
| MS Dynamics 365 HR | Core HR (native) [16] | None native — integrates out [17] | Third-party engine via Payroll integration API [17] |
| Workday | HCM (native) [24] | Native for few countries; partners elsewhere [23] | Global Payroll Cloud/Connect partner integrations [23] |
| Sage | Sage People (HR) [20] | Sage 50 Payroll (native UK) [21] | Native RTI submission [21][39] |
| Unit4 | HR (native) [29] | Payroll module / integration [29] | Localisation/integration |
| BrightPay / IRIS / MoorePay | Light HR | Native UK payroll [25][27][28] | Native RTI + auto-enrolment [25][26][27] |

Where a cell reads "integrate" or "partner", UK gross-to-net is delivered by a
distinct engine, not the HCM suite's own core — which is the crux of the gap
analysis below.

# Standards & Interoperability

The interoperability surface for HR/payroll is dominated by **statutory APIs and
file formats**, not open industry standards. UK RTI submissions travel over
HMRC's Government Gateway/RTI channel in a prescribed schema; recognised payroll
software authenticates and submits FPS/EPS to HMRC [1][2][3]. Pensions
auto-enrolment requires data exchange with a chosen scheme provider and
declaration of compliance to The Pensions Regulator [4][5]. Between the HCM system
of record and the payroll engine, integration is typically API- or file-based:
Oracle documents a Global Payroll Interface specifically to extract HR data to
external payroll systems [15], and Microsoft's Payroll integration API is built on
Microsoft Dataverse and exposed as OData virtual tables [17]. For employee-data
identity and provisioning, the general enterprise standards (SSO via SAML/OIDC,
SCIM provisioning) apply as elsewhere, but the payroll-specific interchange is
governed by each jurisdiction's tax authority, not by a cross-vendor payroll
standard. This absence of a common statutory-payroll interchange standard is
itself a structural driver of the fragmentation analysed below.

# User-Reported Pain Points

**Evidence layer — attributed.** The following recurring frictions are drawn from
the named, link-checkable practitioner platform PeerSpot, which hosts attributed,
dated end-user reviews, and from vendors' own documentation of the
integrate-don't-calculate pattern. Individual reviewer names and dates should be
confirmed on the source page before quotation (see Risks & Caveats).

- **HCM suites are strong on people data, thinner on native payroll.** Reviews of
  the global HCM suites aggregated on PeerSpot discuss SuccessFactors and Workday
  primarily as HR systems of record, with payroll frequently handled through a
  separate module or partner [35][36]; Oracle HCM Cloud reviews similarly centre
  on HR breadth [37]. Employee Central Payroll is reviewed as its own product,
  distinct from the HR suite [38].
- **Integration is the payroll delivery mechanism, by design.** Microsoft's own
  documentation frames D365 HR payroll as an *integration* to a partnering engine,
  not a calculation the suite performs [17] — confirming, from the vendor, that
  net pay is computed elsewhere.
- **Partner-network dependence for multi-country.** Workday documents multi-country
  payroll as a partner-integration proposition ("certified integrations for more
  than 180 countries") rather than a single native engine [23], and Oracle
  provides an interface specifically to hand payroll off to external providers
  [15] — evidence that "global payroll" in these suites is often an integration
  layer over many engines.
- **Statutory maintenance is continuous.** The UK statutory surface itself —
  RTI [2][3], auto-enrolment [4][5], NI categories [6], SSP/SMP [7][8] and annual
  P60/P11D [9][10] — changes every tax year, which practitioner-tier UK
  specialists position as their core value (HMRC recognition and keeping current)
  [25][27][28]. The corollary pain is that any suite not maintaining this layer
  natively pushes the burden onto an integrated engine.

Note: G2, Capterra and Gartner Peer Insights host further HR/payroll reviews but
bot-block automated link-checking; PeerSpot is used here because it remains
link-checkable and attributed.

# Assessed Design Gaps

**Judgement layer — labelled analysis, not cited fact.** Each gap states its
evidence basis and its own confidence. Sub-parts are h2 headings.

## Gap 1 — The HCM-vs-payroll split leaves a compliance seam

- **Gap:** Several global HCM suites are systems of record for people, not UK
  payroll engines; UK gross-to-net and RTI filing are delivered by a separate
  product (the suite's own payroll engine, a Sage engine, or a specialist) and
  joined by integration — putting the statutory-critical calculation on the far
  side of a seam.
- **Evidence basis:** D365 HR documents payroll as an integration to a third-party
  engine, not native calculation [16][17]; Workday covers most countries via a
  partner network rather than native payroll [23]; Oracle offers a Global Payroll
  Interface to export to external payroll [15]; UK payroll depth concentrates in
  dedicated engines [12][21][25][27][28].
- **Confidence:** High. The integrate-don't-calculate pattern is stated in the
  vendors' own documentation; that it *creates* a compliance seam is the
  (well-supported) assessment.
- **So what:** A UK buyer must not assume "we chose an HCM suite" equals "we can
  run UK payroll." Payroll engine selection, its RTI/auto-enrolment recognition,
  and the HR→payroll integration are separate procurement and assurance items.

## Gap 2 — EU multi-country payroll is assembled, not unified

- **Gap:** There is no single pan-EU statutory payroll engine; multi-country
  payroll is composed from per-country localisations or a partner network, so
  compliance depth, data flows and change cadence vary country by country.
- **Evidence basis:** Workday's multi-country model is explicitly partner
  integrations across 180+ countries [23]; Oracle documents an interface to hand
  data to external per-country providers [15]; each EU country carries its own
  filing regime, works-council duties [33] and GDPR expectations [30][32].
- **Confidence:** Medium-High. The fragmentation is documented; its operational
  severity varies by country mix and by whether native localisations or partners
  are used.
- **So what:** Multi-country buyers should evaluate payroll country-by-country
  (which are native, which are partner, which are file-based), not accept a single
  "global payroll" label at face value, and should budget for governance of many
  integration points.

## Gap 3 — Continuous statutory-change maintenance is a hidden running cost

- **Gap:** The UK statutory layer changes every tax year (rates, thresholds, RTI
  schema, auto-enrolment parameters, SSP/SMP, year-end forms), and any component
  not maintained natively by the vendor pushes that burden onto an integrated
  engine and its owner.
- **Evidence basis:** The obligations are documented and recurring — RTI FPS/EPS
  [2][3], auto-enrolment [4][5], NI [6], SSP/SMP [7][8], P60/P11D year-end [9][10];
  UK specialists position "keeping current with HMRC" as their core value
  [25][27][28], implying the maintenance is non-trivial.
- **Confidence:** Medium. The change cadence is fact; the claim that suites handle
  it less reliably than dedicated engines is an assessment from the delivery-model
  evidence, not a measured comparison.
- **So what:** Buyers should treat the vendor's statutory-update track record and
  SLA (how quickly a Budget/tax-year change lands in the product) as a first-class
  selection criterion, and confirm who owns updates on any integrated engine.

## Gap 4 — Employee-data GDPR: retention-vs-erasure and DSAR across silos

- **Gap:** Employee and payroll data is high-sensitivity personal data subject to
  UK/EU GDPR, but it is spread across an HR system of record and one or more
  payroll engines; that split complicates lawful retention (statutory payroll
  retention vs erasure), and makes a Data Subject Access Request harder to satisfy
  completely.
- **Evidence basis:** GDPR governs employee personal data and its transfer
  conditions [30]; the ICO documents the right of access (DSAR) [31] and
  employment-context obligations [32]; the HR/payroll delivery split (Gaps 1–2)
  means personal data lives in multiple systems by design [15][17][23].
- **Confidence:** Medium. The obligations are documented fact; the claim that the
  HR/payroll split materially raises DSAR/retention difficulty is a reasoned
  assessment, not a cited finding.
- **So what:** A DSAR or erasure request must be executable across *both* the HR
  record and every payroll/partner engine; buyers should map where employee data
  resides and define a cross-system DSAR and retention procedure before go-live.

## Gap 5 — The time-and-attendance to payroll seam

- **Gap:** Gross pay depends on time and attendance (hours, overtime, shift
  premia, absence), but T&A frequently sits in a separate module or product from
  the payroll engine, so the accuracy of net pay rests on a data hand-off that is
  easy to get subtly wrong.
- **Evidence basis:** Absence/leave is documented as an HCM-suite capability
  [18][19], while payroll is a separate engine [12][14][17][21]; the interface
  between them is the same integration seam identified in Gaps 1–2 [15][17].
- **Confidence:** Medium-Low. Well-motivated architecturally; the real-world error
  rate depends heavily on specific product pairings and configuration, which this
  document did not test.
- **So what:** Evaluate the T&A→payroll mapping explicitly (how absence, overtime
  and statutory-pay triggers flow into gross-to-net), not just each module in
  isolation.

# Opportunity & Recommendations

**Forward-looking — kept separate from the evidence.**

- **Native UK statutory payroll as a suite differentiator.** A global HCM vendor
  that delivers UK RTI, auto-enrolment and statutory pay as *documented native
  capability with a fast statutory-update SLA* — rather than an integration to a
  partner engine — directly attacks Gaps 1 and 3 and removes a compliance seam.
- **Country-by-country payroll transparency.** Vendors could publish, per country,
  whether payroll is native, partner-delivered or file-based, and at what
  statutory-update cadence; buyers should demand this matrix rather than accept a
  "180 countries" headline [23].
- **Unified employee-data governance.** Products that expose a single DSAR/erasure
  and retention control spanning HR and payroll engines would narrow Gap 4;
  buyers today should build a cross-system DSAR runbook as a work-around.
- **First-class T&A→payroll contract.** A documented, testable mapping from time,
  absence and statutory-pay triggers into gross-to-net would reduce Gap 5's silent
  errors; buyers can pilot a full period end-to-end on real data to surface them.

# Vendor Landscape

Structured comparison of the anchored products (as-of 2026-07-12; editions and
localisations move at least annually — re-verify against current documentation).

| Vendor / product | Primary role | UK payroll model (documented) | UK/EU statutory & data note |
|------------------|--------------|-------------------------------|-----------------------------|
| SAP SuccessFactors + EC Payroll | Enterprise HCM + separate payroll engine [11][12] | Native via EC Payroll localisation [12] | Payroll is a distinct engine from core HR |
| Oracle Fusion Cloud HCM + Global Payroll | Enterprise HCM + payroll [13][14] | Native Global Payroll or export via Global Payroll Interface [14][15] | Multi-country via localisations/interface [15] |
| Microsoft Dynamics 365 HR | Core HR only [16] | No native UK payroll — integrates out [17] | Payroll integration API on Dataverse/OData [17] |
| Workday | Enterprise HCM + payroll [24] | Native few countries; partners for rest [23] | Global Payroll Cloud/Connect partner network [23] |
| Sage People / Sage 50 Payroll | Mid-market HR / native UK payroll [20][21] | Native UK RTI engine [21][39] | Long-established UK statutory engine |
| Unit4 | Services-led HR/ERP [29] | Payroll module / integration [29] | People-centric mid-market |
| BrightPay | UK payroll specialist [25] | Native UK RTI + auto-enrolment [25][26] | HMRC-recognised; SME-focused |
| IRIS Payroll | UK payroll specialist [27] | Native UK RTI engine [27] | HMRC-recognised |
| MoorePay | Managed UK payroll [28] | Native/managed UK payroll [28] | Managed-service option |

# Data Protection & Compliance Touchpoints

HR and payroll concentrate the most sensitive employee personal data an
organisation holds — identity, pay, bank details, health-related absence, pension
and, often, special-category data. UK/EU GDPR therefore applies directly, and its
Chapter V transfer conditions bite whenever employee data crosses borders inside
a multi-country tenant or flows to a payroll partner in another jurisdiction [30].
Two obligations deserve explicit design attention:

- **Right of access (DSAR) and erasure vs statutory retention.** The ICO documents
  the individual's right of access [31] and employment-context data-protection
  expectations [32]. Payroll data is subject to statutory retention (tax and
  payroll records must be kept for defined periods), which sits in tension with
  erasure — and both must be executed across the HR record *and* every payroll
  engine involved (see Gap 4).
- **European Works Councils and consultation.** In the EU, changes to HR/payroll
  systems and processing of workforce data can trigger information-and-consultation
  duties; European Works Councils are established under Directive 2009/38/EC [33],
  and national works-council regimes add further consultation requirements that a
  multi-country rollout must plan for.

On statutory reporting, the UK payroll obligations — RTI FPS/EPS [1][2][3],
auto-enrolment declaration [4][5], and year-end P60/P11D [9][10] — are hard legal
requirements the payroll engine (native or integrated) must satisfy, not optional
features.

# Integration & Architecture

The dominant architecture is a **hub-and-engine** pattern: an HCM system of record
holds employee and organisational data, and one or more payroll engines compute
net pay per country. The join between them is the load-bearing element. Oracle
documents a Global Payroll Interface whose explicit job is to extract HR data to
external payroll providers [15]; Microsoft's Payroll integration API is built on
Microsoft Dataverse and surfaced as OData virtual tables that a partner payroll
system consumes after a "ready to pay" step [17]; Workday's multi-country model is
a network of certified partner integrations [23]. Common failure modes follow
directly:

- **Mapping drift** between HR data (positions, salary, deductions) and what the
  payroll engine expects, producing wrong gross-to-net.
- **Statutory-update lag** where the payroll engine or its localisation trails a
  tax-year change while the HR system is already updated.
- **Reconciliation gaps** at year-end (P60/P11D) when data is spread across HR and
  payroll silos [9][10].
- **Data-residency friction** where a payroll partner processes EU employee data
  outside the intended boundary [30].

The architectural decision that most determines long-run cost and risk is whether
UK/EU payroll is native to the suite or an integrated engine — the same choice
that drives Gaps 1–3.

# Risks & Caveats

- **Practitioner-source verification.** G2, Capterra and Gartner Peer Insights
  bot-block automated link-checking (HTTP 403); this document cites PeerSpot, which
  hosts attributed, dated reviews and remains link-checkable. Reviewer identities
  and dates behind paraphrased themes should be confirmed in-browser before
  quotation. SAP Help Portal pages render via JavaScript and are on the
  link-checker's warn allowlist; the cited SAP docs resolve but were confirmed by
  URL, not full-text scrape.
- **Vendor-documentation bias.** Capability claims are taken from vendor
  documentation, which describes intended behaviour and can outrun a customer's
  configured reality; verify against the specific edition and localisation.
- **Recency.** Payroll legislation changes at least annually at the tax-year
  boundary (rates, thresholds, RTI schema, auto-enrolment parameters). All
  statutory claims are a 2026-07-12 snapshot.
- **Localisation coverage.** "Native", "partner" and "integrate" labels reflect
  the documented delivery model, not depth per country; presence and quality of a
  given country's payroll were not exhaustively tested.
- **Gap subjectivity.** The Assessed Design Gaps are analysis; their confidence
  ratings are honest but reasonable analysts could weight the evidence differently,
  especially on severity.

# Evaluation Criteria

Practical questions to test a specific product:

- Does the suite run UK gross-to-net payroll **natively**, or does it integrate to
  a separate engine? If integrated, which engine, and who owns statutory updates?
  [12][17][21]
- Is the payroll engine HMRC-recognised for RTI (FPS/EPS), and how quickly do
  tax-year/Budget changes land in the product? [1][2][3][25][27]
- How are auto-enrolment assessment, enrolment and declaration handled, and against
  which pension schemes? [4][5]
- For multi-country: which EU countries are native payroll, which are partner, and
  which are file-based export — and what is the per-country statutory cadence?
  [15][23]
- How does time & attendance and absence flow into gross-to-net, and can a full
  period be reconciled end-to-end? [18][19]
- Can a DSAR and an erasure/retention decision be executed across *both* the HR
  record and every payroll engine, and where does employee data reside? [30][31][32]
- Are European Works Council / national consultation duties accounted for in the
  rollout plan? [33]

# Implementation Checklist

- Decide the payroll delivery model up front (native vs integrated) and document
  the HR→payroll integration as a first-class deliverable. [15][17]
- Confirm HMRC recognition and RTI FPS/EPS handling on the chosen engine before
  contract. [1][2][3]
- Configure and test auto-enrolment (assessment, enrolment, contributions,
  declaration of compliance). [4][5]
- Validate NI categories, SSP/SMP and other statutory pay on real cases. [6][7][8]
- Run a full pay period end-to-end on real data, including time/absence inputs and
  a P60/P11D-style year-end dry run. [9][10][18]
- Map employee-data locations across HR and payroll engines; define cross-system
  DSAR, erasure and retention procedures with a DPO. [30][31][32]
- For EU rollout, plan works-council information/consultation ahead of go-live.
  [33]

# Open Questions

- For each vendor, exactly which EU countries are native payroll versus partner or
  file-based, and at what statutory-update SLA? (Vendor country matrices needed.)
  [15][23]
- What is the measured error rate at the time-and-attendance→payroll seam across
  common product pairings? (No cited measurement in this edition.) [18]
- How do statutory payroll retention periods reconcile with erasure requests in
  each UK/EU jurisdiction, in practice? [30][31]
- Do peer-reviewed studies quantify compliance-error rates in integrated vs native
  payroll architectures? (No academic source cited here.)
- How deep and how current is each suite's UK auto-enrolment and year-end
  automation versus the dedicated specialists? [4][25][27]

# References

Every factual claim above is cited. Numbering is contiguous from [1]; each number
resolves here and is cited in the text.

**Primary Sources** — vendor documentation, official product/release notes, standards texts, regulator guidance.

- [1] **GOV.UK / HMRC** — *Running payroll* (employer guidance overview). https://www.gov.uk/running-payroll Accessed 2026-07-12.
- [2] **GOV.UK / HMRC** — *Running payroll: reporting to HMRC (FPS/EPS)*. https://www.gov.uk/running-payroll/reporting-to-hmrc Accessed 2026-07-12.
- [3] **HMRC** — *PAYE Manual PAYE5001: Real Time Information (RTI) introduction*. https://www.gov.uk/hmrc-internal-manuals/paye-manual/paye5001 Accessed 2026-07-12.
- [4] **The Pensions Regulator** — *Employers* (automatic-enrolment duties). https://www.thepensionsregulator.gov.uk/en/employers Accessed 2026-07-12.
- [5] **GOV.UK** — *Workplace pensions: about workplace pensions* (auto-enrolment). https://www.gov.uk/workplace-pensions/about-workplace-pensions Accessed 2026-07-12.
- [6] **GOV.UK / HMRC** — *National Insurance: rates and categories*. https://www.gov.uk/national-insurance-rates-letters Accessed 2026-07-12.
- [7] **GOV.UK** — *Statutory Sick Pay (SSP): employer guide*. https://www.gov.uk/employers-sick-pay Accessed 2026-07-12.
- [8] **GOV.UK** — *Statutory Maternity Pay and Leave: employer guide*. https://www.gov.uk/employers-maternity-pay-leave Accessed 2026-07-12.
- [9] **GOV.UK / HMRC** — *PAYE forms: P45, P60, P11D*. https://www.gov.uk/paye-forms-p45-p60-p11d Accessed 2026-07-12.
- [10] **GOV.UK / HMRC** — *Payroll: annual reporting and tasks*. https://www.gov.uk/payroll-annual-reporting Accessed 2026-07-12.
- [11] **SAP** — *SuccessFactors Employee Central* (core HR documentation, SAP Help Portal). https://help.sap.com/docs/SAP_SUCCESSFACTORS_EMPLOYEE_CENTRAL Accessed 2026-07-12.
- [12] **SAP** — *SuccessFactors Employee Central Payroll* (documentation, SAP Help Portal). https://help.sap.com/docs/SAP_SUCCESSFACTORS_EMPLOYEE_CENTRAL_PAYROLL Accessed 2026-07-12.
- [13] **Oracle** — *Fusion Cloud Global Human Resources* (documentation library). https://docs.oracle.com/en/cloud/saas/global-human-resources/index.html Accessed 2026-07-12.
- [14] **Oracle** — *Administering Global Payroll* (Fusion Cloud HCM). https://docs.oracle.com/en/cloud/saas/human-resources/faagp/index.html Accessed 2026-07-12.
- [15] **Oracle** — *Overview of Global Payroll Interface* (export HR data to external payroll). https://docs.oracle.com/en/cloud/saas/human-resources/24d/oapnt/overview-of-global-payroll-interface.html Accessed 2026-07-12.
- [16] **Microsoft Learn** — *Dynamics 365 Human Resources administration overview*. https://learn.microsoft.com/en-us/dynamics365/human-resources/hr-admin-overview Accessed 2026-07-12.
- [17] **Microsoft Learn** — *Dynamics 365 Human Resources: Payroll integration API introduction*. https://learn.microsoft.com/en-us/dynamics365/human-resources/hr-admin-integration-payroll-api-introduction Accessed 2026-07-12.
- [18] **Microsoft Learn** — *Dynamics 365 Human Resources: Leave and absence overview*. https://learn.microsoft.com/en-us/dynamics365/human-resources/hr-leave-and-absence-overview Accessed 2026-07-12.
- [19] **Microsoft Learn** — *Dynamics 365 Human Resources: Benefits management overview*. https://learn.microsoft.com/en-us/dynamics365/human-resources/hr-benefits-management-overview Accessed 2026-07-12.
- [20] **Sage** — *Sage People* (cloud HR). https://www.sage.com/en-gb/products/sage-people/ Accessed 2026-07-12.
- [21] **Sage** — *Sage 50 Payroll* (native UK payroll). https://www.sage.com/en-gb/products/sage-50-payroll/ Accessed 2026-07-12.
- [22] **Sage** — *Payroll software* (UK range). https://www.sage.com/en-gb/shop/payroll/ Accessed 2026-07-12.
- [23] **Workday** — *Global Payroll* (Global Payroll Cloud / Connect partner network). https://www.workday.com/en-us/products/payroll/global-payroll.html Accessed 2026-07-12.
- [24] **Workday** — *Human Capital Management* (overview). https://www.workday.com/en-us/products/human-capital-management/overview.html Accessed 2026-07-12.
- [25] **BrightPay** — *RTI* (Real Time Information). https://www.brightpay.co.uk/rti/ Accessed 2026-07-12.
- [26] **BrightPay** — *Features*. https://www.brightpay.co.uk/features/ Accessed 2026-07-12.
- [27] **IRIS** — *IRIS Payroll*. https://www.iris.co.uk/products/iris-payroll/ Accessed 2026-07-12.
- [28] **MoorePay** — *Payroll*. https://www.moorepay.co.uk/payroll/ Accessed 2026-07-12.
- [29] **Unit4** — *ERP* (HR / payroll modules). https://www.unit4.com/products/erp Accessed 2026-07-12.
- [30] **EUR-Lex** — *Regulation (EU) 2016/679 (GDPR)*, Chapter V (transfers) and employee-data processing. https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng Accessed 2026-07-12.
- [31] **ICO** — *Right of access* (subject access requests). https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/right-of-access/ Accessed 2026-07-12.
- [32] **ICO** — *Employment* (UK GDPR guidance and resources). https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/employment/ Accessed 2026-07-12.
- [33] **EUR-Lex** — *Directive 2009/38/EC on European Works Councils*. https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32009L0038 Accessed 2026-07-12.

**Analyst & Market Research**

- [34] **MarketDataForecast** — *Europe Cloud ERP Market Size, Share & Growth*. https://www.marketdataforecast.com/market-reports/europe-cloud-erp-market Accessed 2026-07-12.

**Practitioner & User Evidence** — named, link-checkable review platforms.

- [35] **PeerSpot** — *SAP SuccessFactors reviews* (attributed user reviews). https://www.peerspot.com/products/sap-successfactors-reviews Accessed 2026-07-12.
- [36] **PeerSpot** — *Workday reviews*. https://www.peerspot.com/products/workday-reviews Accessed 2026-07-12.
- [37] **PeerSpot** — *Oracle HCM Cloud reviews*. https://www.peerspot.com/products/oracle-hcm-cloud-reviews Accessed 2026-07-12.
- [38] **PeerSpot** — *SAP SuccessFactors Employee Central Payroll reviews*. https://www.peerspot.com/products/sap-successfactors-employee-central-payroll-reviews Accessed 2026-07-12.
- [39] **Sage** — *Knowledgebase: submitting RTI to HMRC (Sage 50 Payroll)*. https://gb-kb.sage.com/portal/app/portlets/results/viewsolution.jsp?solutionid=200427112247941 Accessed 2026-07-12.

**Academic Sources**

No peer-reviewed sources are cited in this edition; quantifying compliance-error
rates in integrated versus native payroll architectures against academic
information-systems research is logged in Open Questions.

**Further Reading**

See the top-level Further Reading section below.

# Further Reading

- HMRC developer materials — *Real Time Information (RTI) API / technical
  specifications* (background on the FPS/EPS submission channel referenced in
  [2][3]).
- The Pensions Regulator — *Detailed guidance for employers* on assessing the
  workforce and ongoing auto-enrolment duties (expands [4]).
- Vendor release-note portals for each HCM/payroll product in the Vendor
  Landscape, for tax-year-by-tax-year statutory updates.

# Related Documents

- `erp-foundations` — ERP core capabilities and gaps; establishes the RTI/payroll
  obligation and the localisation-depth gap this document deepens.
- `erp-finance-close` — finance and period-close; payroll posts labour cost and
  liabilities into the GL and close.
- `erp-inventory-supply-chain` — inventory/supply-chain depth (labour and time
  data intersect where workforce is costed to operations).
- `erp-implementation-tco` — implementation cost/TCO; the HR/payroll integration
  and statutory-maintenance burden feed programme cost.

# Revision History

| Version | Date | Author | Change | Approved By |
|---------|------|--------|--------|-------------|
| 0.1.0 | 2026-07-12 | Research Pipeline (virtual agent) | Initial draft: ERP HR & payroll capabilities and assessed design gaps (UK/EU), deepening erp-foundations on the HCM-vs-payroll split, EU multi-country fragmentation, statutory-change burden, employee-data GDPR and the T&A→payroll seam. | — |
| 1.0.0 | 2026-07-12 | Orchestrator (virtual agent) | Approved under standing auto-approve mandate (Cluster 4, ERP depth); full QA green; independent link re-verification. Frozen in release 0.5.0. | Human reviewer (standing mandate) |
