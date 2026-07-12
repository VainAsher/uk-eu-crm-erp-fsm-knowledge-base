---
id: crm-data-integration
title: "CRM Data Model, Quality & Integration (UK & EU): Capabilities & Design Gaps"
version: 1.0.0
status: approved
confidence: Medium
category: CRM
topic: "CRM Data Model, Quality & Integration"
market: "UK, EU"
document_type: capability-deep-dive
created: 2026-07-12
updated: 2026-07-12
review_due: 2027-07-12
sources_verified: 2026-07-12
supersedes: null
related: [crm-foundations, crm-sales-lead-management, crm-marketing-automation-consent, crm-service-case-management, erp-foundations]
tags: [crm, data-model, custom-objects, governor-limits, data-quality, deduplication, matching, integration, ipaas, mulesoft, rest-api, odata, graphql, bulk-api, change-data-capture, cdp, master-data, api-rate-limits]
vendors_reviewed: [Salesforce Sales Cloud / Platform, Salesforce MuleSoft, Salesforce Data Cloud, Microsoft Dataverse / Dynamics 365, HubSpot, Zoho CRM, Pipedrive]
---

<!--
  GENRE = analysis / gap study. Evidence layer (Documented Capability,
  Standards & Interoperability, User-Reported Pain Points) is cited to vendor
  docs, standards texts and named/dated practitioner sources with working links.
  Judgement layer (Assessed Design Gaps, Opportunity & Recommendations) is
  labelled analysis, each gap confidence-rated and pointed back to the evidence.
  Section order below is enforced by scripts/validate.py. This is a DEEP DIVE
  beneath crm-foundations Gaps 1 and 4 (data-model rigidity; integration silos)
  — it develops, and does not restate, the parent.
-->

# Document Control

| Field | Value |
|-------|-------|
| Document ID | crm-data-integration |
| Version | 1.0.0 |
| Status | approved (frozen in release 0.4.0) |
| Confidence | Medium |
| Category | CRM |
| Market | UK, EU |
| Owner | Enterprise-Software Research Pipeline |
| Created | 2026-07-12 |
| Updated | 2026-07-12 |
| Review due | 2027-07-12 |
| Vendors reviewed | Salesforce Sales Cloud / Platform, MuleSoft, Data Cloud; Microsoft Dataverse / Dynamics 365; HubSpot; Zoho CRM; Pipedrive |

# Executive Summary

Beneath the CRM's friendly surface — accounts, contacts, deals — sits the layer that actually decides whether a CRM programme succeeds: the *data layer*. This document goes beneath the `crm-foundations` reference to examine that layer in three parts: the **data model** (standard versus custom objects, extensibility, and the platform/governor/API ceilings that bound it), **data quality** (deduplication, matching, validation, enrichment), and **integration** (native connectors, REST/OData/GraphQL/bulk APIs, iPaaS such as MuleSoft/Zapier/Make, change-data-capture/event streaming, and the CRM↔ERP master-data and customer-data-platform boundary). It spans SME-first tools (Pipedrive, HubSpot, Zoho) through the enterprise platforms (Salesforce, Microsoft Dataverse/Dynamics 365).

**The gap thesis, stated up front and as a judgement:** the CRM data layer is architected around *the vendor's platform economics, not the buyer's data lifecycle*. Extensibility is real but metered — custom objects, storage, API calls and the "integration platform" are the upsell surface, so the natural act of modelling a business faithfully pushes a buyer up the pricing tiers [1][3][18][26]. Data quality is treated as an *administrator's clean-up chore* (rule-based, exact-match-leaning deduplication a human must configure and run) rather than a designed property of the system, so CRM data decays by default [6][7][16][19][23]. And "integration" — sold as openness through documented REST/OData/GraphQL APIs and connectors — is bounded by service-protection and rolling API limits and, at the top of the market, resolved by a *second product* (MuleSoft) whose realistic cost dwarfs the CRM licence [4][5][15][11][33][34]. The through-line: the layer that most determines whether a CRM tells the truth about a customer is the layer most shaped to sell more product.

Document-level confidence is **Medium**: the capability and limit claims rest on primary vendor documentation and standards texts and are strong; the pain layer rests on vendors' own limit/error documentation plus named, dated practitioner sources; but the cross-vendor gap synthesis is analysis, and no independent large-sample study of CRM data-decay rates or integration-project failure was located, so individual gaps are rated Medium or Low.

# Key Takeaways

- Every platform ships a **standard object model plus custom objects**, but custom objects are **gated and capped**: on HubSpot they require the top **Enterprise** tier and are limited in number; on Salesforce and Dataverse the caps are per-edition/per-capacity *(documented)* [1][3][12][13][18][22][25].
- The extensibility ceiling is **not one number but a stack of them** — object/field caps, storage, and *governor/service-protection limits* on queries and API calls — so "how much CRM can I build" is a licensing question as much as a modelling one *(documented)* [3][4][15][31].
- **Deduplication is rule-based, largely exact-match, and operator-run.** HubSpot auto-dedupes only on **email** (contacts) and **domain** (companies); Salesforce and Dataverse require an admin to *configure* matching/duplicate-detection rules; fuzzy, cross-object identity resolution is weak by default *(documented)* [6][7][16][19].
- **API access is documented and standards-based but metered.** Salesforce enforces a **rolling 24-hour request allocation** (per edition + per licence); Dataverse enforces per-user **service-protection limits**; Pipedrive uses a **daily token budget**; HubSpot enforces per-second and daily caps *(documented)* [4][5][15][20][26].
- **Standards support is real at the transport layer, thin at the semantic layer.** OData, OpenAPI, GraphQL and SCIM are supported for access and identity, but there is **no cross-vendor schema for "a customer"**, so every non-trivial integration re-implements field mapping and identity resolution *(documented + assessed)* [14][21][27][28][29][30].
- **The enterprise integration answer is a second product.** Salesforce positions **MuleSoft** as the integration platform; named cost analyses put realistic MuleSoft spend in the hundreds of thousands per year plus implementation — an upsell the CRM licence hides *(documented + practitioner)* [11][33][34].
- **CRM↔ERP master-data sync stays bespoke and brittle**, and the newer **CDP/customer-data-platform layer** (Salesforce Data Cloud, Microsoft Customer Insights - Data) both *solves* the single-customer-view gap and *muddies* the residency/ownership picture — another metered layer atop the CRM *(documented + assessed)* [9][10][17].
- The biggest **assessed** gap is that data quality and portability are the buyer's problem by design; the CRM optimises for capture and lock-in, not for a lawful, low-friction, portable customer record *(assessed)*.

# Purpose

This document answers, for a CRM buyer, product team or researcher: *how does the CRM data layer — model, quality and integration — actually work across UK/EU products, and where do its designs fall short?* It develops two of the `crm-foundations` assessed gaps — **Gap 1 (data-model rigidity vs. real-world variety)** and **Gap 4 (integration silos)** — from headline observations into a mechanism-level study: what a buyer can and cannot model, what the platform limits actually are, how (badly) the tools keep data clean, and what "integration" really costs and constrains. It is deliberately vendor-neutral and spans the full SME→enterprise spectrum. It does not re-argue the parent's consent, AI or TCO gaps except where the data layer is their root cause.

# Scope

**In scope:** (1) the **data model** — standard vs custom objects/tables, fields and relationships, extensibility, and the platform/governor/storage/API ceilings that bound it; (2) **data quality** — deduplication, matching rules, validation and enrichment; (3) **integration** — native/packaged connectors, APIs (REST, OData, GraphQL, bulk/batch), iPaaS/middleware (MuleSoft, Zapier, Make), change-data-capture and event streaming, CRM↔ERP master-data synchronisation, and the customer-data-platform (CDP) boundary. Vendors anchoring the evidence: Salesforce (Sales Cloud/Platform, MuleSoft, Data Cloud), Microsoft Dataverse/Dynamics 365, HubSpot, Zoho CRM and Pipedrive, spanning SME → enterprise.

**Out of scope:** sales/lead mechanics (see `crm-sales-lead-management`), marketing/consent data handling beyond its data-model roots (`crm-marketing-automation-consent`), service/case data (`crm-service-case-management`), and ERP-internal master data (`erp-foundations`), referenced here only at the CRM↔ERP seam. Capability statements are "as of" the 2026-07-12 verification date and current product editions; per-edition numeric caps move and are quote/catalogue-gated, so exact figures are treated as illustrative, not contractual.

# Definitions

Terms of art (CRM, data-model rigidity, governor limits, TCO, EU Data Boundary, data residency vs data sovereignty, documented capability, assessed design gap) are defined in the shared `GLOSSARY.md`. Document-specific or narrowed usages:

- **Standard object / table** — a vendor-supplied, pre-modelled entity (Account, Contact, Lead, Opportunity/Deal, Case) common to the product [1][12].
- **Custom object / table** — a buyer-defined entity added to model something the standard schema does not cover; typically tier-gated and capped [1][18][22].
- **Matching rule vs duplicate/detection rule** — a *matching rule* defines how two records are judged the same (which fields, exact or fuzzy); a *duplicate/detection rule* defines what the system does when a match is found (block, warn, allow) [6][7][16].
- **Service-protection / rolling API limit** — a platform-enforced ceiling on API calls measured over a moving window (per user, per licence, or per company) to protect the shared tenant [4][5][15].
- **iPaaS** — Integration Platform as a Service: hosted middleware (MuleSoft, Zapier, Make) that connects the CRM to other systems via pre-built connectors and flows [11].
- **Change Data Capture (CDC) / event streaming** — a near-real-time feed of record changes the CRM publishes so downstream systems stay in sync without polling [9].
- **Customer Data Platform (CDP)** — a system that unifies customer data from many sources into a persistent, resolved profile (Salesforce Data Cloud; Microsoft Customer Insights - Data) [10][17].

# Market Context

The CRM data layer is where the market's SME→enterprise split is sharpest, and where the commercial model is most visible. At the **SME end**, Pipedrive and HubSpot (lower tiers) and Zoho compete on a small, opinionated standard model with custom *fields* cheaply available but custom *objects* reserved for higher tiers or (Pipedrive) largely absent [18][25]; integration is sold as a marketplace of pre-built connectors and Zapier/Make recipes rather than a platform. At the **enterprise end**, Salesforce and Microsoft sell the data layer *as the product*: an extensible platform (Salesforce Platform / Microsoft Dataverse) with custom objects/tables, a rich API surface, and a same-vendor integration and data-unification stack (MuleSoft, Data Cloud; Dataverse connectors, Customer Insights) layered on top and separately licensed [11][17][10].

Two UK/EU-specific forces shape demand. First, **data protection makes the data layer a compliance surface, not just an engineering one**: UK GDPR data-minimisation and accuracy principles, subject-access and erasure rights, and PECR marketing rules all land on *how well the CRM models, deduplicates and can export/delete a person's record* — capabilities examined here. Second, **residency and sovereignty pressure** pushes buyers to ask where CRM and CDP data physically sits and who can compel access, a question the newer data-unification layers reopen. As `crm-foundations` noted, the friction in CRM has moved up the stack; this document shows that much of it originates in the data layer's design and pricing.

# Documented Capability

**Evidence layer — cited.** What CRM products documentably do in the data layer.

**1. A standard object model, extended by custom objects — with gates.** Salesforce ships standard objects (Account, Contact, Lead, Opportunity, Case) and lets admins create **custom objects** with fields, page layouts and relationships [1], where objects relate via lookup and master-detail **relationships** [2]; how many custom objects, fields and relationships an org may create is bounded by **per-edition limits** [3]. Microsoft **Dataverse** underpins Dynamics 365 and models data as **tables** of several types — **standard** (out-of-box, e.g. account, contact, task), **custom**, **activity**, **virtual** (data sourced live from an external system) and **elastic** (for very large datasets, on Azure Cosmos DB) [12][13]. HubSpot provides standard objects (contacts, companies, deals, tickets) and **custom objects**, but the latter are **available only with Enterprise subscriptions**, with the number of custom objects and properties capped by subscription [18]. Zoho CRM supports **custom modules** (custom objects) added to the standard Leads/Contacts/Accounts/Deals model [22]. Pipedrive extends primarily through **custom fields** on its fixed core entities rather than free-form custom objects [25].

**2. Extensibility is bounded by a stack of platform limits.** Beyond object/field caps [3], the enterprise platforms enforce runtime ceilings: Salesforce's multi-tenant **governor limits** and **API request limits** bound how much logic and integration traffic an org can run [4][31], and Dataverse enforces **service-protection API limits** per user [15]. Storage and capacity are separately metered. These limits are the reason "how much CRM can I build" is answered partly in the pricing catalogue.

**3. Data-quality tooling exists but is configured and run by an admin.** Salesforce provides **Manage Duplicate Records**, built from **matching rules** (which fields define a match, exact or fuzzy) and **duplicate rules** (what to do on a match — block or allow with alert) that an administrator must set up and activate [6][7]. Microsoft provides **duplicate detection rules** for Dataverse/Dynamics that likewise must be configured and can run on create/update or as scheduled jobs [16]. HubSpot **automatically** deduplicates contacts by **email** and companies by **company domain**, and offers a manual **duplicate manager** (Professional/Enterprise; bulk management via Data Hub) matching on Record ID or custom unique properties [19]. Zoho provides **deduplicate/find-and-merge** tools over its modules [23]. Validation is rule/field-level; enrichment is typically a paid add-on or third-party connector.

**4. A broad, documented API surface for integration.** Salesforce documents REST and other **APIs** [4], a **Bulk API 2.0** for high-volume asynchronous loads [8], and **Change Data Capture** for publishing record-change events to subscribers in near real time [9]. Dataverse exposes a **Web API** implementing the **OData v4** standard for CRUD and query [14]. HubSpot publishes REST **CRM APIs** with documented **usage limits** [20] and a **GraphQL** endpoint for shaped, single-request queries across associated objects [21]. Zoho publishes a **REST API (v6)** with documented **limits** [24], and Pipedrive a REST API governed by **token-based rate limiting** [26].

**5. Native connectors and iPaaS for packaged integration.** All vendors ship marketplaces of pre-built connectors; the enterprise answer to complex integration is a dedicated platform — Salesforce positions **MuleSoft** (Anypoint) as its integration and API-management layer [11]. Lightweight/SME integration is commonly delivered through **Zapier** and **Make** style automation. (Their metering and cost are examined under *User-Reported Pain Points* and *Assessed Design Gaps*.)

**6. A customer-data-platform (CDP) layer for unification.** Above the CRM, both leaders now sell a data-unification product: Salesforce **Data Cloud** ingests and resolves data from many sources into unified profiles [10], and Microsoft **Customer Insights - Data** unifies customer data into a single profile with identity resolution and segmentation [17]. These target exactly the "single customer view" the CRM alone does not provide — as a further, separately-licensed layer.

| Data-layer capability | Salesforce | Microsoft Dataverse/D365 | HubSpot | Zoho | Pipedrive |
|---|---|---|---|---|---|
| Custom objects/tables | Yes, per-edition caps [1][3] | Yes (table types) [12][13] | Enterprise only, capped [18] | Custom modules [22] | Custom fields, not objects [25] |
| Dedup model | Configured matching + duplicate rules [6][7] | Configured detection rules [16] | Auto (email/domain) + manual mgr [19] | Find-and-merge tools [23] | Field-level, limited |
| Bulk / async API | Bulk API 2.0 [8] | Web API / batch [14] | Batch endpoints [20] | Bulk/records API [24] | REST (token-metered) [26] |
| Event / CDC | Change Data Capture [9] | Dataverse events [14] | Webhooks [20] | Notifications [24] | Webhooks [26] |
| Rolling/service limits | 24-h request allocation [4][5] | Service-protection per user [15] | Per-second + daily [20] | Documented limits [24] | Daily token budget [26] |
| Native integration platform | MuleSoft [11] | Dataverse connectors | App marketplace | Marketplace | Marketplace |
| CDP / unification | Data Cloud [10] | Customer Insights - Data [17] | (Data Hub) | — | — |

# Standards & Interoperability

CRM integration rests on general web/enterprise standards, not a CRM-specific data schema. **Query/CRUD** over the platform data model uses **OData v4** (Dataverse Web API [14]) — OData being the OASIS-standardised, REST-based query protocol [27] — and REST/JSON elsewhere, described where published in **OpenAPI** form [28]. **GraphQL**, the query-language specification maintained by the GraphQL Foundation [29], is now offered by HubSpot to fetch shaped graphs of associated records in one request [21], reducing the round-trips REST imposes. **High-volume** movement uses asynchronous bulk/batch endpoints (Salesforce Bulk API 2.0 [8]); **near-real-time** propagation uses change-event streams (Salesforce Change Data Capture [9]) and webhooks. **Identity and provisioning** lean on **SCIM (IETF RFC 7644)** for cross-domain user provisioning [30] and OIDC/SAML for SSO. **Rate governance** is itself effectively standardised in shape if not in numbers: a moving-window allocation returning HTTP 429/403 on exhaustion, whether Salesforce's rolling 24-hour request limit [4][5], Dataverse service-protection limits [15], HubSpot's per-second/daily caps [20] or Pipedrive's token budget [26].

The load-bearing caveat: standards are strong at the **transport, query and identity** layers and absent at the **semantic** layer. There is **no widely-adopted cross-vendor schema for "a customer"** — no shared definition of an account, a contact, a consent state or an identity key — so every migration or federation re-implements field mapping and identity resolution by hand. Interoperability, in practice, means "there is an API," not "the data means the same thing on both sides."

# User-Reported Pain Points

**Evidence layer — cited, attributed and dated.** Documented friction in the CRM data layer.

**Governor and API limits are a live operational constraint, not a footnote.** Salesforce's own platform article *Understanding API Rolling Limits* documents that request allocations are measured over a **rolling 24-hour window** and that exceeding them blocks further calls until usage falls back under the limit [5]; practitioner analysis (mindblaze.ai, *Salesforce API limits: why orgs blow the daily allowance*) attributes real outages to mundane causes — "three integration tools poll the same objects every minute, a legacy script writes records one at a time, a retry loop hammers a failing endpoint all night," noting a single misconfigured retry policy can consume more of the daily allowance than every legitimate integration combined [32]. Salesforce Ben's governor-limits explainer frames these ceilings as a first-order design constraint developers must architect around, not an edge case [31]. On Dataverse, the equivalent friction is per-user **service-protection limits** that throttle chatty integrations [15].

**The enterprise integration answer carries enterprise-scale hidden cost.** Named cost analyses of MuleSoft — Salesforce's positioned integration platform [11] — describe opaque, sales-gated pricing and total cost far above the sticker: Integrate.io's *MuleSoft Cost* analysis and Zapier's *MuleSoft pricing: Is it worth it?* both describe six-figure annual subscriptions plus large implementation and specialist costs, with first-year totals commonly a multiple of the base subscription and a months-long learning curve before value [33][34]. The pattern practitioners report is that the CRM licence is the *entry* cost and the integration platform is where budget is actually consumed.

**Integration and data-quality friction recur in independent voice-of-customer.** As recorded in `crm-foundations`, aggregated G2 sentiment tags *Integration Issues* prominently for both Zoho CRM (alongside *Complexity* and support) and Pipedrive, across price tiers [36][37]. Nutshell's practitioner TCO analysis of Salesforce catalogues the downstream cost of a heavily-customised, integration-dependent data layer — administration, consultants and add-ons beyond the licence [35]. On the data-quality side, the vendors' own designs concede the problem: dedup requires an admin to *configure and run* matching/duplicate rules [6][7][16], and HubSpot's automatic matching is limited to a **single key** per object (email for contacts, domain for companies) [19] — so anything subtler (a person with two emails, a company with two domains, a typo'd name) survives as a duplicate until a human intervenes.

# Assessed Design Gaps

**Judgement layer — labelled analysis, not cited fact.** Each gap states its evidence basis, a confidence rating specific to that gap, and the practical consequence. The gaps themselves are the sub-headings.

## Gap 1 — Extensibility is real but metered, so modelling faithfully pushes you up the tiers

- **Gap:** the data model *can* be extended, but every dimension of extension — custom objects, fields, storage, and the runtime governor/API budget to use them — is a metered, tier-gated resource, so accurately modelling a non-trivial business is converted into a licensing and engineering cost rather than a modelling decision.
- **Evidence basis:** custom objects gated to Enterprise and capped on HubSpot [18], per-edition caps on Salesforce [1][3], custom modules/table types on Zoho/Dataverse [22][12][13]; governor/service-protection/API limits bounding use [4][15][31]; Pipedrive's custom-fields-not-objects ceiling [25].
- **Confidence:** High. The gating and caps are primary-documented across every anchor vendor.
- **So what:** buyers under-scope the model at purchase, then discover that the object they need, or the integration volume to feed it, requires the next edition or an external datastore — the "data-model rigidity" of `crm-foundations` Gap 1, shown here to be as much a *pricing* structure as a technical one.

## Gap 2 — Data quality is an administrator's chore, not a designed property

- **Gap:** the CRM treats a clean, deduplicated, accurate record as something an admin must *configure rules for and run*, rather than as a default property the system maintains; matching is largely single-key/exact and cross-object identity resolution is weak, so data decays by default.
- **Evidence basis:** Salesforce and Dataverse require admins to configure matching/duplicate/detection rules [6][7][16]; HubSpot auto-matches only on a single key per object (email/domain) [19]; Zoho dedup is a run-it-yourself tool [23]; enrichment is a paid add-on. No anchor vendor documents fuzzy, probabilistic, cross-object identity resolution as an on-by-default behaviour.
- **Confidence:** Medium-High. The rule-based, operator-run design is documented; "decays by default" is a reasoned consequence, not a measured decay rate.
- **So what:** the single-customer-view the buyer thinks they bought erodes silently; duplicates and stale records undermine reporting, marketing consent hygiene (a UK/EU risk) and AI features fed on the same data — and the fix is sold separately (Data Hub, Data Cloud, Customer Insights) [17][10].

## Gap 3 — API openness is real but rate-bounded, and the limits bite where integration is densest

- **Gap:** the documented, standards-based API surface implies frictionless integration, but every platform meters it with moving-window allocations that are most likely to be exhausted exactly in the high-integration, multi-system estates that most need them.
- **Evidence basis:** Salesforce rolling 24-hour request allocation and block-on-exhaustion [4][5]; Dataverse per-user service-protection limits [15]; HubSpot per-second/daily caps [20]; Pipedrive daily token budget [26]; practitioner accounts of orgs "blowing the daily allowance" from ordinary polling/retry patterns [32].
- **Confidence:** High. The limits are primary-documented and the failure mode is vendor- and practitioner-attested.
- **So what:** integrations that pass a proof-of-concept fail at production scale or peak load; teams spend engineering effort on throttling, caching and batch redesign, or buy more API capacity — cost and fragility the "open API" story hides.

## Gap 4 — There is no shared semantic model, so every integration re-invents "a customer"

- **Gap:** strong transport/query/identity standards coexist with the total absence of a cross-vendor semantic schema for customer data, so federation and migration remain bespoke, brittle and lock-in-preserving.
- **Evidence basis:** OData/OpenAPI/GraphQL/SCIM cover access and identity [14][21][27][28][29][30], but no anchor vendor references a shared customer schema; each models objects, keys and consent proprietarily [1][12][22].
- **Confidence:** Medium. The standards inventory is documented; "every integration re-invents it" is an assessed generalisation (well-supported but not quantified).
- **So what:** the CRM stays one silo among many; a genuine single customer view needs an integration/CDP layer the CRM does not itself provide, and switching vendors means re-mapping the semantics, not just exporting rows — a structural switching cost.

## Gap 5 — The enterprise integration answer is a second product whose cost dwarfs the CRM

- **Gap:** at the top of the market, "integration" is resolved by up-selling a separate platform (MuleSoft) whose realistic total cost — subscription plus implementation plus scarce specialists — commonly exceeds the CRM licence, a cost the CRM sale does not surface.
- **Evidence basis:** Salesforce positions MuleSoft as the integration layer [11]; named analyses put realistic MuleSoft spend in the six figures annually with first-year totals a multiple of the base and a months-long learning curve [33][34]; Nutshell's TCO analysis catalogues the broader integration/administration cost tail [35].
- **Confidence:** Medium. Cost figures come from named practitioner/competitor analyses (some with vendor bias) rather than audited data, so magnitude is directional.
- **So what:** the "platform openness" that justifies the enterprise CRM premium is partly a gateway to a second major purchase; buyers should price the integration platform *in the CRM business case*, not after.

## Gap 6 — CRM↔ERP master-data sync and the CDP overlap add layers without resolving ownership

- **Gap:** the CRM↔ERP customer/product master-data seam is left to bespoke sync, and the newer CDP layer, while pitched as the single-customer-view fix, adds a further metered store that reopens rather than settles questions of which system owns the record and where (residency/sovereignty) it lives.
- **Evidence basis:** no cross-vendor master-data standard exists (Gap 4 basis); CDPs (Data Cloud [10], Customer Insights - Data [17]) unify and resolve profiles as a *separate* layer; virtual tables [13] and CDC [9] are documented sync mechanisms but each is platform-specific; residency/sovereignty distinctions are live UK/EU concerns (see `GLOSSARY.md`, *Data residency vs data sovereignty*).
- **Confidence:** Medium-Low. The mechanisms are documented; the "reopens ownership/residency" claim is analysis and partly forward-looking, hence rated cautiously and logged as an Open Question.
- **So what:** buyers can end up with the customer record duplicated across CRM, ERP and CDP with no single owner, three residency stories and three copies to satisfy a subject-access or erasure request under UK/EU GDPR.

# Opportunity & Recommendations

**Forward-looking — separated from the evidence above.** The assessed gaps point to product directions and buyer work-arounds:

- **Data quality as a designed default (Gap 2).** The clearest product opportunity: ship on-by-default, fuzzy, cross-object identity resolution and continuous data-health signals (flag likely duplicates, stale records, invalid emails) instead of admin-configured, run-it-yourself rules. Make a clean record the system's job, not the customer's.
- **Transparent extensibility economics (Gap 1).** Publish the object/field/storage/API caps per edition plainly, and price the *model a buyer actually needs* rather than gating the natural act of modelling behind the top tier. A mid-market-honest extensibility tier is an underserved UK/EU position.
- **Semantic portability (Gap 4).** Vendor-published mappings to (or adoption of) a common customer schema — even a documented canonical model with import/export fidelity — would attack the integration-silo and switching-cost gaps directly and would be a genuine differentiator in a market that competes on lock-in.
- **Integration cost honesty (Gap 5).** Surface the realistic integration-platform cost in the CRM business case; offer graduated integration (native connectors → light iPaaS → full platform) so buyers are not forced from "free connector" straight to a six-figure platform.
- **One customer, one owner (Gap 6).** Treat residency, ownership and erasure as first-class across the CRM/ERP/CDP stack: a single resolved record with a named owning system and a residency guarantee that survives the CDP layer.
- **Buyer work-arounds now:** model against the target edition's caps *before* signing [3]; test dedup on a dirty sample and check fuzzy/cross-object behaviour [19]; run an API-volume estimate against the rolling/service limits and load-test at peak [4][15]; price the integration platform and the CDP in the business case, not after [11][33]; and define, per data domain, which system is the master and where the record legally sits.

# Vendor Landscape

Snapshot as of 2026-07-12; current editions. Caps and connector catalogues move quickly — verify against live product/edition documentation.

| Vendor | Segment | Data-model extensibility | Data quality (documented) | Integration posture | Notable friction (evidence-led) |
|---|---|---|---|---|---|
| Salesforce (Sales Cloud/Platform) | Mid-market → enterprise | Custom objects; per-edition + governor limits [1][3][31] | Configured matching + duplicate rules [6][7] | REST/Bulk/CDC APIs [8][9]; MuleSoft platform [11]; Data Cloud [10] | Rolling API limits [4][5]; MuleSoft cost [33][34]; TCO tail [35] |
| Microsoft Dataverse / Dynamics 365 | Mid-market → enterprise | Standard/custom/activity/virtual/elastic tables [12][13] | Configured duplicate detection rules [16] | OData Web API [14]; Customer Insights CDP [17] | Per-user service-protection limits [15] |
| HubSpot | SME → mid-market | Custom objects Enterprise-only, capped [18] | Auto dedup on email/domain + manual mgr [19] | REST CRM APIs [20]; GraphQL [21]; Data Hub | Single-key auto-match; object gating [18][19] |
| Zoho CRM | SME → mid-market | Custom modules [22] | Find-and-merge dedup tools [23] | REST API v6 with limits [24] | *Integration Issues* / complexity sentiment [36] |
| Pipedrive | SME | Custom fields, not custom objects [25] | Field-level; limited dedup | REST API, token-budget metered [26] | *Integration Issues* sentiment; breadth limits [37] |

# Data Protection & Compliance Touchpoints

The CRM data layer is where several UK/EU obligations physically land; this section signposts and cites the touchpoint, deferring full treatment to the compliance documents.

- **Accuracy & data minimisation (UK/EU GDPR principles).** Weak, single-key deduplication [19] and admin-run cleaning [6][7][16] work against the accuracy principle: duplicated and stale records are, by design, the default state a controller must actively correct.
- **Right of access, rectification and erasure.** A customer record fragmented across CRM, ERP and a CDP (Gap 6) [10][17] makes a subject-access or erasure request harder to satisfy completely — every copy and every custom object must be found, and identity resolution must be reliable enough to locate them all.
- **Data residency vs sovereignty.** The CDP/data-unification layer and iPaaS/hosting choices reopen *where* customer data is processed and *whose law* can compel it (see `GLOSSARY.md`); a documented API and an EU region are not, alone, a sovereignty guarantee.
- **International transfers.** Integration flows (iPaaS, CDP ingestion, enrichment vendors) move personal data between systems and possibly jurisdictions; each hop is a transfer to assess. This document flags the mechanism; the primary obligations are cited in the compliance track.

# Integration & Architecture

The CRM sits at the centre of a customer-data mesh: marketing and web capture upstream; ERP/finance, support and data warehouse/BI downstream; identity providers and (increasingly) a CDP alongside. The documented integration surfaces are REST/OData/GraphQL APIs [14][21][27][28], bulk/async endpoints for volume [8], change-data-capture/webhooks for propagation [9], and SCIM/OIDC for identity [30]. Typical patterns are native connectors for common SaaS pairs, iPaaS (MuleSoft at the top; Zapier/Make for SME automation) for many-to-many flows [11], and batch ETL into a warehouse for analytics.

Three architectural realities drive the assessed gaps. First, **multi-tenancy meters everything**: governor/service-protection/rolling limits bound how much logic and traffic can live in or pass through the CRM, so heavy integration is pushed to an external layer that is itself a purchase [4][15][31]. Second, **there is no shared semantic customer model**, so every non-trivial integration re-implements identity resolution and field mapping, and the common failure mode is data drift between the CRM and adjacent systems — the very drift the dedup tooling then has to chase [6][16]. Third, **the CRM↔ERP master-data seam and the CDP overlap create multiple copies with no single owner**: virtual tables [13] and CDC [9] help, but each is platform-specific, and the CDP resolves profiles in yet another store [10][17]. The through-line for architects: decide the master system and the identity key *per data domain* before wiring anything, because the platforms will not decide it for you.

# Risks & Caveats

- **Vendor-marketing bias.** Capability and limit claims come from vendor documentation describing intended behaviour and headline caps; real per-edition numbers are catalogue/quote-gated and move, so figures here are illustrative, not contractual.
- **Practitioner/competitor bias in cost evidence.** The MuleSoft cost sources [33][34] include a competitor (Zapier) and integration vendors; they are named and directional but not audited, so Gap 5's magnitude is a range, not a number.
- **Snapshot recency.** The G2 sentiment tags are dated Internet-Archive snapshots reused from `crm-foundations` [36][37]; sentiment shifts and the aggregates over-represent motivated reviewers.
- **Source asymmetry.** Salesforce and Microsoft are far better documented on both capability and limits than Zoho/Pipedrive, so evidence tilts enterprise-ward and several gaps generalise across the SME tools by reasoning.
- **Evidence-absence gaps.** No independent, large-sample study of CRM data-decay rates, dedup accuracy, or integration-project failure was located; Gaps 2 and 6 argue partly from the *design* rather than measured outcomes and are rated accordingly.
- **The gaps are judgements.** Everything under *Assessed Design Gaps* is analysis; a reader weighting the evidence differently could reasonably re-rate any of them.

# Evaluation Criteria

Questions a buyer or product team should ask to test the data layer against the gaps above:

1. **Model against caps.** For our required objects, fields, relationships and storage, what does the target *edition* allow before we hit a cap or the next tier — and does our chosen edition include custom objects at all [1][3][18]?
2. **API headroom.** Estimate our peak API call volume across all integrations; how does it sit against the rolling/service-protection/token limit, and what happens at exhaustion [4][5][15][26]?
3. **Dedup on a dirty sample.** Load a deliberately messy sample. Does the system catch a person with two emails, a company with two domains, and a typo'd name — automatically, or only after we configure and run rules [6][7][16][19][23]?
4. **Semantic portability.** Can we export the full model (custom objects, relationships, consent state) with fidelity, and is there a documented mapping to/from another system's customer schema [14]?
5. **Integration cost, fully loaded.** If we need real integration, is it native connectors, light iPaaS, or a platform (MuleSoft) — and what is the fully-loaded 3-year cost including implementation and specialists [11][33][34]?
6. **CDP/master-data ownership.** If we adopt a CDP or sync to ERP, which system is master per domain, how many copies of a person will exist, and can we satisfy an erasure request across all of them [9][10][17]?

# Implementation Checklist

- [ ] Map the required party/product model and validate it against the target edition's object, field, relationship and storage caps *before* signing [3][18].
- [ ] Produce a peak API-volume estimate and load-test integrations against the rolling/service-protection/token limits [4][15][26].
- [ ] Test deduplication and matching on a deliberately dirty sample; record whether fuzzy/cross-object matching is on by default or admin-configured [6][16][19].
- [ ] Choose the integration approach on a cost basis (native → iPaaS → platform) and price the integration platform in the business case, not after [11][33].
- [ ] Decide, per data domain, the master system and identity key across CRM/ERP/CDP, and document residency and erasure procedures [10][17].
- [ ] Assign an owner for ongoing data quality (dedup runs, validation, enrichment) as a funded responsibility, not an afterthought [7][23].

# Open Questions

- What is the *measured* data-decay/duplication rate in typical UK/EU CRM deployments, and how much does default (single-key/admin-run) dedup actually catch versus miss [19]?
- How often do production integrations hit the rolling/service-protection limits, and what share of integration engineering effort is spent on throttling and batch redesign [5][15][32]?
- What is the realistic fully-loaded cost of the enterprise integration platform relative to the CRM licence, on independent (non-vendor) data [33][34]?
- Does adopting a CDP (Data Cloud / Customer Insights) measurably improve the single-customer-view, or mainly add a fourth copy and a new residency question [10][17]?
- Where exactly do per-edition custom-object/API caps bite for mid-market buyers, product by product [3][18]?

# References

Cited sources, numbered contiguously. Every marker resolves here; every entry is cited in the text. Links verified 2026-07-12.

**Primary Sources** — vendor documentation, official product/release notes, standards texts, regulator guidance.

- [1] **Salesforce** — *Create Custom Objects (Salesforce Help)*. https://help.salesforce.com/s/articleView?id=platform.dev_objectcreate_task_parent.htm&type=5. Accessed 2026-07-12.
- [2] **Salesforce** — *Object Relationships Overview*. https://help.salesforce.com/s/articleView?id=sf.custom_object_relationships.htm&type=5. Accessed 2026-07-12.
- [3] **Salesforce** — *Edition limits (per-edition configuration ceilings)*. https://help.salesforce.com/s/articleView?id=sf.overview_edition_limits.htm&type=5. Accessed 2026-07-12.
- [4] **Salesforce** — *API Request Limits and Rate Limiting*. https://help.salesforce.com/s/articleView?id=sf.integrate_api_rate_limiting.htm&type=5. Accessed 2026-07-12.
- [5] **Salesforce** — *Salesforce Platform: Understanding API Rolling Limits*. https://help.salesforce.com/s/articleView?id=002888831&language=en_US&type=1. Accessed 2026-07-12.
- [6] **Salesforce** — *Manage Duplicate Records (duplicate management overview)*. https://help.salesforce.com/s/articleView?id=sf.managing_duplicates_overview.htm&type=5. Accessed 2026-07-12.
- [7] **Salesforce** — *Matching Rules (how duplicates are identified)*. https://help.salesforce.com/s/articleView?id=sf.matching_rules_about.htm&type=5. Accessed 2026-07-12.
- [8] **Salesforce** — *Bulk API 2.0 (Salesforce Help)*. https://help.salesforce.com/s/articleView?id=platform.bulk_api_2_0.htm&type=5. Accessed 2026-07-12.
- [9] **Salesforce** — *Change Data Capture (Salesforce Help)*. https://help.salesforce.com/s/articleView?id=platform.change_data_capture.htm&type=5. Accessed 2026-07-12.
- [10] **Salesforce** — *Data Cloud (introduction)*. https://help.salesforce.com/s/articleView?id=platform.data_cloud_intro.htm&type=5. Accessed 2026-07-12.
- [11] **Salesforce** — *MuleSoft (integration and API platform)*. https://www.salesforce.com/mulesoft/. Accessed 2026-07-12.
- [12] **Microsoft** — *Tables in Microsoft Dataverse (overview)*. https://learn.microsoft.com/en-us/power-apps/maker/data-platform/entity-overview. Accessed 2026-07-12.
- [13] **Microsoft** — *Types of tables in Dataverse (standard/custom/activity/virtual/elastic)*. https://learn.microsoft.com/en-us/power-apps/maker/data-platform/types-of-entities. Accessed 2026-07-12.
- [14] **Microsoft** — *Use the Dataverse Web API (OData v4)*. https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/overview. Accessed 2026-07-12.
- [15] **Microsoft** — *Service protection API limits (Dataverse)*. https://learn.microsoft.com/en-us/power-apps/developer/data-platform/api-limits. Accessed 2026-07-12.
- [16] **Microsoft** — *Set up duplicate detection rules to keep your data clean*. https://learn.microsoft.com/en-us/power-platform/admin/set-up-duplicate-detection-rules-keep-data-clean. Accessed 2026-07-12.
- [17] **Microsoft** — *Dynamics 365 Customer Insights - Data (overview)*. https://learn.microsoft.com/en-us/dynamics365/customer-insights/data/overview. Accessed 2026-07-12.
- [18] **HubSpot** — *Create custom objects (Enterprise; limits by subscription)*. https://knowledge.hubspot.com/crm-setup/create-custom-objects. Accessed 2026-07-12.
- [19] **HubSpot** — *Deduplication of records*. https://knowledge.hubspot.com/records/deduplication-of-records. Accessed 2026-07-12.
- [20] **HubSpot** — *API usage guidelines and limits*. https://developers.hubspot.com/docs/guides/apps/api-usage/usage-details. Accessed 2026-07-12.
- [21] **HubSpot** — *Using GraphQL to query CRM data*. https://developers.hubspot.com/docs/guides/api/crm/using-graphql. Accessed 2026-07-12.
- [22] **Zoho** — *Create Custom Modules (Zoho CRM)*. https://help.zoho.com/portal/en/kb/crm/customize-crm-account/customizing-modules/articles/create-custom-modules. Accessed 2026-07-12.
- [23] **Zoho** — *Deduplicate Records (Zoho CRM)*. https://help.zoho.com/portal/en/kb/crm/data-administration/deduplicate-records/articles/deduplicate-records. Accessed 2026-07-12.
- [24] **Zoho** — *Zoho CRM REST API v6 — API Limits*. https://www.zoho.com/crm/developer/docs/api/v6/api-limits.html. Accessed 2026-07-12.
- [25] **Pipedrive** — *Custom fields*. https://support.pipedrive.com/en/article/custom-fields. Accessed 2026-07-12.
- [26] **Pipedrive** — *Rate limiting (token-based API budget)*. https://pipedrive.readme.io/docs/core-api-concepts-rate-limiting. Accessed 2026-07-12.
- [27] **OASIS / OData** — *OData documentation*. https://www.odata.org/documentation/. Accessed 2026-07-12.
- [28] **OpenAPI Initiative** — *What is OpenAPI*. https://www.openapis.org/what-is-openapi. Accessed 2026-07-12.
- [29] **GraphQL Foundation** — *GraphQL Specification*. https://spec.graphql.org/. Accessed 2026-07-12.
- [30] **IETF** — *System for Cross-domain Identity Management (SCIM) Protocol, RFC 7644*. https://datatracker.ietf.org/doc/html/rfc7644. Accessed 2026-07-12.

**Analyst & Market Research**

- None cited directly. Analyst evaluations of CRM data-quality/iPaaS (e.g. Gartner MDM and iPaaS Magic Quadrants) sit behind paywalls and bot-blocked hosts; market positioning is taken from vendor documentation and named practitioner analyses instead, and the reliance is recorded under *Risks & Caveats*.

**Practitioner & User Evidence** — named review sites, forums, cost analyses, case studies.

- [31] **Salesforce Ben** — *What Are Salesforce Governor Limits? Best Practices & Examples*. https://www.salesforceben.com/what-are-salesforce-governor-limits-best-practices-examples/. Accessed 2026-07-12.
- [32] **mindblaze.ai** — *Salesforce API limits: why orgs blow the daily allowance and how to fix it*. https://mindblaze.ai/blog/salesforce-api-limits/. Accessed 2026-07-12.
- [33] **Integrate.io** — *MuleSoft Pricing: How Much Does MuleSoft Really Cost*. https://www.integrate.io/blog/mulesoft-cost/. Accessed 2026-07-12.
- [34] **Zapier** — *MuleSoft pricing: Is it worth it?*. https://zapier.com/blog/mulesoft-pricing/. Accessed 2026-07-12.
- [35] **Nutshell** — *Salesforce issues: TCO analysis*. https://www.nutshell.com/nutshell-vs-salesforce/salesforce-issues. Accessed 2026-07-12.
- [36] **G2 (via Internet Archive)** — *Zoho CRM reviews* — negative tags include *Integration Issues*, *Complexity*, *Poor Customer Support*; snapshot dated 7 May 2026. http://web.archive.org/web/20260507211741/https://www.g2.com/products/zoho-crm/reviews. Accessed 2026-07-12.
- [37] **G2 (via Internet Archive)** — *Pipedrive reviews* — negative tags include *Integration Issues*, *Limited Features*; snapshot dated 22 Apr 2026. http://web.archive.org/web/20260422043000/https://www.g2.com/products/pipedrive/reviews. Accessed 2026-07-12.

**Academic Sources**

- None cited. No independent, peer-reviewed study of CRM data-decay rates, deduplication accuracy or integration-project failure specific to the anchor products was located during research; this is recorded as an Open Question and a driver of the Medium/Low confidence on Gaps 2 and 6.

**Further Reading**

- See the dedicated section below.

# Further Reading

Non-cited background:

- Salesforce Ben and Trailhead — data-management and integration architecture modules, for hands-on depth on objects, limits and API patterns.
- Microsoft Learn — Dataverse *data modeling* and *Power Platform integration* learning paths, for table-type and Web API detail.
- CDP Institute — vendor-neutral background on what does and does not qualify as a Customer Data Platform, useful when scoping the CDP boundary discussed here.

# Related Documents

- `crm-foundations` — parent; this document deepens its Gap 1 (data-model rigidity) and Gap 4 (integration silos).
- `crm-sales-lead-management` — consumes the lead/opportunity data model and feeds duplicate/lead-matching concerns examined here.
- `crm-marketing-automation-consent` — depends on the consent data model and the record accuracy/dedup this document assesses.
- `crm-service-case-management` — shares the account/contact model and the case data whose quality this layer governs.
- `erp-foundations` — the ERP side of the CRM↔ERP master-data seam and finance/product master discussed under Gap 6.

# Revision History

| Version | Date | Author | Change | Approved By |
|---------|------|--------|--------|-------------|
| 0.1.0 | 2026-07-12 | Research Pipeline (virtual agent) | Initial draft — CRM data model, quality & integration capability deep-dive; six assessed design gaps developing crm-foundations Gaps 1 and 4. | — |
| 1.0.0 | 2026-07-12 | Orchestrator (virtual agent) | Approved under standing auto-approve mandate (Cluster 3, CRM depth); full QA green; independent link re-verification. Frozen in release 0.4.0. | Human reviewer (standing mandate) |
