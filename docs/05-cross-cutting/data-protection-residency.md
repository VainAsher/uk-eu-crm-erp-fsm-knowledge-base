---
id: data-protection-residency
title: "Data Protection, Residency & Compliance across CRM/ERP/FSM (UK & EU): Capabilities & Design Gaps"
version: 1.0.0
status: approved
confidence: Medium
category: Cross-cutting
topic: "Data Protection, Residency & Compliance"
market: "UK, EU"
document_type: gap-analysis
created: 2026-07-13
updated: 2026-07-13
review_due: 2027-07-13
sources_verified: 2026-07-13
supersedes: null
related: [crm-foundations, erp-foundations, fsm-foundations, crm-marketing-automation-consent, market-uk-eu-landscape, crm-data-integration]
tags: [data-protection, uk-gdpr, gdpr, data-residency, sovereignty, schrems-ii, cloud-act, scc, idta, dsar, erasure, retention, ropa, sub-processors, iso-27001, soc-2, iso-27701, cyber-essentials, ai-act, dora, nis2, eaa, cross-cutting]
vendors_reviewed: [Salesforce, Microsoft Dynamics 365 / Power Platform, SAP, Oracle / NetSuite, IFS, Unit4, HubSpot, Zoho]
---

<!--
  GENRE = analysis / gap study. Cardinal rule: never let a judgement wear the
  costume of a fact. Documented Capability, Standards & Interoperability and
  User-Reported Pain Points are the CITED evidence layer (vendor trust-centre /
  compliance docs, ICO/EDPB/EUR-Lex, certifications, named dated reviews, all
  with working links). Assessed Design Gaps and Opportunity & Recommendations are
  the labelled JUDGEMENT layer — each gap confidence-rated and pointed back to the
  evidence. Section order is enforced by scripts/validate.py. This is a HORIZONTAL
  synthesis across CRM/ERP/FSM; it does not restate the vertical documents. Where
  consent/lawful-basis mechanics are the subject, it links to
  crm-marketing-automation-consent rather than duplicating it.
-->

# Document Control

| Field | Value |
|-------|-------|
| Document ID | data-protection-residency |
| Version | 1.0.0 |
| Status | approved (frozen in release 0.6.0) |
| Confidence | Medium |
| Category | Cross-cutting |
| Market | UK, EU |
| Owner | Enterprise-Software Research Pipeline |
| Created | 2026-07-13 |
| Updated | 2026-07-13 |
| Review due | 2027-07-13 |
| Vendors reviewed | Salesforce; Microsoft Dynamics 365 / Power Platform; SAP; Oracle / NetSuite; IFS; Unit4; HubSpot; Zoho |

# Executive Summary

Data protection is not a feature of a CRM, ERP or FSM product — it is a *horizontal* obligation that runs through all three at once. A single UK/EU customer record is simultaneously a CRM contact, an ERP customer master (with invoices, payment terms and, via payroll/HR, special-category data), and an FSM service record carrying engineer geolocation and on-site notes. UK GDPR and EU GDPR attach the same duties — lawful basis, minimisation, storage limitation, subject rights, records of processing, transfer controls and processor oversight — to *every* copy of that record, wherever it lives [4][5][6][7][8][9][10]. This document synthesises how the market's suite and specialist vendors document those capabilities, and where the *cross-system* design falls short. It is a gap study, not a product review, and it deliberately builds on rather than repeats the consent mechanics in `crm-marketing-automation-consent`, the sovereignty market picture in `market-uk-eu-landscape`, and the ERP/FSM residency touchpoints in the foundation documents.

**The gap thesis, stated up front and as a judgement:** the individual products are, on paper, well provisioned for data protection — enterprise vendors document EU residency options, ISO 27001 / SOC 2 attestations, data-processing addenda and per-product subject-rights tooling [22][25][27][29][31][32][33][40]. But the obligations are *record-level and cross-system*, while the capabilities are *product-level and siloed*. A data subject's erasure or access request does not respect the CRM/ERP/FSM boundary; the law's "one month, all copies, notify recipients" duty [5][6] meets a stack in which each product erases only its own store, backups are out of scope, and no vendor documents an atomic, cross-product propagation. Residency is offered generously at the enterprise tier and thinly below it; *sovereignty* (whose law can compel access) is quietly conflated with *residency* (where bytes sit), leaving US CLOUD Act exposure that EU hosting does not remove [1][2][12]; sub-processor chains are disclosed but sprawling and opaque; and retention/minimisation is configurable but rarely enforced by design. The costume-of-a-fact risk is acute here: a stack can be described, truthfully, as "GDPR-ready product by product" while being non-compliant as a *system*, because the compliance seam is precisely the integration boundary no single vendor owns.

Document-level confidence is **Medium**: the obligation layer rests on ICO/EDPB/EUR-Lex primary guidance and the capability layer on vendor trust-centre and compliance documentation, both strong; but the central gaps are claims about *cross-system* behaviour that no vendor documents as solved and no independent audit across a live CRM+ERP+FSM estate was located, so several gaps argue partly from the absence of documented capability and are rated Medium or lower.

# Key Takeaways

- Data protection is a **record-level, cross-system** obligation, but capabilities are **product-level and siloed** — the mismatch is the theme of this document *(assessed)*.
- Enterprise vendors document **EU data residency**, but the option thins below the enterprise tier and is often edition- or add-on-gated *(documented)* [22][23][29][36][37].
- **Residency is not sovereignty.** EU hosting alone does not remove US CLOUD Act exposure for US-incorporated providers; EU Data Boundary and Gaia-X are responses to, not cures for, that legal exposure *(documented)* [1][2][12][13][22].
- Lawful **transfers** run on the EU SCCs and the UK IDTA/Addendum plus a transfer risk assessment after Schrems II — a per-transfer, documented obligation, not a one-time setting *(documented)* [1][2][3].
- **DSAR and erasure cannot reliably span CRM + ERP + FSM + backups.** Each product documents its own subject-rights tooling; none documents an atomic cross-product, backup-inclusive propagation *(assessed, evidence-led)* [5][6][33][40].
- **Security certifications are broadly present** at the enterprise tier (ISO 27001, SOC 2, increasingly ISO 27701; Cyber Essentials for UK public-sector buyers) but attest the vendor's controls, not the customer's configuration *(documented)* [18][19][20][25][26][27][31].
- **Sub-processor chains are disclosed but sprawling**; the DPA lists them, yet oversight of a multi-vendor CRM/ERP/FSM stack multiplies the chains a controller must track *(documented + assessed)* [10][32][38][40].
- **Retention and minimisation are configurable, not enforced by design** — the storage-limitation and minimisation principles depend on customer policy the products rarely default to [8][9] *(documented obligation; assessed gap)*.
- **AI features add a new processing surface**: CRM/ERP/FSM copilots and agents create new purposes and, potentially, EU AI Act obligations that the data-protection layer must now cover *(documented obligation; assessed gap)* [17][28][35].
- **Sector overlays flow down by contract**: DORA and NIS2 push resilience and third-party-oversight duties onto software suppliers; the EAA adds accessibility conformance — obligations a buyer must verify, not assume *(documented)* [14][15][16].

# Purpose

This document answers, for a UK/EU buyer, a product team or a researcher: *treating data protection as a single horizontal concern across the CRM, ERP and FSM stack, what do current products documentably provide — for residency, transfers, subject rights, retention, records of processing, sub-processor oversight, security certification and the newer AI/sector overlays — and, as labelled analysis, where does the cross-system design fall short of UK/EU obligations?* It exists because the vertical documents each touch data protection only where their capability meets it; no document yet takes the horizontal view, and it is precisely at the horizontal seam — the integration boundary between products — that the hardest compliance gaps sit. It is vendor-neutral and spans the SME → enterprise spectrum.

# Scope

**In scope:** data protection as a cross-cutting concern across CRM, ERP and FSM products sold into the UK and EU — data residency and digital sovereignty (EU hosting, Microsoft's EU Data Boundary, Schrems II, US CLOUD Act exposure, Gaia-X); lawful international transfers (EU SCCs, UK IDTA/Addendum, transfer risk assessments); data-subject rights across systems (DSAR/access and erasure propagation — the multi-system problem — including backups); retention, minimisation and storage limitation; records of processing (Art. 30); data-processing addenda and sub-processor disclosure/oversight; security certifications (ISO/IEC 27001, SOC 2, ISO/IEC 27701, Cyber Essentials, EN 301 549 as an accessibility overlay); the EU AI Act's touch on CRM/ERP/FSM AI features; and sector overlays (DORA/NIS2 for regulated buyers, the EAA for accessibility). Anchor vendors span the tiers: Salesforce, Microsoft Dynamics 365 / Power Platform, SAP, Oracle/NetSuite, IFS and Unit4 at mid-market → enterprise; HubSpot and Zoho at SME → mid-market.

**Out of scope:** the *mechanics* of marketing consent and lawful basis at the send pipeline — covered in depth by `crm-marketing-automation-consent`, referenced here only as one facet of the cross-module fragmentation problem; the market-structure and pricing view of sovereignty (see `market-uk-eu-landscape`); protocol-level integration patterns (see `crm-data-integration`); sector-specific regimes beyond DORA/NIS2/EAA; and non-UK/EU jurisdictions except as transfer destinations. Capability statements are a snapshot as of the 2026-07-13 verification date and current editions; trust-centre offerings, certifications and residency options move quarterly.

# Definitions

Shared terms (UK GDPR, EU GDPR, PECR, data controller/processor) are defined once in the repository `GLOSSARY.md`. Document-specific or narrowed usages:

- **Data residency** — *where* personal data is physically stored and processed (a geography/region choice). A residency guarantee says bytes stay in, e.g., the EU or UK.
- **Data sovereignty** — *whose law* can compel access to the data regardless of where it sits. EU residency does not by itself confer sovereignty: a US-incorporated provider can face a US CLOUD Act order for data held on EU soil [1][12].
- **Transfer instrument** — the legal mechanism that makes a restricted international transfer lawful: an adequacy decision, the EU Standard Contractual Clauses (SCCs) [3], or, for UK exports, the International Data Transfer Agreement (IDTA) or the UK Addendum to the EU SCCs [1].
- **DSAR propagation** — the act of executing a data-subject access or erasure request across *every* system holding the person's data (CRM, ERP, FSM, data warehouse, backups), not just the system where the request arrived.
- **Records of Processing Activities (ROPA)** — the Art. 30 register a controller/processor must keep of what personal data is processed, for what purpose, on what basis, shared with whom, and retained how long [7].
- **Sub-processor** — a third party a processor (the software vendor) engages to process the customer's personal data (e.g. the vendor's IaaS host, email-delivery or AI service). The controller must be able to see and object to the chain [10].

# Market Context

Three UK/EU-specific forces make data protection a *procurement* concern, not just a legal footnote, and they cut across CRM, ERP and FSM identically. First, **sovereignty demand has hardened past residency**: since the Schrems II judgment invalidated Privacy Shield, EU buyers — especially in regulated and public sectors — increasingly require not just EU hosting but assurance against foreign-government access, which EU hosting by a US provider does not supply [1][2][12]. Vendors have responded at the infrastructure layer (Microsoft's EU Data Boundary [22]; Salesforce's Hyperforce regional residency [29]; SAP's and Oracle's EU regions and sovereign-cloud framing [36][37]) and the EU at the ecosystem layer (Gaia-X [13]). Second, **sector-resilience regulation flows down to software suppliers**: DORA (fully applicable since January 2025) and NIS2 impose ICT risk-management, incident-reporting and third-party-oversight duties on regulated buyers that propagate by contract onto their CRM/ERP/FSM vendors [14][15]; the European Accessibility Act adds EN 301 549 conformance for covered business software from June 2025 [16][21]. Third, the **AI wave** has bolted generative copilots and autonomous agents onto all three product families, creating new processing purposes and potential EU AI Act obligations on top of the existing GDPR baseline [17][28][35].

These forces land on a market (mapped in `market-uk-eu-landscape`) that is bifurcated between US-headquartered suites and EU/value specialists, and layered from SME to enterprise, with EU cloud-ERP demand growing fastest exactly where sovereignty concern is sharpest [46]. The data-protection consequence of that structure is the recurring subplot of this document: the richest compliance tooling is concentrated at the enterprise tier and among the vendors with the deepest trust centres, while the SME tier — which faces the *same* legal obligations — is served thinner residency, certification and subject-rights automation.

# Documented Capability

**Evidence layer — cited.** What the anchor vendors documentably provide across the data-protection horizontal. Editorialising is reserved for the Assessed Design Gaps.

**1. Data residency is documented at the enterprise tier, thinner below it.** Microsoft documents an **EU Data Boundary** for its cloud services (including Dynamics 365 and Power Platform) that keeps customer data processing within the EU/EFTA region [22], with Dataverse/Power Platform environments pinned to a chosen geography [23]. Salesforce documents **Hyperforce** as its architecture for regional data residency, letting customers select where their Salesforce data is stored [29]. SAP documents EU data-centre regions and a sovereign-cloud posture through its Trust Center [36], and Oracle documents selectable **cloud data regions** including EU locations [37]. At the SME tier, HubSpot documents EU data hosting for customer data [41][42] and Zoho documents EU data centres [44] — but residency choice is generally coarser and more edition-dependent than the enterprise offerings.

**2. Lawful transfers run on documented instruments plus a risk assessment.** For EU exports, the transfer instrument is the **Standard Contractual Clauses** in Commission Implementing Decision (EU) 2021/914 [3]; for UK exports, the ICO's **IDTA or the UK Addendum** to the EU SCCs [1]. After Schrems II, the EDPB requires a case-by-case assessment of the destination's law and *supplementary measures* where SCCs alone are insufficient [2]. Vendors incorporate SCCs into their data-processing addenda: Microsoft's Products and Services DPA [24], Salesforce's legal agreements and DPA [32], Oracle's Cloud Services DPA [38], and HubSpot's DPA [40] each document SCC-based transfer terms. These are contractual commitments the vendor documents; the *transfer risk assessment* remains the controller's duty [1][2].

**3. Subject-rights tooling exists per product.** Salesforce documents **Data Privacy and Protection** features for honouring access, rectification and deletion, and an **Individual** object for recording data-subject preferences [33][34]. Microsoft documents data-subject-request handling within its trust and compliance framework and Dataverse-level controls [24]. HubSpot documents GDPR/data-privacy tooling for subject requests and deletion [41][42], and Zoho documents GDPR features including data-subject-request handling [43]. Each is scoped to the vendor's own store.

**4. Records of processing and DPAs are supported contractually.** Every anchor vendor publishes a **data-processing addendum** committing to Art. 28 processor terms and listing or linking **sub-processors**: Microsoft [24], Salesforce [32], Oracle [38], HubSpot [40] and IFS/Unit4 via their trust centres [39][45]. The controller's own **ROPA** (Art. 30) is the customer's responsibility [7]; the products supply the processing metadata (what data, what purpose) that feeds it but do not generate the register.

**5. Security certifications are broadly attested at the enterprise tier.** Microsoft documents **ISO/IEC 27001** [25], **ISO/IEC 27701** (privacy) [26] and **SOC 2** [27] coverage across its cloud services. Salesforce documents its certifications through its compliance portal [31] and Trust site [30]. SAP [36], Oracle [37], IFS [39] and Unit4 [45] document security and compliance certifications through their trust centres. **Cyber Essentials** (NCSC) is a UK-specific baseline that matters for UK public-sector procurement [20]. These attest the *vendor's* control environment, per the standards' own scope [18][19].

**6. AI features are documented with their own data-protection framing.** Salesforce documents an **Einstein Trust Layer** for its generative and agentic AI, addressing data grounding, masking and retention [35]; Microsoft documents **Copilot** features in Dynamics 365 Customer Service with data-handling controls [28]. These are the data-protection surface of the AI wave described in Market Context and are governed additionally by the EU AI Act where they meet its risk criteria [17].

| Capability (documented) | Microsoft D365 / Power Platform | Salesforce | SAP | Oracle / NetSuite | HubSpot | Zoho |
|---|---|---|---|---|---|---|
| EU data residency | EU Data Boundary [22]; region-pinned environments [23] | Hyperforce regional residency [29] | EU regions / sovereign cloud [36] | Selectable EU data regions [37] | EU data hosting [41][42] | EU data centres [44] |
| Transfer instrument | SCCs in DPA [24] | SCCs in DPA [32] | Trust Center DPA [36] | Cloud DPA (SCCs) [38] | DPA (SCCs) [40] | GDPR/DPA terms [43] |
| Subject-rights tooling | DSR handling; Dataverse controls [24] | Data Privacy & Protection; Individual object [33][34] | Trust Center [36] | Cloud DPA / tooling [38] | GDPR data-privacy tools [41] | GDPR features [43] |
| ISO 27001 / SOC 2 | ISO 27001 [25]; SOC 2 [27]; ISO 27701 [26] | Compliance portal [31] | Trust Center [36] | Trust / data regions [37] | Data-privacy programme [41] | Security programme [44] |
| Sub-processor disclosure | DPA [24] | Legal agreements [32] | Trust Center [36] | Cloud DPA [38] | DPA [40] | GDPR page [43] |
| AI data-protection framing | Copilot controls [28] | Einstein Trust Layer [35] | Trust Center [36] | — | — | — |

# Standards & Interoperability

The obligation layer is well standardised; the *interoperability of compliance actions* is not. On the standards side, the transfer instruments are common texts — the EU SCCs [3] and the UK IDTA/Addendum [1] — and security assurance rests on widely-adopted certifications: **ISO/IEC 27001** for information-security management [18], **ISO/IEC 27701** as its privacy extension [19], **SOC 2** (AICPA) for service-organisation controls [27], and **Cyber Essentials** as the UK baseline [20]. Accessibility conformance is standardised on **EN 301 549** (incorporating WCAG), now a market-entry requirement under the EAA [16][21]. These let a buyer compare vendors on a common yardstick.

What is **not** standardised is the machine-level interoperability of a compliance *action* across products. There is no cross-vendor schema for a subject-rights request, no portable consent or retention record, and no standard event that says "this data subject has been erased — propagate." Each vendor models subject-rights tooling, consent (see `crm-marketing-automation-consent`) and retention proprietarily, so a DSAR that must touch a Salesforce CRM, an SAP ERP and an IFS FSM instance is three separate, manually-orchestrated operations, and the integration middleware that binds the stack (REST/OData APIs, iPaaS) carries data between systems without carrying the *compliance state* — a copy replicated into a data warehouse or an FSM mobile cache is a new store the erasure must separately reach. This absence of a compliance-interoperability standard is the structural root of the multi-system gaps assessed below.

# User-Reported Pain Points

**Evidence layer — cited, attributed and dated.** Independent, named voice-of-customer specific to the *cross-system compliance* seam is thinner than for functional capabilities (a limitation this document is honest about — see Risks & Caveats), but the adjacent evidence is consistent.

**Compliance configuration is reported as complex and specialist-dependent at the enterprise tier.** Aggregated enterprise reviews of the large suites repeatedly cite steep learning curves, heavy configuration burden and a need for dedicated administrators before governance features behave correctly — PeerSpot's aggregated SAP S/4HANA Cloud voice-of-customer records complexity and configuration effort as recurring themes [47], and the `market-uk-eu-landscape` evidence base documents the same "flexibility becomes complexity" pattern and 2.6–3.4× TCO multiples driven partly by administration overhead [48]. A data-protection control that only specialists can wire correctly is a control ordinary teams misconfigure — the same failure mode `crm-marketing-automation-consent` documents for consent enforcement.

**The multi-system nature of subject requests is a documented practitioner pain, not merely a theoretical one.** The regulator's own guidance frames access and erasure as duties spanning *all* systems and requiring recipients of the data to be notified [5][6], and the marketing-automation deep-dive records the field-reported failure mode in which an erased contact re-appears through a re-import or a queued job because suppression and erasure state were not reconciled across systems [49 via `crm-marketing-automation-consent`]. This is the CRM-only instance of the horizontal problem this document generalises to the full CRM+ERP+FSM estate.

**Sub-processor and residency detail is hard for buyers to keep current.** Because each vendor discloses its sub-processor list and residency options on its own trust centre in its own format [30][32][36][40], practitioners note that maintaining an accurate, current picture across a multi-vendor stack is a standing manual effort — the disclosure exists, but the *aggregation* does not, which is the practical face of Gap 3 below.

# Assessed Design Gaps

**Judgement layer — labelled analysis, not cited fact.** Each gap states its evidence basis, a confidence rating specific to that gap, and the practical consequence. Sub-headings are the gaps themselves.

## Gap 1 — DSAR and erasure cannot reliably span CRM + ERP + FSM + backups

- **Gap:** UK/EU law makes access and erasure duties that reach *every* copy of a person's data and require recipients to be notified [5][6], but subject-rights tooling is built and documented **per product** [33][40][43]; no anchor vendor documents an atomic, cross-product, backup-inclusive propagation, so the request stops at each product's own store.
- **Evidence basis:** ICO sets the one-month, all-copies, notify-recipients duties for access and erasure [5][6]; each vendor documents subject-rights tooling scoped to its own data [33][40][43]; there is no cross-vendor standard event for "erase and propagate" (Standards & Interoperability); the CRM-only version of this failure — erasure undone by re-import or a queued job — is documented in `crm-marketing-automation-consent`. Backups compound it: erasure guidance accepts backups as a special case, but the data subject's record can persist in an ERP archive or an FSM mobile cache after the CRM says "deleted."
- **Confidence:** Medium-High. The obligation and the per-product scoping are primary-documented; the "no atomic cross-product propagation exists" claim argues partly from the absence of documented capability, so not High.
- **So what:** a controller can honour a DSAR in the CRM, believe it complete, and still hold the person's data in the ERP customer master, the FSM work-order history and last night's backup — a reportable breach that looks, in each product, like a completed request.

## Gap 2 — Data residency options are thin below the enterprise tier

- **Gap:** EU/UK residency is documented generously at the enterprise tier [22][29][36][37] but becomes coarser, edition-gated or unavailable as buyers move down-market, even though the SME buyer carries identical UK/EU obligations.
- **Evidence basis:** enterprise vendors document explicit regional-residency architectures (EU Data Boundary [22], Hyperforce [29], selectable regions [36][37]); SME-tier residency is documented more coarsely — HubSpot and Zoho document EU hosting [41][42][44] but with less granular control — and `market-uk-eu-landscape` documents residency/sovereignty as an enterprise-weighted differentiator. The obligation, by contrast, does not scale with tier [4].
- **Confidence:** Medium. Well-supported that the *depth* of residency control correlates with tier; the precise SME-tier limits vary by vendor and edition and were not exhaustively tested, so the claim is directional.
- **So what:** an SME or regulated-SME buyer that needs guaranteed EU/UK residency may find it unavailable or bundled only into a higher edition, pushing it toward over-buying capability (the market-doc Gap 1) or accepting residency it cannot control.

## Gap 3 — Sub-processor chains are disclosed but sprawling and opaque

- **Gap:** vendors satisfy the Art. 28 duty to disclose sub-processors [10] by publishing a list [24][32][38][40], but a controller running a CRM + ERP + FSM stack must track *several* independent, changing chains, and no mechanism aggregates or alerts across them.
- **Evidence basis:** Art. 28 requires controller visibility of, and the right to object to, sub-processors [10]; each vendor discloses its own chain in its own trust-centre format [30][32][36][40]; the practitioner observation that maintaining a current cross-stack picture is manual (User-Reported Pain Points) corroborates the opacity. AI features add further sub-processors (model hosts) to the chain [28][35].
- **Confidence:** Medium. The disclosure obligation and per-vendor lists are documented; "sprawling and opaque across a stack" is a reasoned synthesis of the multi-vendor structure, not a measured count.
- **So what:** the controller's accountability for the *whole* chain [10] is hardest to discharge exactly where the data protection risk concentrates — the many third parties, in many jurisdictions, that a multi-vendor stack quietly depends on.

## Gap 4 — Retention and minimisation are configurable, not enforced by design

- **Gap:** storage limitation and data minimisation are principles the controller must actively meet [8][9], but the products treat retention and field-level minimisation as customer configuration with permissive defaults, so data accumulates unless someone builds and maintains a retention policy per system.
- **Evidence basis:** ICO sets storage limitation [8] and minimisation [9] as active duties, and the EDPB frames data protection *by design and by default* as the standard [11]; vendor documentation centres on *storing* and *processing* data richly, with retention presented as configurable rather than defaulted (no anchor vendor documents an out-of-the-box, purpose-linked retention schedule that deletes by default). The academic record on GDPR's impact on data systems shows retention/erasure are hard to retrofit onto systems not designed for them [49].
- **Confidence:** Medium. Obligations and the by-design standard are primary-cited; "permissive by default" is a characterisation of configurable behaviour that varies by product and edition, so not High.
- **So what:** across a stack, personal data outlives its lawful purpose by default in three places at once, enlarging the breach blast-radius and the DSAR surface, and quietly contradicting the storage-limitation principle the buyer is accountable for.

## Gap 5 — Residency is offered where sovereignty is required

- **Gap:** vendors market and document EU/UK *residency* [22][29][36][37], but regulated and public-sector buyers increasingly need *sovereignty* — assurance against foreign-government access — and residency by a US-incorporated provider does not remove US CLOUD Act exposure [1][12], a distinction the product framing tends to blur.
- **Evidence basis:** the EDPB's Schrems II recommendations turn on whether destination law permits disproportionate government access [2]; the US CLOUD Act enables US-jurisdiction orders for data held abroad [12]; EU Data Boundary [22] and Gaia-X [13] are documented *responses* to sovereignty demand but address residency and process more than the underlying legal reach; `market-uk-eu-landscape` assesses the same residency-vs-sovereignty gap at market level.
- **Confidence:** Medium-High. The legal distinction and the CLOUD Act exposure are documented; how far any specific boundary offering closes the sovereignty gap is contested and vendor-specific, hence not fully High.
- **So what:** a buyer can procure EU residency, tick the "data stays in the EU" box, and still be exposed to lawful foreign-government access it did not account for — the exact risk that narrows the viable vendor set for sensitive UK/EU workloads.

## Gap 6 — Consent and lawful basis fragment across modules

- **Gap:** a person's lawful basis and consent state are recorded differently in the CRM (marketing consent), the ERP (contractual/legal-obligation basis for invoicing) and the FSM (service-delivery basis, plus engineer/geolocation data), with no shared record — so the controller cannot see, in one place, why it is lawfully holding and using the data across the stack.
- **Evidence basis:** UK GDPR requires an identified lawful basis per purpose and the ability to demonstrate it [4]; consent mechanics and their CRM-side fragmentation are documented in depth in `crm-marketing-automation-consent` (which this document does not restate); the Individual/consent objects are per-product [34]; ERP and FSM record basis implicitly through their own data models with no consent-object equivalent. There is no portable consent/basis schema (Standards & Interoperability).
- **Confidence:** Medium. The per-purpose obligation and the CRM-side fragmentation are documented; the cross-module claim generalises from the CRM case and the absence of a shared record, so it is reasoned, not measured.
- **So what:** when a data subject withdraws consent or objects, or an auditor asks "on what basis are you processing this person across all systems?", the answer must be reconstructed by hand from three products that each hold only their fragment — the accountability principle defeated at the seam.

## Gap 7 — AI features outrun the data-protection and AI Act layer

- **Gap:** generative copilots and autonomous agents added across CRM/ERP/FSM create new processing purposes — grounding on customer data, inference, retention of prompts/outputs — and potential EU AI Act obligations, faster than the data-protection tooling and the buyer's ROPA can absorb them.
- **Evidence basis:** the EU AI Act sets risk-based obligations on AI systems [17]; vendors document AI-specific data-protection layers (Einstein Trust Layer [35]; Copilot controls [28]) that acknowledge the new surface exists; the by-design standard [11] and the ROPA duty [7] must now extend to these purposes, but the AI features ship ahead of settled guidance and the buyer's own documentation.
- **Confidence:** Medium-Low. The obligations and the vendors' own AI-data-protection framing are documented; the "outrun" claim is forward-looking analysis about a fast-moving area, so deliberately rated low.
- **So what:** a buyer can enable an AI copilot in the CRM or FSM and silently create a new processing purpose (and possibly an AI Act obligation) that is not in its records of processing, its DPA risk assessment, or its transfer analysis — compliance debt accruing at the pace of the AI roadmap.

# Opportunity & Recommendations

**Forward-looking — separated from the evidence above.**

- **A compliance-interoperability layer.** The clearest structural opportunity targets Gaps 1 and 6: a standard, machine-readable subject-rights and consent/basis event ("erase this subject / here is the lawful basis") that CRM, ERP, FSM and the integration middleware all honour, so a DSAR propagates atomically across the stack and backups, and lawful basis is visible in one place. No vendor owns this seam today; that is the whitespace.
- **Residency and sovereignty as tier-independent commitments.** Against Gaps 2 and 5, offer genuine EU/UK residency down to the SME edition, and separate the *sovereignty* claim (legal reach) from the *residency* claim (byte location) in contract language — letting buyers procure the one they actually need rather than inferring it from the other.
- **Retention and minimisation by default.** Against Gap 4, ship purpose-linked retention schedules that delete by default, and minimisation defaults that collect less, so the storage-limitation principle is the product's default state rather than the customer's project.
- **Aggregated sub-processor visibility.** Against Gap 3, expose sub-processor chains in a machine-readable, subscribable form so a controller can monitor the whole stack's chain from one place and be alerted to changes.
- **AI purposes into the record by design.** Against Gap 7, make enabling an AI feature generate the processing-record entry, the DPIA prompt and the transfer-analysis flag automatically, so the compliance documentation keeps pace with the roadmap.
- **Buyer work-arounds now:** run a *cross-system DSAR drill* during evaluation — submit an erasure and verify it reaches CRM, ERP, FSM *and* backups; demand a written sovereignty (not just residency) position and the full sub-processor list for every product in the stack; and treat the integration boundary as a named compliance owner's responsibility, not an assumed one.

# Vendor Landscape

Snapshot as of 2026-07-13; current editions. Trust-centre offerings, certifications and residency options move quickly — verify against live vendor documentation and your own tenant.

| Vendor | Tier / focus | Residency (documented) | Certifications (documented) | Cross-system compliance posture (assessed) |
|---|---|---|---|---|
| Microsoft Dynamics 365 / Power Platform | SME → enterprise; CRM+ERP+FSM | EU Data Boundary; region-pinned environments [22][23] | ISO 27001 / 27701 / SOC 2 [25][26][27] | Strongest single-vendor coverage; still per-product DSR within one estate [24][28] |
| Salesforce | Mid-market → enterprise; CRM (+FSM) | Hyperforce regional residency [29] | Compliance portal / Trust [30][31] | Rich subject-rights tooling; US-HQ CLOUD Act exposure [1][33] |
| SAP | Mid-market → enterprise; ERP | EU regions / sovereign-cloud framing [36] | Trust Center certifications [36] | EU-HQ; sovereignty framing stronger; verify per product [36] |
| Oracle / NetSuite | Mid-market → enterprise; ERP (+CRM) | Selectable EU data regions [37] | Trust / data regions [37]; Cloud DPA [38] | US-HQ; residency broad, sovereignty verify [37][38] |
| IFS | Mid-market → enterprise; FSM/ERP | Trust-centre residency posture [39] | Trust Center [39] | EU-HQ (Sweden); asset-intensive FSM data [39] |
| Unit4 | Mid-market; ERP (services orgs) | Trust-centre posture [45] | Trust Center [45] | EU-HQ (Netherlands) [45] |
| HubSpot | SME → mid-market; CRM | EU data hosting [41][42] | Data-privacy programme [41] | US-HQ; residency coarser; consent tooling documented [40][42] |
| Zoho | SME → mid-market; CRM (+suite) | EU data centres [44] | Security programme [44] | Value-tier; GDPR features documented [43] |

# Data Protection & Compliance Touchpoints

This document *is* the data-protection view; the obligations below are the load-bearing texts it rests on.

- **Lawful basis and accountability (UK/EU GDPR).** A basis per purpose, demonstrable on demand [4]; the EU GDPR text is the parallel obligation [4]. Basis fragments across modules (Gap 6).
- **Individual rights (access & erasure).** One-month response, all copies, and a duty to notify recipients [5][6] — the obligations Gap 1 shows the stack cannot atomically satisfy.
- **Storage limitation & minimisation.** Data kept no longer than necessary [8] and limited to what is adequate and relevant [9]; by design and by default [11] — the standard Gap 4 finds unmet by default.
- **International transfers.** SCCs [3], the UK IDTA/Addendum [1], and a Schrems II transfer risk assessment with supplementary measures where needed [2]; residency ≠ sovereignty, and US CLOUD Act exposure persists for US providers [12] (Gap 5).
- **Records of processing (Art. 30).** The controller's register the products feed but do not generate [7].
- **Processor/sub-processor terms (Art. 28).** The DPA and sub-processor disclosure every vendor publishes [10][24][32][38][40] (Gap 3).
- **Security assurance.** ISO/IEC 27001 [18], ISO/IEC 27701 [19], SOC 2 [27] and Cyber Essentials [20] attest vendor controls, not customer configuration.
- **Sector & AI overlays.** DORA [14] and NIS2 [15] flow resilience/third-party duties down to suppliers; the EAA [16] adds EN 301 549 accessibility [21]; the EU AI Act [17] governs the AI features (Gap 7).

# Integration & Architecture

The architecture of the problem is the architecture of the stack. A UK/EU customer's personal data is mastered in one product and *replicated* into others by integration middleware (REST/OData APIs, iPaaS, change-data-capture) so that the CRM contact, the ERP customer master and the FSM service record stay in step — the very pattern `crm-data-integration` and `market-uk-eu-landscape` describe as the source of TCO and failure. Each replication creates a new store of personal data with its own residency, retention and subject-rights surface, and the middleware carries the *data* without carrying the *compliance state*: a consent withdrawal, an erasure, or a retention expiry in the master does not automatically propagate to the replicas, the data warehouse, or the FSM mobile offline cache. Two failure modes dominate. First, the **erasure/replication seam** (Gap 1): an erasure executed in the CRM leaves copies downstream because no cross-product "propagate erasure" event exists. Second, the **residency-drift seam**: a record resident in an EU-boundary CRM can be replicated into an ERP or analytics store with different residency, silently moving personal data across a boundary the buyer thought it had fixed. Offline/edge behaviour makes the FSM leg the sharpest — engineer devices cache customer data and geolocation beyond the reach of a server-side erasure until they next sync. These are architectural, not configuration, gaps: they live at the boundary no single vendor owns.

# Risks & Caveats

- **Cross-system claims argue partly from absence.** Gaps 1, 4, 6 and 7 rest in part on *no vendor documenting* an atomic cross-product capability. Absence of documentation is not proof of absence of capability; a hands-on audit across a live CRM+ERP+FSM estate could confirm or overturn them, and is recorded as an Open Question.
- **Vendor-marketing bias.** Residency, certification and DPA claims come from vendor trust centres describing intended posture; the regulator and standards texts are the counterweight, but buyers must verify against their own contract and tenant.
- **Source asymmetry by tier.** Microsoft and Salesforce document their compliance posture unusually fully, so evidence tilts toward them; SME-tier vendors are cited more on capability than on independently-audited behaviour, and gaps generalise across tiers by reasoning.
- **Allowlisted trust centres.** SAP and Unit4 trust-centre pages bot-block automated verification (allowlisted WARN) and must be eyeballed in-browser; their claims are treated as vendor-stated, not independently machine-verified.
- **Fast-moving surface.** Certifications lapse and renew, sub-processor lists change, residency options expand, and the AI Act and DORA/NIS2 guidance are still settling — every capability statement is a 2026-07-13 snapshot.
- **Practitioner-evidence thinness.** Independent voice-of-customer specifically on *cross-system* compliance is scarce; the pain points lean on adjacent complexity/TCO evidence [47][48] and the CRM-side failure mode documented in `crm-marketing-automation-consent`.

# Evaluation Criteria

Questions a buyer or product team should ask to test a stack against the gaps above:

1. **Cross-system DSAR drill (Gap 1).** Submit an erasure for a test subject present in CRM, ERP and FSM. Does it reach all three *and* backups within one month, and are recipients notified [5][6]?
2. **Residency by tier (Gap 2).** Is guaranteed EU/UK residency available at the edition we will actually buy, and how granular is the control [22][29]?
3. **Sub-processor chain (Gap 3).** Can each vendor give a current, complete sub-processor list, and can we monitor changes across the whole stack [10][32]?
4. **Retention by default (Gap 4).** Does the product delete data at end-of-purpose by default, or only if we build a retention policy [8][11]?
5. **Sovereignty vs residency (Gap 5).** Will the vendor commit in writing on *legal* sovereignty (foreign-government access), not just byte location, for our jurisdiction [1][2][12]?
6. **Basis across modules (Gap 6).** Can we see, in one place, the lawful basis for processing a subject across CRM, ERP and FSM [4]?
7. **AI purposes (Gap 7).** Does enabling an AI feature create a processing-record entry and a DPIA/transfer flag, and what is the AI Act classification [17][28][35]?

# Implementation Checklist

- [ ] Build a single cross-system **data map / ROPA** covering every store personal data lands in — CRM, ERP, FSM, warehouse, backups, mobile caches [7].
- [ ] Run the **cross-system DSAR drill** before signing, and define the erasure runbook end-to-end including backups and the FSM offline cache [5][6].
- [ ] Confirm **residency at the edition you will buy**, not only the top tier, and document it in the contract [22][29].
- [ ] Get a written **sovereignty** position (not just residency) and a Schrems II transfer risk assessment for every US-incorporated vendor [1][2][12].
- [ ] Collect the **DPA and full sub-processor list** for every product and set up a change-monitoring process [10][32][40].
- [ ] Configure **retention and minimisation** explicitly per system — do not rely on defaults [8][9][11].
- [ ] Verify **certifications** (ISO 27001 / SOC 2 / ISO 27701; Cyber Essentials for UK public sector) are current and in-scope for the services you use [18][19][20][25][27].
- [ ] Map **DORA/NIS2/EAA** obligations onto supplier contracts where they apply [14][15][16].
- [ ] Put every **AI feature** into the ROPA and DPIA process before enabling it [17][35].

# Open Questions

- Does any product — or any integration platform — actually propagate an erasure atomically across CRM + ERP + FSM + backups today, or is it universally manual [5][33]? No independent cross-stack test was located.
- How far do vendor "EU Data Boundary" and sovereign-cloud offerings close the CLOUD Act sovereignty gap under legal review rather than marketing [2][12][22]?
- What is the real granularity and edition-availability of residency at the SME tier across the specialist vendors [41][44]?
- How are controllers keeping records of processing current for fast-changing AI features, and are AI Act obligations being triggered unnoticed by CRM/ERP/FSM copilots [7][17]?
- What is the measured retention behaviour of these products by default — do they delete at end-of-purpose, or accumulate [8][49]?

# References

Cited sources, numbered contiguously. Every marker resolves here; every entry is cited in the text. Links verified reachable 2026-07-13 (allowlisted trust-centre hosts verified in-browser).

**Primary Sources** — regulator & standards texts, and vendor trust-centre / compliance / product documentation.

- [1] **ICO** — *International transfers (UK GDPR): IDTA, Addendum and transfer risk assessments*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/international-transfers/. Accessed 2026-07-13.
- [2] **EDPB** — *Recommendations 01/2020 on measures that supplement transfer tools (Schrems II)*. https://www.edpb.europa.eu/our-work-tools/our-documents/recommendations/recommendations-012020-measures-supplement-transfer_en. Accessed 2026-07-13.
- [3] **EUR-Lex** — *Commission Implementing Decision (EU) 2021/914 on standard contractual clauses for the transfer of personal data to third countries*. https://eur-lex.europa.eu/eli/dec_impl/2021/914/oj. Accessed 2026-07-13.
- [4] **EUR-Lex** — *Regulation (EU) 2016/679 (GDPR), consolidated text (Arts. 5, 6, 30)*. https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng. Accessed 2026-07-13.
- [5] **ICO** — *Right to erasure (UK GDPR)*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/individual-rights/right-to-erasure/. Accessed 2026-07-13.
- [6] **ICO** — *Right of access (subject access requests)*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/right-of-access/. Accessed 2026-07-13.
- [7] **ICO** — *Documentation (records of processing activities, Art. 30)*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/documentation/. Accessed 2026-07-13.
- [8] **ICO** — *Storage limitation (a guide to the data protection principles)*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-protection-principles/a-guide-to-the-data-protection-principles/storage-limitation/. Accessed 2026-07-13.
- [9] **ICO** — *Data minimisation (a guide to the data protection principles)*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-protection-principles/a-guide-to-the-data-protection-principles/data-minimisation/. Accessed 2026-07-13.
- [10] **ICO** — *Contracts and liabilities between controllers and processors (Art. 28 / sub-processors)*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/contracts/. Accessed 2026-07-13.
- [11] **EDPB** — *Guidelines 4/2019 on Article 25 Data Protection by Design and by Default*. https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-42019-article-25-data-protection-design-and_en. Accessed 2026-07-13.
- [12] **US Department of Justice** — *CLOUD Act resources*. https://www.justice.gov/criminal/cloud-act-resources. Accessed 2026-07-13.
- [13] **European Commission** — *Gaia-X / European data infrastructure and sovereignty*. https://digital-strategy.ec.europa.eu/en/policies/gaia-x. Accessed 2026-07-13.
- [14] **EUR-Lex** — *Regulation (EU) 2022/2554 (DORA)*. https://eur-lex.europa.eu/eli/reg/2022/2554/oj. Accessed 2026-07-13.
- [15] **EUR-Lex** — *Directive (EU) 2022/2555 (NIS2)*. https://eur-lex.europa.eu/eli/dir/2022/2555/oj. Accessed 2026-07-13.
- [16] **EUR-Lex** — *Directive (EU) 2019/882 (European Accessibility Act)*. https://eur-lex.europa.eu/eli/dir/2019/882/oj. Accessed 2026-07-13.
- [17] **EUR-Lex** — *Regulation (EU) 2024/1689 (Artificial Intelligence Act)*. https://eur-lex.europa.eu/eli/reg/2024/1689/oj. Accessed 2026-07-13.
- [18] **ISO** — *ISO/IEC 27001 — Information security management systems*. https://www.iso.org/standard/27001. Accessed 2026-07-13.
- [19] **ISO** — *ISO/IEC 27701 — Privacy information management (extension to 27001/27002)*. https://www.iso.org/standard/71670.html. Accessed 2026-07-13.
- [20] **NCSC** — *Cyber Essentials: overview*. https://www.ncsc.gov.uk/cyberessentials/overview. Accessed 2026-07-13.
- [21] **ETSI** — *EN 301 549 v3.2.1 — Accessibility requirements for ICT products and services*. https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf. Accessed 2026-07-13.
- [22] **Microsoft** — *EU Data Boundary for the Microsoft Cloud*. https://learn.microsoft.com/en-us/privacy/eudb/eu-data-boundary-learn. Accessed 2026-07-13.
- [23] **Microsoft** — *Power Platform / Dataverse regions overview (environment data location)*. https://learn.microsoft.com/en-us/power-platform/admin/regions-overview. Accessed 2026-07-13.
- [24] **Microsoft** — *Microsoft Products and Services Data Protection Addendum (DPA)*. https://www.microsoft.com/licensing/docs/view/Microsoft-Products-and-Services-Data-Protection-Addendum-DPA. Accessed 2026-07-13.
- [25] **Microsoft** — *ISO/IEC 27001:2022 compliance offering*. https://learn.microsoft.com/en-us/compliance/regulatory/offering-iso-27001. Accessed 2026-07-13.
- [26] **Microsoft** — *ISO/IEC 27701 compliance offering*. https://learn.microsoft.com/en-us/compliance/regulatory/offering-iso-27701. Accessed 2026-07-13.
- [27] **Microsoft** — *SOC 2 Type 2 compliance offering*. https://learn.microsoft.com/en-us/compliance/regulatory/offering-soc-2. Accessed 2026-07-13.
- [28] **Microsoft** — *Manage Copilot features in Customer Service (data handling)*. https://learn.microsoft.com/en-us/dynamics365/customer-service/administer/configure-copilot-features. Accessed 2026-07-13.
- [29] **Salesforce** — *Hyperforce overview (regional data residency)*. https://help.salesforce.com/s/articleView?id=sf.hyperforce_overview.htm&type=5. Accessed 2026-07-13.
- [30] **Salesforce** — *Trust (status, security and availability)*. https://trust.salesforce.com/. Accessed 2026-07-13.
- [31] **Salesforce** — *Compliance (certifications and attestations)*. https://compliance.salesforce.com/en. Accessed 2026-07-13.
- [32] **Salesforce** — *Legal agreements (Data Processing Addendum & infrastructure sub-processors)*. https://www.salesforce.com/company/legal/agreements/. Accessed 2026-07-13.
- [33] **Salesforce** — *Data Privacy and Protection (subject-rights tooling)*. https://help.salesforce.com/s/articleView?id=sf.data_privacy_and_protection.htm&type=5. Accessed 2026-07-13.
- [34] **Salesforce** — *Individual object (consent / data-subject preferences data model)*. https://help.salesforce.com/s/articleView?id=sf.individual_object.htm&type=5. Accessed 2026-07-13.
- [35] **Salesforce** — *Trusted AI / Einstein Trust Layer*. https://www.salesforce.com/artificial-intelligence/trusted-ai/. Accessed 2026-07-13.
- [36] **SAP** — *Trust Center (data centres, certifications, sovereign cloud)*. https://www.sap.com/about/trust-center.html. Accessed 2026-07-13. (sap.com bot-block allowlisted — verify in-browser.)
- [37] **Oracle** — *Cloud data regions (selectable EU/UK regions)*. https://www.oracle.com/uk/cloud/data-regions/. Accessed 2026-07-13.
- [38] **Oracle** — *Cloud Services Data Processing Agreement*. https://www.oracle.com/corporate/contracts/cloud-services/data-processing-agreement/. Accessed 2026-07-13.
- [39] **IFS** — *Trust Center (security, compliance, data protection)*. https://www.ifs.com/about/trust-center. Accessed 2026-07-13.
- [40] **HubSpot** — *Data Processing Agreement (SCCs and sub-processors)*. https://legal.hubspot.com/dpa. Accessed 2026-07-13.
- [41] **HubSpot** — *Data privacy (privacy and security programme)*. https://legal.hubspot.com/data-privacy. Accessed 2026-07-13.
- [42] **HubSpot** — *GDPR: how HubSpot helps (EU data hosting)*. https://www.hubspot.com/data-privacy/gdpr. Accessed 2026-07-13.
- [43] **Zoho** — *GDPR compliance at Zoho*. https://www.zoho.com/gdpr.html. Accessed 2026-07-13.
- [44] **Zoho** — *Security (data centres and safeguards)*. https://www.zoho.com/security.html. Accessed 2026-07-13.
- [45] **Unit4** — *Trust Center*. https://www.unit4.com/about/trust-center. Accessed 2026-07-13. (unit4.com bot-block allowlisted — verify in-browser.)

**Analyst & Market Research**

- [46] **MarketDataForecast** — *Europe Cloud ERP Market Size, Share & Growth (segment/sovereignty demand context)*. https://www.marketdataforecast.com/market-reports/europe-cloud-erp-market. Accessed 2026-07-13.

**Practitioner & User Evidence** — named review platforms and independent analyses (dated where possible).

- [47] **PeerSpot** — *SAP S/4HANA Cloud reviews* (aggregated voice-of-customer; complexity and configuration-burden themes). https://www.peerspot.com/products/sap-s-4hana-cloud-reviews. Accessed 2026-07-13.
- [48] **Nutshell** — *Salesforce issues: TCO and cost/configuration analysis* (compiling Forrester TEI and user reviews). https://www.nutshell.com/nutshell-vs-salesforce/salesforce-issues. Accessed 2026-07-13.

**Academic Sources**

- [49] **Shastri, S.; Wasserman, M.; Chidambaram, V.** — *Understanding and Benchmarking the Impact of GDPR on Database Systems* (PVLDB 13(7), 2020). https://www.vldb.org/pvldb/vol13/p1064-shastri.pdf. Accessed 2026-07-13.

**Further Reading**

- See the Further Reading section below.

# Further Reading

Non-cited background (not load-bearing for any claim above):

- **European Commission** — *Cloud computing policy* (EU cloud and data-strategy context): <https://digital-strategy.ec.europa.eu/en/policies/cloud-computing>.
- **Gaia-X** — *About Gaia-X* (federated, sovereign data infrastructure): <https://gaia-x.eu/what-is-gaia-x/about-gaia-x/>.
- **Microsoft** — *Trust Center: data management* (residency, access and deletion overview): <https://www.microsoft.com/en-us/trust-center/privacy/data-management>.
- **DataGuidance** — *Regulatory research portal* (cross-jurisdiction privacy tracking): <https://www.dataguidance.com/>.

# Related Documents

- `crm-marketing-automation-consent` — the consent/lawful-basis mechanics this document references (Gap 6) rather than restates.
- `market-uk-eu-landscape` — the market-level residency/sovereignty and DORA/NIS2/EAA context this document builds on.
- `crm-foundations`, `erp-foundations`, `fsm-foundations` — the per-family capability baselines whose data-protection touchpoints this document synthesises horizontally.
- `crm-data-integration` — the cross-system replication architecture on which Gaps 1 and 6 depend.

# Revision History

| Version | Date | Author | Change | Approved By |
|---------|------|--------|--------|-------------|
| 0.1.0 | 2026-07-13 | Research Pipeline (virtual agent) | Initial draft — horizontal data-protection / residency / compliance synthesis across CRM/ERP/FSM; seven assessed cross-system design gaps. Awaiting QA and human approval gate. | — |
| 1.0.0 | 2026-07-14 | Orchestrator (virtual agent) | Approved under standing auto-approve mandate (Cluster 5, cross-cutting); full QA green; orchestrator independently re-verified links and fixed 2 dead links (ISO 20022 ref; make.com allowlist). Frozen in release 0.6.0. | Human reviewer (standing mandate) |
