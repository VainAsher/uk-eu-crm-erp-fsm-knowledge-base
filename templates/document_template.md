---
id: kebab-case-unique-id
title: "Human-Readable Title"
version: 0.1.0
status: draft            # draft | in-review | approved | frozen | superseded
confidence: Medium       # High | Medium | Low  (see confidence rubric below)
category: FSM            # CRM | ERP | FSM | Cross-cutting | Market
topic: "Scheduling & Dispatch"
market: "UK, EU"         # UK | EU | UK, EU | Global
document_type: gap-analysis   # foundation | capability-deep-dive | gap-analysis | comparison | market-context
created: 2026-07-12
updated: 2026-07-12
review_due: 2027-07-12
sources_verified: 2026-07-12
supersedes: null
related: []              # list of related document ids
tags: []
vendors_reviewed: []     # products/vendors examined for this document
---

<!--
  GENRE = analysis / gap study. The cardinal rule of this knowledge base:
  NEVER let a judgement wear the costume of a fact.
    • "Documented Capability" and "User-Reported Pain Points" are the EVIDENCE
      layer — every claim there is cited to a vendor doc, a named review/forum
      thread, an analyst report, or a study, with a working link.
    • "Assessed Design Gaps" is the JUDGEMENT layer — clearly labelled analysis,
      each gap carrying its own confidence rating and pointing back to the
      evidence that supports it.
  Keep the section order below; the QA validator enforces it.

  Confidence rubric (document-level `confidence:` field):
    High   — claims rest on primary vendor documentation and/or multiple
             independent sources; little inference.
    Medium — a mix of documented fact and reasoned synthesis; some gaps inferred.
    Low    — largely analytical/forward-looking, or sources are thin/conflicting.
-->

# Document Control

| Field | Value |
|-------|-------|
| Document ID | kebab-case-unique-id |
| Version | 0.1.0 |
| Status | draft |
| Confidence | Medium |
| Category | FSM |
| Market | UK, EU |
| Owner | Enterprise-Software Research Pipeline |
| Created | 2026-07-12 |
| Updated | 2026-07-12 |
| Review due | 2027-07-12 |
| Vendors reviewed | *e.g. Salesforce Field Service, IFS, Dynamics 365 FS* |

# Executive Summary

Two or three short paragraphs: what this document covers, the state of the
capability in current UK/EU products, and the headline gap(s). State the
document-level confidence and why.

# Key Takeaways

- Bullet the 4–8 most important, decision-useful points.
- Mark each as *(documented)* or *(assessed)* so the reader can tell cited fact
  from analysis at a glance.

# Purpose

Why this document exists and what question it answers for the reader
(a buyer, a product team, or a researcher).

# Scope

What is and is not covered — product families, market (UK/EU), time horizon,
and any deliberate exclusions.

# Definitions

Document-specific terms. Prefer the shared `GLOSSARY.md`; define here only
narrowed or document-specific usages.

# Market Context

The UK/EU market picture for this capability: which vendors compete, buyer
segments (SME vs enterprise), regulatory or sector pressures shaping demand.
Cited.

# Documented Capability

**Evidence layer — cite everything.** What current products actually do in
this area, per vendor where useful. Each claim links to vendor documentation,
release notes, or an authoritative source [1]. Use a comparison table where it
helps. Do not editorialise here — record what is documented.

# Standards & Interoperability

Relevant standards, data formats and integration expectations (e.g. OData/REST,
iCalendar, OpenAPI, ISO/IEC 20022 or sector schemas, SSO/SCIM, security
attestations). What products support, cited [2].

# User-Reported Pain Points

**Evidence layer — cite everything.** Documented user friction: named review
sites (G2, Capterra, Gartner Peer Insights), community forums, support docs,
or analyst findings [3]. Quote or paraphrase with attribution. This is still
evidence, not your opinion — attribute every pain point to a source.

# Assessed Design Gaps

**Judgement layer — label it.** The analytical core. Repeat the block below for
each gap. Use a `##` heading (not `###`) and keep the four bold bullets — the
genre auditor (`scripts/audit_genre.py`) enforces Evidence basis / Confidence /
So what on every gap. Never present a gap as though it were a cited fact.

## Gap 1 — <one-line statement of what current designs miss>

- **Gap:** <the shortfall, in one or two sentences>.
- **Evidence basis:** <which cited Documented-Capability / Pain-Point items above support this> [1][2].
- **Confidence:** <High | Medium | Low>. <one sentence on why — and per the rubric, a gap resting only on evidence-absence or vendor marketing cannot exceed Medium>.
- **So what:** <the practical consequence for a buyer or user>.

## Gap 2 — <…>

- **Gap:** …
- **Evidence basis:** … [n].
- **Confidence:** <High | Medium | Low>. …
- **So what:** …

# Opportunity & Recommendations

Where the gaps point: product opportunities, buyer work-arounds, or design
directions. Clearly forward-looking; keep separate from the evidence.

# Vendor Landscape

A structured comparison of the relevant products for this capability (a table
is usually right). Note the "as-of" date and product versions/editions
examined; capabilities move quickly.

# Data Protection & Compliance Touchpoints

Where this capability intersects UK/EU obligations (UK GDPR / EU GDPR, PECR,
data residency, DORA/NIS2 for regulated buyers, accessibility). Signpost only;
cite the primary obligation where a claim is made.

# Integration & Architecture

How this capability typically fits a customer's stack: integration patterns,
data model, extensibility, offline/edge behaviour, and common failure modes.

# Risks & Caveats

Risks in the analysis itself (source recency, vendor-marketing bias, sample
limits) and risks a buyer should weigh. Honest about what could be wrong.

# Evaluation Criteria

Concrete questions a buyer or product team should ask to test this capability
in a specific product — the practical "how to check" checklist.

# Implementation Checklist

Actionable steps to act on this document (evaluate, pilot, or build).

# Open Questions

What remains unverified or contested, and what would resolve it. Feeds the
research backlog.

# References

Cite every factual claim. Number contiguously from [1]; every number must
resolve here and be cited in the text. Split by class:

**Primary Sources** — vendor documentation, official product/release notes, standards texts, regulator guidance.

- [1] **Vendor / Source name** — *Document title*. URL. Accessed 2026-07-12.

**Analyst & Market Research**

- [2] **Analyst** — *Report title*. URL.

**Practitioner & User Evidence** — named review sites, forums, case studies.

- [3] **Site / Community** — *Thread or review title*. URL.

**Academic Sources**

**Further Reading**

# Further Reading

Non-cited but useful background.

# Related Documents

Links to related knowledge-base documents (by id).

# Revision History

| Version | Date | Author | Change | Approved By |
|---------|------|--------|--------|-------------|
| 0.1.0 | 2026-07-12 | Research Pipeline (virtual agent) | Initial draft. | — |
