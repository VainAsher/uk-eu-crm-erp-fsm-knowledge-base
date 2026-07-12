---
id: erp-implementation-tco
title: "ERP Implementation, Cost & Failure Risk (UK & EU): The Cost-of-Realisation Gap"
version: 1.0.0
status: approved
confidence: Medium
category: ERP
topic: "ERP Implementation, Cost & Failure Risk"
market: "UK, EU"
document_type: gap-analysis
created: 2026-07-12
updated: 2026-07-12
review_due: 2027-07-12
sources_verified: 2026-07-12
supersedes: null
related: [erp-foundations, erp-finance-close, erp-inventory-supply-chain, erp-hr-payroll, market-uk-eu-landscape]
tags: [erp, implementation, tco, total-cost-of-ownership, cost-overrun, project-failure, customisation, upgrade-debt, clean-core, data-migration, change-management, sme, systems-integrator, public-sector-procurement, uk, eu]
vendors_reviewed: [SAP S/4HANA, Oracle Fusion Cloud ERP, Oracle NetSuite, Microsoft Dynamics 365 Finance & Operations, Microsoft Dynamics 365 Business Central, Sage Intacct, Odoo, Unit4]
---

<!--
  GENRE = analysis / gap study, and the most analysis-heavy in the ERP set.
  Evidence layer (Documented Capability, Standards & Interoperability,
  User-Reported Pain Points) is cited to vendor implementation guidance,
  analyst/independent outcome studies and NAMED, DATED case studies/reviews with
  working links. Judgement layer (Assessed Design Gaps, Opportunity &
  Recommendations) is labelled analysis, each gap confidence-rated and pointed
  back to the evidence. Section order is enforced by scripts/validate.py. This is
  the DEEP DIVE beneath erp-foundations' headline finding — that the real ERP gap
  is the cost of REALISATION, not capability — and it develops, not restates, it.
  Confidence discipline: implementation-outcome statistics vary widely by source
  and are frequently vendor/consultancy-produced; each is attributed and rated.
-->

# Document Control

| Field | Value |
|-------|-------|
| Document ID | erp-implementation-tco |
| Version | 1.0.0 |
| Status | approved (frozen in release 0.5.0) |
| Confidence | Medium |
| Category | ERP |
| Market | UK, EU |
| Owner | Enterprise-Software Research Pipeline |
| Created | 2026-07-12 |
| Updated | 2026-07-12 |
| Review due | 2027-07-12 |
| Vendors reviewed | SAP S/4HANA · Oracle Fusion Cloud ERP · Oracle NetSuite · Microsoft Dynamics 365 F&O · Microsoft Dynamics 365 Business Central · Sage Intacct · Odoo · Unit4 |

# Executive Summary

The `erp-foundations` reference concluded that the headline ERP gap in the UK and
EU market is **not capability but the cost of realising it**. This document is
that deep dive. It does not ask *what can ERP do* — the finance-to-payroll core
is mature and well documented — but *why is that capability so hard, slow and
expensive to turn into a working system, and why do a striking number of
programmes overrun or fail outright?*

The evidence is consistent across three independent kinds of source. Vendors'
**own implementation guidance** treats data migration, change management,
training and "clean-core" configuration discipline as first-class, effortful
workstreams — an implicit admission that the software alone does not deliver the
outcome [1][2][3][4][5]. **Independent and analyst outcome research** — most
prominently the McKinsey–Oxford study of 5,400+ large IT projects and the annual
Panorama Consulting ERP Report — finds large IT projects run substantially over
budget while delivering materially less value than predicted, and that a large
share of ERP programmes exceed their budgets and timelines [7][8][9][10]. And a
run of **named, dated public failures** — Birmingham City Council's Oracle
Fusion programme (an ~£19m estimate that is projected to reach ~£216.5m and which
contributed to the council's effective bankruptcy), Lidl's abandoned ~€500m SAP
"eLWIS" project, Hershey's 1999 SAP go-live disaster, Revlon's 2018 SAP-linked
shareholder lawsuits, and Surrey County Council's 68%-over-budget SAP-to-Unit4
migration — shows the failure modes are real, repeatable and vendor-neutral
[11][12][13][14][15][16][17][18][19][20][22].

Document-level confidence is **Medium**. The named failure cases are strongly
corroborated across multiple independent news sources, and the vendor
implementation-guidance facts are primary. But the *statistics* on overrun and
value shortfall vary widely by source and are frequently consultancy- or
survey-produced; each is attributed and should be read as directional, not
precise (see Risks & Caveats). The assessed gaps are analysis, individually
confidence-rated.

# Key Takeaways

- The licence or subscription price is a fraction of the realised cost:
  implementation services commonly run **1–3× the first-year licence** and
  software is often only 20–30% of total spend — a structure that is documented
  by cost guides but rarely on the vendor price list. *(documented)* [23][24]
- Independent research finds large IT projects run **~45% over budget, ~7% over
  schedule and deliver ~56% less value than predicted** (McKinsey–Oxford,
  5,400+ projects); Panorama's ERP-specific surveys repeatedly find a large share
  exceed budget and timeline and realise under half of expected benefits.
  *(documented, attributed)* [7][8][10]
- The **customisation-versus-configuration** choice is the single most
  cost-determining design decision: modifying the core to fit legacy process
  creates upgrade debt, which is exactly why SAP and Microsoft now document
  "clean-core"/configuration-first discipline. *(documented)* [1][5]
- Named public failures repeat the same drivers — over-customisation, data/close
  failures, compressed big-bang timelines, and weak change management/testing —
  across SAP, Oracle and Unit4 and across private and public sectors.
  *(documented)* [11][14][15][18]
- In the UK/EU, realisation depends on a **third-party systems-integrator (SI)
  partner ecosystem**, and public-sector procurement failures (Birmingham,
  Surrey) show SI selection and programme governance dominate the risk.
  *(documented)* [12][14][15]
- The sharpest *assessed* gaps are: implementation-cost opacity; the
  customisation trap and upgrade debt; migration/data-quality underestimation;
  change-management neglect by design; SME over-scoping; and partner-dependency
  risk. *(assessed)*

# Purpose

This document answers, for an ERP buyer, sponsor, product team or researcher:
*why is ERP so expensive and risky to implement, where do the costs and failures
actually come from, and which of those drivers are design choices rather than bad
luck?* It gives the evidence base — cost structure, outcome statistics and named
case studies — and then the assessed gaps that convert that evidence into
selection and governance criteria. It is the realisation-cost companion to
`erp-foundations`; the capability question is answered there.

# Scope

**In scope:** the full lifecycle cost and failure risk of realising an ERP —
implementation cost drivers (licence-versus-services multiple, customisation,
data migration, integration, change management, training), timelines and overrun
rates, failure and abandonment case studies, the customisation-versus-
configuration and upgrade-lock-in decision, the SME "right-sizing" problem, and
the UK/EU dimension (SI partner ecosystems and public-sector procurement).

**Vendors anchored** (SME→enterprise, vendor-neutral): SAP S/4HANA; Oracle
Fusion Cloud ERP and NetSuite; Microsoft Dynamics 365 F&O and Business Central;
Sage Intacct; Odoo; Unit4. Failure cases are used as evidence regardless of
vendor and are not a judgement on the vendor's product quality.

**Out of scope:** the functional capability of each module (see `erp-foundations`
and the planned depth docs); detailed list-pricing; a scored vendor bake-off;
and non-UK/EU jurisdictions except as context. This document deliberately does
**not** publish a single "average ERP cost" figure — the honest finding is that
such figures are wide-ranging and source-dependent (see Risks & Caveats).

**Time horizon / as-of:** outcome studies, cost guides and case-study reporting
verified 2026-07-12; failure cases span 1999–2026 and are dated in the text.

# Definitions

Shared terms live in `GLOSSARY.md`. Usages narrowed for this document:

- **Cost of realisation:** the total spend and effort needed to turn licensed
  ERP capability into a working, adopted system — implementation services, data
  migration, integration, customisation, change management and the upgrade tail —
  as distinct from the licence/subscription fee.
- **Licence-to-services multiple:** the ratio of implementation-services cost to
  first-year software licence/subscription; a common rule of thumb is 1–3× [23].
- **Configuration:** adapting the system within vendor-supported settings and
  parameters. **Customisation:** changing code/objects beyond supported
  extension, which raises upgrade cost and risk [1][5].
- **Clean core:** SAP's principle of keeping the standard core free of
  unsupported modifications so upgrades stay low-cost and low-risk; extensions
  live in sanctioned side-by-side layers [1].
- **Upgrade debt:** the accumulated future cost of re-testing and re-working
  customisations at every release, created by customising the core.
- **Big-bang go-live:** switching the whole organisation to the new ERP at once
  (versus phased/parallel run) — a timing choice implicated in several failures
  [18].
- **Systems integrator (SI):** the third-party consultancy that implements the
  ERP; in the UK/EU the SI partner ecosystem, not the vendor, usually does the
  realisation work.

# Market Context

The UK/EU ERP realisation market is a two-sided one: the **software vendor**
sells the licence, but a separate **SI partner ecosystem** — the vendor's own
professional services plus certified consultancies and resellers — does most of
the implementation. This split is structural and material: Oracle NetSuite, for
example, documents that full multi-book accounting must be implemented by
NetSuite Professional Services or an authorised partner, i.e. capability is
gated behind paid services [6]. The realisation spend therefore flows largely to
the partner, not the vendor, and the buyer contracts two relationships.

Buyer segments face different versions of the same problem. Large and enterprise
buyers run multi-year programmes where duration itself compounds risk. The
UK/EU **public sector** is a distinctive and heavily-documented subsegment:
procurement runs through frameworks (e.g. Crown Commercial Service vehicles) and
the resulting programmes are subject to public reporting, which is why councils'
ERP difficulties are unusually well evidenced. Birmingham City Council's Oracle
Fusion finance/HR programme is the landmark case — an estimate that began near
£19m is reported to be heading for roughly £216.5m by 2026, and the failure to
produce auditable accounts contributed to the council issuing a section 114
("effective bankruptcy") notice [13][22]. Surrey County Council's replacement of
an ageing SAP system with Unit4 came in 68% over budget and 18 months late, with
serious payroll failures at go-live [15]. At the **SME** end the market sells
"right-sized" ERP, yet buyers frequently inherit enterprise-shaped
implementation effort — the core tension this document assesses.

Two independent bodies of outcome research frame demand. Panorama Consulting's
annual ERP Report — a practitioner survey — repeatedly finds that a large share
of organisations exceed budget and timeline and realise under half of expected
benefits [7][8][9]. The McKinsey–Oxford study of 5,400+ large IT projects
(initial budget >$15m) found them running on average ~45% over budget and ~7%
over schedule while delivering ~56% less value than predicted [10]. These figures
differ in method and precision (see Risks & Caveats) but point the same way.

# Documented Capability

**Evidence layer — cited.** Here, "documented capability" means the documented
*facts of ERP implementation*: what vendor implementation guidance prescribes,
what independent/analyst outcome studies measure, and how the cost is structured.

**Implementation is a documented discipline, not a switch-on.** Microsoft
publishes a detailed Dynamics 365 implementation methodology — "Success by
Design" — that treats solution architecture, data management and change
management as distinct, planned workstreams [2]. Its guidance devotes dedicated
material to **data migration** as a first-class effort with quality, mapping and
reconciliation risk [3], to a **training strategy** as a required deliverable
[4], and to building a **process-focused solution** that favours standard
functionality over customisation [5]. SAP publishes an equivalent discipline
under the **clean-core** principle: keep the standard core free of unsupported
modifications, and place extensions in sanctioned layers, precisely so that
upgrades remain low-cost and low-risk [1]. That vendors document these as major
workstreams is itself evidence that the software does not deliver the outcome
unaided.

**Capability is gated behind paid services.** Oracle documents that full
NetSuite multi-book accounting requires NetSuite Professional Services or an
authorised partner to implement [6] — a concrete example of realisation cost that
is separate from, and additional to, the licence.

**The cost structure is licence-plus-a-multiple.** Independent cost guides
converge on a consistent shape: implementation services typically run **1–3×**
the first-year software licence/subscription, and software licensing is often
only **20–30%** of total programme cost, with the balance in services,
migration, integration and change [23][24]. (These are consultancy-published
figures — see Risks & Caveats — but they agree across independent sources.)

**Outcome studies quantify the overrun.** The McKinsey–Oxford research on 5,400+
large IT projects reports averages of ~45% over budget, ~7% over schedule and
~56% below predicted value, and finds that overrun risk rises with duration —
every additional year of schedule adds materially to cost overrun [10].
Panorama's ERP Report, a recurring practitioner survey, reports that a large
share of organisations exceed budget and planned timeline and that a majority
realise less than half of the benefits they expected — with expanded scope and
underestimated resourcing among the leading causes [7][8][9].

**Cost-driver summary (as-of 2026-07-12):**

| Cost / risk driver | What the evidence documents | Source class |
|--------------------|-----------------------------|--------------|
| Licence vs services multiple | Services ~1–3× first-year licence; software ~20–30% of total | Consultancy cost guides [23][24] |
| Customisation vs configuration | Vendors prescribe configuration/clean-core; customisation creates upgrade debt | Primary vendor guidance [1][5] |
| Data migration | Documented as a first-class workstream with quality/reconciliation risk | Primary vendor guidance [3] |
| Change management & training | Documented required deliverables | Primary vendor guidance [2][4] |
| Services gating | Some capability requires vendor/partner professional services | Primary vendor doc [6] |
| Programme overrun | ~45% over budget / ~56% value shortfall (large IT); large share of ERP over budget/time | Analyst/independent [7][8][10] |

Where a figure is consultancy- or survey-sourced it is labelled as such; this is
central to the gap analysis and to the confidence ratings below.

# Standards & Interoperability

Unlike a capability document, the relevant "standards" here are
**implementation-methodology and governance** frameworks rather than data
formats. Two are vendor-published and citable: Microsoft's **Success by Design**
methodology, which standardises the review workstreams (solution architecture,
data management, change management, testing) across a Dynamics 365 programme
[2][3][4], and SAP's **clean-core** standard for keeping the core upgrade-safe
[1]. Both encode the same interoperability-adjacent discipline: extend through
sanctioned, upgrade-safe layers rather than modifying the core, so that the
system remains updatable as UK/EU statutory requirements move (MTD, ViDA — see
`erp-foundations`). Broader project-delivery standards (PMI/PRINCE2/ISO 21500
programme management) apply but are not vendor-specific and are not evidenced
here; buyers should treat the vendor methodology as the minimum, not the whole,
of governance.

# User-Reported Pain Points

**Evidence layer — attributed.** These are named, dated practitioner accounts and
documented failure cases of cost overrun and realisation pain. Where a specific
reviewer or figure matters, verify on the source page (see Risks & Caveats).

- **Birmingham City Council — over-customised Oracle Fusion (public sector, UK,
  2020–2026).** Reporting documents an implementation whose cost rose from an
  early ~£19m estimate through ~£38m and beyond, now projected toward ~£216.5m by
  2026; a documented driver was the decision to heavily modify the standard
  Oracle Fusion system rather than adopt its out-of-the-box processes, and the
  system's inability to produce auditable accounts or reliably detect fraud
  contributed to the council's section 114 notice [12][13][14][22].
- **Lidl — abandoned SAP "eLWIS" (retail, EU, 2011–2018).** After roughly seven
  years and a reported ~€500m (originally scoped near €200m), Lidl scrapped the
  SAP rollout and reverted to its legacy system; commentary attributes the
  collapse in significant part to a customisation conflict over inventory
  valuation, where Lidl sought to preserve its own logic rather than adopt SAP's
  standard [11][16][17].
- **Hershey — compressed big-bang go-live (manufacturing/CPG, 1999).** Hershey
  deployed SAP R/3 with companion systems on a compressed timeline and went live
  just before its peak Halloween season; despite holding inventory it could not
  fulfil roughly $100m of orders, with a material quarterly profit hit —
  attributed to abbreviated testing and a big-bang cutover at the worst possible
  time [18].
- **Revlon — SAP go-live disruption and shareholder suits (CPG, US, 2018–2019).**
  A 2018 SAP go-live disrupted shipments (reporting cites ~$64m of affected net
  sales), the company disclosed a material weakness in internal controls, and
  shareholders filed class-action suits in 2019 alleging the ERP problems were
  inadequately disclosed [19][20].
- **Surrey County Council — SAP-to-Unit4 migration (public sector, UK, 2021–
  2023).** The programme ran ~68% over its original budget and went live ~18
  months late, with post-go-live payroll failures leaving some staff unpaid or
  underpaid — attributed in part to an unrealistic initial timeline and
  governance gaps [15].
- **Cross-vendor overrun signal.** Panorama's ERP outcome research reports a
  large share of organisations exceeding budget and timeline and realising under
  half of expected benefits, with scope expansion and resourcing gaps as leading
  causes [7][8].
- **Consultant dependence and configuration effort (SAP S/4HANA).** Attributed
  user reviews aggregated on PeerSpot repeatedly cite complex, time-consuming
  implementation, a steep learning curve and dependence on experienced
  consultants [21].

# Assessed Design Gaps

**Judgement layer — labelled analysis, not cited fact.** Each gap states its
evidence basis and its own confidence. These are the *design* choices — by
vendors, by the market's cost model, and by the way programmes are scoped — that
drive cost and failure.

## Gap 1 — Implementation-cost opacity

- **Gap:** The headline number a buyer evaluates (the licence/subscription) is a
  minority of the true cost, but the dominant cost — services, migration,
  integration, change — is neither on the price list nor uniformly disclosed,
  leaving buyers to under-budget by design.
- **Evidence basis:** Independent cost guides put services at 1–3× licence and
  software at only 20–30% of total [23][24]; vendors gate some capability behind
  paid professional services [6]; outcome research shows widespread overruns
  [7][8][10].
- **Confidence:** Medium-High. The ratio figures are consultancy-sourced, but
  they agree across independent guides and are corroborated by the vendor
  services-gating pattern and by overrun research.
- **So what:** Buyers should model total cost of realisation (services +
  migration + integration + change + the upgrade tail), not the licence, and
  require the SI to quote each workstream separately before signing.

## Gap 2 — The customisation trap and upgrade debt

- **Gap:** Suites are flexible enough to be modified to fit legacy processes, but
  doing so creates upgrade debt and is the most common thread in catastrophic
  failures — the very reason vendors now preach configuration and "clean core".
- **Evidence basis:** SAP documents clean-core discipline and Microsoft
  process-focused/standard-first design precisely to avoid this [1][5]; Lidl's
  abandonment turned on a customisation conflict over inventory valuation
  [11][16]; Birmingham's over-modification of standard Oracle Fusion is a
  documented driver of its overrun [12][14].
- **Confidence:** Medium-High. Supported by vendors' own guidance *and* multiple
  named failures; severity varies by product and edition.
- **So what:** Treat "adopt-standard vs modify" as the highest-leverage decision;
  price the upgrade tail of every customisation and prefer upgrade-safe
  extension over core modification.

## Gap 3 — Migration and data-quality underestimation

- **Gap:** Data migration is a documented, effortful workstream, yet it is
  routinely under-scoped, and poor legacy-data quality surfaces late — after
  cutover — as an inability to close, report or control.
- **Evidence basis:** Vendors document migration as a first-class workstream with
  quality/reconciliation risk [3]; Birmingham's post-go-live inability to produce
  auditable accounts and detect fraud is the archetype of migration/controls
  failure [12][22].
- **Confidence:** Medium. The vendor-documented workstream and the Birmingham
  outcome are solid; the general claim that migration is *systematically*
  under-scoped is an assessment from case pattern.
- **So what:** Budget migration and data-cleansing as their own workstream with
  reconciliation gates; do not treat legacy data as "lift and shift".

## Gap 4 — Change-management neglect by design

- **Gap:** Vendors document change management and training as required
  deliverables, but because they sit at the end of the plan and carry no licence
  revenue, they are the first budget casualty — and people/process failure, not
  software failure, then sinks the go-live.
- **Evidence basis:** Vendors document OCM and training as deliverables [2][4];
  Hershey's abbreviated testing/training and big-bang timing, and Surrey's
  post-go-live payroll chaos, are people/process failures more than code failures
  [15][18].
- **Confidence:** Medium. Strong case signal; individual root-cause attributions
  in press coverage should be verified before quotation.
- **So what:** Fund and schedule change management and testing as protected
  workstreams; treat a compressed cutover before a peak period as a red flag.

## Gap 5 — SME over-scoping (the right-sizing problem)

- **Gap:** SMEs are sold "right-sized" ERP but frequently buy enterprise-shaped
  suites and inherit enterprise-shaped implementation effort, consultant
  dependence and duration — where duration itself compounds overrun risk.
- **Evidence basis:** McKinsey–Oxford shows overrun risk rising with duration
  [10]; capability gated behind professional services raises the SME's effective
  cost [6]; SAP reviewers cite consultant dependence and steep learning curves
  even where the intent is standardisation [21].
- **Confidence:** Medium. The mechanism is well-reasoned and partly evidenced,
  but the strongest named cases skew large/public-sector; direct SME failure data
  is thinner.
- **So what:** SME buyers should weight time-to-value, in-house administrability
  and fixed-scope implementation packages heavily, and resist scope creep toward
  enterprise features they will not staff.

## Gap 6 — Partner-dependency risk (the UK/EU realisation layer)

- **Gap:** In the UK/EU the SI partner — not the vendor — does the realisation,
  so SI selection, contracting and programme governance become the dominant risk,
  and a mismatch there defeats even a capable product.
- **Evidence basis:** Realisation capability is documented as gated behind
  vendor/partner services [6]; Birmingham and Surrey are documented as SI/
  governance failures as much as product failures [12][14][15].
- **Confidence:** Medium. Well-supported by the public-sector cases; the private-
  sector equivalent is less publicly documented.
- **So what:** Evaluate the SI and the governance model as rigorously as the
  software; require named team, fixed-scope milestones and independent assurance,
  especially under public-procurement rules.

# Opportunity & Recommendations

**Forward-looking — kept separate from the evidence.**

- **Transparent realisation pricing as a differentiator.** A vendor/SI that
  publishes a credible total-cost-of-realisation model — services, migration,
  integration and the upgrade tail, not just licence — directly attacks Gap 1 and
  would earn buyer trust in a market conditioned to hidden cost [23][24].
- **Upgrade-safe extensibility over customisation.** Products and SIs that make
  clean-core/configuration-first genuinely sufficient for real UK/EU processes
  (rather than forcing modification) attack Gap 2 at source [1][5]; buyers should
  reward demonstrable upgrade-safe extension in scoring.
- **Migration and change as protected, funded workstreams.** Ring-fencing data
  migration, testing and change management — the workstreams that carry no
  licence revenue and are cut first — is the cheapest available insurance against
  Gaps 3 and 4 [2][3][4].
- **Fixed-scope SME packages.** Opinionated, fixed-scope, time-boxed
  implementations with strong defaults would narrow Gap 5; SME buyers can work
  around the gap today by favouring products and partners that offer them.
- **SI assurance for UK/EU public procurement.** Independent programme assurance
  and phased (not big-bang) cutover would have surfaced the Birmingham and Surrey
  failures earlier and is the practical mitigation for Gap 6 [12][15].

# Vendor Landscape

Realisation-cost posture of the anchored suites (as-of 2026-07-12; a view of
*how the product is implemented*, not a functional score). Vendor-neutral: a
named failure on a platform is not a verdict on the product.

| Vendor / product | Typical realisation route | Documented cost/risk note |
|------------------|---------------------------|---------------------------|
| SAP S/4HANA | SI-led; SAP Activate + clean-core discipline [1] | Clean-core reduces upgrade debt; reviewers cite consultant dependence [21]; failure cases (Lidl, Hershey, Revlon) are customisation/timing-driven [11][18][19] |
| Oracle Fusion Cloud ERP | SI/partner-led cloud programme | Birmingham shows over-customisation of standard Fusion as an overrun driver [12][14] |
| Oracle NetSuite | NetSuite Professional Services or partner | Some capability (multi-book) gated behind paid services [6] |
| MS Dynamics 365 F&O / BC | Partner-led; Success by Design methodology [2] | Documented migration/change/training workstreams [3][4]; methodology mitigates but does not remove effort |
| Sage Intacct | Partner/VAR-led | Cloud-financials scope narrows programme size vs full ERP (assessed) |
| Odoo | Self-serve to partner-led | Modular/open-core can lower entry cost but shifts effort to integration/config (assessed) |
| Unit4 | SI-led, services/public-sector focus | Surrey SAP→Unit4 migration ran 68% over budget, 18 months late [15] |

The two right-hand columns mix documented facts (cited) with clearly-flagged
assessments; no uncited cell is presented as fact.

# Data Protection & Compliance Touchpoints

Implementation itself is a data-protection event. **Data migration** moves large
volumes of personal data (payroll, HR, customer, supplier) between systems, so
UK/EU GDPR principles — lawful basis, minimisation, accuracy and security — apply
to the migration project, not only to the live system; vendors document
migration as a controlled workstream [3], but the *controller's* obligations sit
with the buyer. Where an SI or vendor processes personal data during
implementation they are a **processor**, requiring Article 28 processor terms.
For UK/EU public-sector programmes there are additional layers: procurement rules
(fair, transparent competition), the public-audit obligation (Birmingham's
inability to produce auditable accounts was itself the compliance failure that
triggered a section 114 notice) [12][22], and statutory reporting continuity —
a failed cutover must not break MTD/RTI/ViDA obligations (see `erp-foundations`).
Migration and go-live are therefore compliance events a DPO must sign off, not
purely technical milestones.

# Integration & Architecture

Integration is one of the largest hidden realisation costs. An ERP rarely lives
alone: it must exchange master data and transactions with CRM, FSM, e-commerce,
banking and statutory-filing endpoints, and each connection is a bespoke,
separately-maintained artefact. The architectural decision that most determines
long-run cost is the **extensibility model**: modifying the core (creating
upgrade debt) versus extending through sanctioned, upgrade-safe layers — the SAP
clean-core and Microsoft process-focused patterns [1][5]. Common realisation
failure modes are architectural: (a) **over-customisation** of the standard core,
which turns every upgrade into a re-test project (Lidl, Birmingham [11][12]); (b)
**migration/reconciliation gaps**, where legacy data does not reconcile in the
new model and the close breaks (Birmingham [12][22]); (c) **big-bang cutover**
that removes the fallback of a phased/parallel run at the moment of peak load
(Hershey [18]); and (d) **integration sprawl**, where each connected system needs
ongoing bespoke maintenance. Architecturally, the cheapest ERP to *run* is the
one whose core stays standard and whose differentiation lives in upgrade-safe
extensions and well-governed integrations.

# Risks & Caveats

- **Statistics are contested and often self-interested.** Implementation-outcome
  and cost-ratio figures vary widely by source and method. Panorama's numbers are
  a **consultancy practitioner survey** [7][8][9]; the McKinsey–Oxford averages
  come from a 2012 study of *large* IT projects (>$15m) and may not generalise to
  SME ERP [10]; the licence-to-services multiples are from **consultancy cost
  guides** [23][24]. Each is attributed and should be read as directional. This
  document deliberately publishes no single "average ERP cost".
- **Case-study sourcing.** The named failures are corroborated across multiple
  independent news outlets (Computer Weekly, The Register, CIO, TechTarget,
  consultancy.uk, DataCenterDynamics) and specialist case-study write-ups, but
  press coverage can simplify root causes and figures evolve as investigations
  report; specific numbers (e.g. Birmingham's final total) are projections that
  should be re-verified [12][13][14][22].
- **Survivorship and selection bias.** Public failures are visible precisely
  because they are large or public-sector; successful and SME implementations are
  under-reported, which may overstate the failure rate and understate the "boring
  success" case.
- **Vendor-neutrality caveat.** Failures on SAP, Oracle and Unit4 platforms
  reflect programme and customisation decisions, not necessarily product defects;
  no vendor here is judged inferior on the basis of a cited case.
- **Recency and archival links.** One key source (McKinsey–Oxford) is cited via an
  Internet Archive snapshot because the live page bot-blocks automated checkers;
  the snapshot should be eyeballed periodically [10].
- **Gap subjectivity.** The Assessed Design Gaps are analysis; reasonable analysts
  could weight the same evidence differently, hence the per-gap confidence
  ratings.

# Evaluation Criteria

Practical questions to test realisation cost and risk for a specific product/SI:

- What is the **total cost of realisation** — services, migration, integration,
  change management and the upgrade tail — expressed as a multiple of the
  licence, and will the SI quote each workstream separately? [23][24]
- Which required capabilities are **gated behind professional services**, and at
  what cost? [6]
- What is the **customisation posture** — can real UK/EU processes be met by
  configuration/clean-core, or is core modification required, and what is the
  documented upgrade cost of each customisation? [1][5]
- How is **data migration** scoped — as its own workstream with quality and
  reconciliation gates, or as "lift and shift"? [3]
- Are **change management and training** funded and scheduled as protected
  deliverables, and is the cutover phased rather than big-bang before a peak
  period? [2][4][18]
- Who is the **SI**, what is the named team and governance model, and (for public
  sector) what independent assurance applies? [12][15]

# Implementation Checklist

- Build a total-cost-of-realisation model before shortlisting; treat the licence
  as a minority line item. [23][24]
- Decide and document the adopt-standard-vs-customise boundary up front, and
  price the upgrade tail of any customisation. [1][5]
- Scope data migration and cleansing as a funded workstream with reconciliation
  gates and a DPO sign-off. [3]
- Ring-fence change management, training and testing; forbid a big-bang cutover
  before a peak trading/statutory period. [2][4][18]
- Select and contract the SI as rigorously as the software: named team,
  fixed-scope milestones, and (public sector) independent assurance. [12][15]
- Prefer phased/parallel go-live and confirm statutory reporting (MTD/RTI/ViDA)
  continuity through cutover. [22]

# Open Questions

- What are current, quantified UK/EU ERP realisation-cost and duration benchmarks
  by segment and vendor? (Panorama data is global/aggregate and survey-based;
  McKinsey is large-project and dated.) [7][10]
- How much of the licence-to-services multiple is genuinely irreducible versus a
  function of over-customisation? (No independent controlled study cited.)
  [1][23]
- Do peer-reviewed information-systems studies corroborate the customisation→
  upgrade-debt and change-management→failure links beyond case evidence? (No
  academic source cited in this edition.)
- What is the SME-specific failure/overrun rate, as opposed to the large/public-
  sector cases that dominate the public record? [10][21]
- How do the newer "clean-core"/RISE and Success-by-Design disciplines change
  realised outcomes in practice, with post-2023 data? [1][2]

# References

Every factual claim above is cited. Numbering is contiguous from [1]; each number
resolves here and is cited in the text. Sources are classified; several outcome
and cost figures are consultancy/survey-produced and flagged as such in the text.

**Primary Sources** — vendor implementation guidance, methodology and product documentation.

- [1] **SAP** — *Clean Core* (concept and guidance, SAP Help Portal). https://help.sap.com/docs/clean-core Accessed 2026-07-12.
- [2] **Microsoft Learn** — *Dynamics 365 Implementation Guide: Success by Design (overview)*. https://learn.microsoft.com/en-us/dynamics365/guidance/implementation-guide/overview Accessed 2026-07-12.
- [3] **Microsoft Learn** — *Implementation Guide: Data management (migration)*. https://learn.microsoft.com/en-us/dynamics365/guidance/implementation-guide/data-management Accessed 2026-07-12.
- [4] **Microsoft Learn** — *Implementation Guide: Training strategy*. https://learn.microsoft.com/en-us/dynamics365/guidance/implementation-guide/training-strategy Accessed 2026-07-12.
- [5] **Microsoft Learn** — *Implementation Guide: Build a process-focused solution (standard vs customisation)*. https://learn.microsoft.com/en-us/dynamics365/guidance/implementation-guide/process-focused-solution Accessed 2026-07-12.
- [6] **Oracle** — *NetSuite Applications Suite: Using Multi-Book Accounting* (OneWorld / Professional Services requirement). https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/chapter_3831569045.html Accessed 2026-07-12.

**Analyst & Market Research**

- [7] **Panorama Consulting Group** — *2024 ERP Report* (PDF). https://4439340.fs1.hubspotusercontent-na1.net/hubfs/4439340/Reports/ERP%20Report/2024-erp-report-panorama-consulting-group.pdf Accessed 2026-07-12.
- [8] **Panorama Consulting Group** — *Latest study of ERP implementation outcomes across the globe* (press release). https://www.panorama-consulting.com/panorama-consulting-group-releases-latest-study-of-erp-implementation-outcomes-across-the-globe/ Accessed 2026-07-12.
- [9] **Panorama Consulting Group** — *ERP Report* (resource center). https://www.panorama-consulting.com/resource-center/erp-report/ Accessed 2026-07-12.
- [10] **McKinsey & Company / University of Oxford** — *Delivering large-scale IT projects on time, on budget, and on value* (Business Technology Office, Oct 2012; via Internet Archive). https://web.archive.org/web/2023/https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/delivering-large-scale-it-projects-on-time-on-budget-and-on-value Accessed 2026-07-12.
- [11] **Panorama Consulting Group** — *The Lidl SAP ERP System Project Failure* (case study). https://www.panorama-consulting.com/lidl-erp-failure/ Accessed 2026-07-12.

**Practitioner & User Evidence** — named, dated news reporting, case studies and review platforms.

- [12] **Computer Weekly** — *Birmingham City Council's Oracle implementation explained: what went wrong?* https://www.computerweekly.com/news/366572935/Birmingham-City-Councils-Oracle-implementation-explained-What-went-wrong Accessed 2026-07-12.
- [13] **The Register** — *Birmingham council faces £216.5M loss over Oracle debacle* (20 Aug 2024). https://www.theregister.com/2024/08/20/birmingham_oracle_cost/ Accessed 2026-07-12.
- [14] **CIO** — *How Birmingham's $48M Oracle ERP project turned into an epic failure*. https://www.cio.com/article/3830277/how-birminghams-48m-oracle-erp-project-turned-into-an-epic-failure.html Accessed 2026-07-12.
- [15] **The Register** — *Council blasted for 'inept management' of £1bn ERP project* (Surrey County Council; 10 Feb 2022). https://www.theregister.com/2022/02/10/surrey_county_council_sap_erp/ Accessed 2026-07-12.
- [16] **Consultancy.uk** — *Lidl cancels SAP introduction having sunk €500 million into it*. https://www.consultancy.uk/news/18243/lidl-cancels-sap-introduction-having-sunk-500-million-into-it Accessed 2026-07-12.
- [17] **Henrico Dolfing** — *Case Study 12: Lidl's €500 Million SAP Debacle*. https://www.henricodolfing.ch/en/case-study-12-lidls-e500-million-sap-debacle/ Accessed 2026-07-12.
- [18] **CIO** — *Supply Chain Management: Hershey's Bittersweet Lesson*. https://www.cio.com/article/270245/supply-chain-management-supply-chain-hershey-s-bittersweet-lesson.html Accessed 2026-07-12.
- [19] **Computer Weekly** — *SAP disruption leads to Revlon class action lawsuit*. https://www.computerweekly.com/news/252464278/SAP-disruption-leads-to-Revlon-class-action-lawsuit Accessed 2026-07-12.
- [20] **TechTarget** — *Revlon SAP ERP problems result in rare investor lawsuit*. https://www.techtarget.com/searcherp/news/252464165/Revlon-SAP-ERP-problems-result-in-rare-investor-lawsuit Accessed 2026-07-12.
- [21] **PeerSpot** — *SAP S/4HANA reviews* (attributed user reviews). https://www.peerspot.com/products/sap-s-4hana-reviews Accessed 2026-07-12.
- [22] **DataCenterDynamics** — *Total cost of Birmingham City's Oracle system failure to reach £216.5m by 2026 – report*. https://www.datacenterdynamics.com/en/news/total-cost-of-birmingham-citys-oracle-system-failure-to-reach-2165m-by-2026-report/ Accessed 2026-07-12.
- [23] **Rand Group** — *How much does ERP cost? Pricing, implementation and hidden costs explained* (implementation-to-licence ratios). https://www.randgroup.com/insights/services/evaluation-selection/how-much-does-erp-cost-pricing-implementation-and-hidden-costs-explained/ Accessed 2026-07-12.
- [24] **ERP Research** — *ERP Implementation Cost Breakdown 2026*. https://www.erpresearch.com/en-us/erp-implementation-cost-breakdown Accessed 2026-07-12.

**Academic Sources**

No peer-reviewed sources are cited in this edition; corroborating the
customisation→upgrade-debt and change-management→failure links against academic
information-systems research is logged in Open Questions.

**Further Reading**

See the top-level Further Reading section below.

# Further Reading

- Standish Group — *CHAOS Report* series (long-running IT-project success/failure
  benchmarking; frequently cited, method debated).
- Bent Flyvbjerg — research on "black swan" IT projects and reference-class
  forecasting (academic background to the overrun findings in [10]).
- SAP — *SAP Activate* methodology portal (implementation phases behind the
  clean-core discipline in [1]).
- Vendor implementation-partner directories (SI ecosystem context for Gap 6).

# Related Documents

- `erp-foundations` — parent reference; established the cost-of-realisation
  thesis this document develops (this is the deep dive beneath its headline gap).
- `market-uk-eu-landscape` — UK/EU market structure, including the SI partner
  ecosystem and public-sector procurement context for Gap 6.
- `erp-finance-close` *(planned)* — where migration/reconciliation failures
  surface as broken period-close.
- `erp-inventory-supply-chain` *(planned)* — the domain of the Lidl inventory-
  valuation customisation failure.
- `erp-hr-payroll` *(planned)* — the domain of the Surrey/Birmingham payroll
  go-live failures.

# Revision History

| Version | Date | Author | Change | Approved By |
|---------|------|--------|--------|-------------|
| 0.1.0 | 2026-07-12 | Research Pipeline (virtual agent) | Initial draft: ERP implementation, cost & failure-risk gap analysis (UK/EU) — the cost-of-realisation deep dive beneath erp-foundations. | — |
| 1.0.0 | 2026-07-12 | Orchestrator (virtual agent) | Approved under standing auto-approve mandate (Cluster 4, ERP depth); full QA green; independent link re-verification. Frozen in release 0.5.0. | Human reviewer (standing mandate) |
