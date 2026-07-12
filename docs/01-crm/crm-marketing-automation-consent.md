---
id: crm-marketing-automation-consent
title: "CRM Marketing Automation & Consent (UK & EU): Capabilities & Design Gaps"
version: 1.0.0
status: approved
confidence: Medium
category: CRM
topic: "CRM Marketing Automation & Consent"
market: "UK, EU"
document_type: capability-deep-dive
created: 2026-07-12
updated: 2026-07-12
review_due: 2027-07-12
sources_verified: 2026-07-12
supersedes: null
related: [crm-foundations, crm-sales-lead-management, crm-service-case-management, crm-data-integration]
tags: [crm, marketing-automation, consent, pecr, uk-gdpr, eprivacy, soft-opt-in, preference-centre, dsar, erasure, suppression, dark-patterns]
vendors_reviewed: [HubSpot Marketing Hub, Salesforce Marketing Cloud Engagement, Salesforce Marketing Cloud Account Engagement (Pardot), Microsoft Dynamics 365 Customer Insights - Journeys, Zoho Marketing Automation / Campaigns, Mailchimp, Dotdigital]
---

<!--
  GENRE = analysis / gap study. Cardinal rule: never let a judgement wear the
  costume of a fact. Documented Capability, Standards & Interoperability and
  User-Reported Pain Points are the CITED evidence layer (vendor docs, ICO/EDPB
  guidance, named dated reviews, all with working links). Assessed Design Gaps
  and Opportunity & Recommendations are the labelled JUDGEMENT layer — each gap
  confidence-rated and pointed back to the evidence. Section order is enforced by
  scripts/validate.py. This is a DEEP DIVE beneath crm-foundations Gap 2
  ("consent and lawful basis are bolted on, not native"); it does not restate the
  parent.
-->

# Document Control

| Field | Value |
|-------|-------|
| Document ID | crm-marketing-automation-consent |
| Version | 1.0.0 |
| Status | approved (frozen in release 0.4.0) |
| Confidence | Medium |
| Category | CRM |
| Market | UK, EU |
| Owner | Enterprise-Software Research Pipeline |
| Created | 2026-07-12 |
| Updated | 2026-07-12 |
| Review due | 2027-07-12 |
| Vendors reviewed | HubSpot Marketing Hub, Salesforce Marketing Cloud Engagement, Salesforce Marketing Cloud Account Engagement (Pardot), Microsoft Dynamics 365 Customer Insights - Journeys, Zoho Marketing Automation / Campaigns, Mailchimp, Dotdigital |

# Executive Summary

Marketing automation is the engine room of the modern CRM: email campaigns, multi-step journeys and workflows, list segmentation, lead nurturing, forms and landing pages, and behavioural lead scoring. Under UK and EU law that engine cannot lawfully run without a consent and lawful-basis layer wrapped tightly around it — UK GDPR lawful basis per purpose, the PECR electronic-mail rules (consent, or the narrow "soft opt-in"), and, in the EU, the ePrivacy regime [1][2][3][4][7][8][9]. This document goes beneath `crm-foundations` Gap 2 to examine how seven representative products — HubSpot, Salesforce Marketing Cloud Engagement, Salesforce Account Engagement (Pardot), Microsoft Dynamics 365 Customer Insights - Journeys, Zoho, Mailchimp and Dotdigital — actually model that layer, and where the model falls short.

**The gap thesis, stated up front and as a judgement:** across most of the market, consent is modelled as a *stored attribute of a contact* — a flag, a status field, a subscription object — rather than as a *first-class gate on the act of sending*. The send pipeline will fire on a segment unless the operator has separately configured it to respect consent; enforcement is opt-in, not default. HubSpot only blocks non-consented sends if the administrator turns on data-privacy settings *and* ticks "only send to contacts with a legal basis" [13]; Microsoft's consent engine ships an explicit "Disabled" enforcement model that "turns off consent checks and lets all messages be delivered" [27]; and honouring a Salesforce subscriber's preference depends on the marketer building suppression into each send [21][22]. Microsoft's compliance-profile / purpose / topic hierarchy is the notable counter-example that proves consent *can* be designed as a native gate [27][28]. The costume-of-a-fact risk here is real: a product can be described, truthfully, as "GDPR-ready" while shipping defaults under which a lawful send and an unlawful one look identical to the operator.

Document-level confidence is **Medium**: the capability layer rests on primary vendor documentation and the obligation layer on ICO/EDPB primary guidance, both strong; but the cross-vendor gap synthesis is analysis, several claims turn on default *configuration* behaviour that varies by edition and tenant, and no independent audit of live consent-enforcement defaults across these products was located, so individual gaps are rated Medium or lower.

# Key Takeaways

- Every product ships the same marketing-automation core — segmented email, journeys/workflows, forms, landing pages and lead scoring — so the UK/EU differentiator is the *consent layer*, not the automation itself *(documented)* [15][16][17][18][19][26][30][31][32][33].
- Consent is predominantly modelled as **a contact attribute (flag/status/subscription), and enforcement on send is a separate, opt-in setting** — the pipeline's default is to send *(documented)* [13][21][22][27].
- **Microsoft's compliance-profile → purpose → topic hierarchy is the strongest native model**, storing consent per contact point (email/phone) and enforcing it per purpose with Restrictive / Nonrestrictive / Disabled modes — the design most of the market lacks *(documented)* [27][28][29].
- **Lawful-basis-per-purpose is tracked coarsely**: platforms offer a single legal-basis field or a set of subscription types loosely mapped to purposes, not a true purpose lattice; Zoho exposes the six lawful bases as a field, HubSpot ties legal basis to subscription type *(documented)* [12][13][34].
- **The PECR "soft opt-in" is under-modelled**: its three statutory conditions (obtained in the course of a sale/negotiation, similar products/services, opt-out at every message) reduce, in-product, to a boolean legal-basis label the operator asserts *(documented obligation; assessed gap)* [1][2].
- **Preference centres skew coarse or overwhelming**: a global unsubscribe alongside a "wall of checkboxes" nudges recipients to opt out of everything, and erasure collides with the suppression record you must keep to honour that opt-out *(documented + practitioner)* [24][44][45].
- **DSAR/erasure propagation into live campaigns and suppression is incomplete by design**: vendors provide data-subject-request tooling, but erasing a contact can strand queued sends or, worse, re-enable marketing on re-import unless a suppression record is deliberately retained *(assessed, evidence-led)* [5][6][21][44].
- **ePrivacy is a Directive, so consent rules vary by member state**, yet products present a single consent model with no jurisdiction awareness — a cross-border gap for any UK+EU sender *(documented obligation; assessed gap)* [9].
- **Dark-pattern-adjacent defaults persist**: single opt-in as the default, pre-checked or bundled consent, and unsubscribe friction sit in tension with ICO/EDPB guidance and the academic record on consent dark patterns *(documented + academic)* [3][11][38][47].

# Purpose

This document answers, for a CRM/marketing buyer, a product team or a researcher: *how do UK/EU marketing-automation products actually model consent and lawful basis around the send pipeline, and — as labelled analysis — where do those designs fall short of PECR, UK GDPR and EU ePrivacy obligations?* It develops `crm-foundations` Gap 2 ("consent and lawful basis are bolted on, not native") from a one-line finding into a mechanism-level study: how consent is stored, whether it gates a send, how lawful basis is tracked per purpose, how the soft opt-in is (not) modelled, how preference centres and suppression behave, and how erasure/DSAR requests propagate into live marketing data. It is vendor-neutral and spans the SME → enterprise spectrum.

# Scope

**In scope:** the marketing-automation capability set — email campaign building and sending, journeys/workflows, segmentation/lists, lead nurturing, forms and landing pages, and lead scoring — *and* the consent/compliance layer that UK/EU law requires around it: UK GDPR lawful basis (Art. 6) and consent standard (Art. 7); the PECR electronic-mail marketing rules including the soft opt-in; EU ePrivacy (Directive 2002/58/EC); consent capture, preference centres and double opt-in; suppression and unsubscribe; and the propagation of erasure and subject-access requests into marketing data. Vendors anchoring the evidence: HubSpot Marketing Hub, Salesforce Marketing Cloud Engagement, Salesforce Account Engagement (Pardot), Microsoft Dynamics 365 Customer Insights - Journeys, Zoho (Marketing Automation / Campaigns), Mailchimp and Dotdigital (UK), chosen to span SME → mid-market → enterprise and to include a UK-native specialist.

**Out of scope:** the sales/lead-management pipeline mechanics (see `crm-sales-lead-management`); service/case management (`crm-service-case-management`); the integration and data-residency architecture (`crm-data-integration`), referenced here only where a consent record must cross a system boundary; cookie-consent/CMP mechanics on the website (touched only where a form drops a marketing cookie); SMS/telephone/postal channels except where they share the consent model; and non-UK/EU regimes. Capability statements are a snapshot as of the 2026-07-12 verification date and current editions; marketing-automation feature sets and consent tooling move quarterly.

# Definitions

Shared terms of art (CRM, Marketing automation, Lawful basis, Consent (UK GDPR), Soft opt-in, PECR) are defined once in the repository `GLOSSARY.md` and used here unchanged. Document-specific or narrowed usages:

- **Send gate** — the point in the automation pipeline at which a product decides whether a given message may lawfully be sent to a given contact. A gate is *native* if the pipeline refuses to send without a valid basis by default, and *bolted-on* if enforcement depends on separately-enabled configuration.
- **Consent object/flag** — the data structure a product uses to record permission: a boolean opt-out flag, a status per subscription type, a compliance-profile/purpose record, or a discrete consent object.
- **Purpose** — a specific reason for processing/contacting (e.g. "product newsletter", "event invitations"), against which lawful basis and consent should be recorded, per the UK GDPR requirement to identify a basis for *each* purpose [4].
- **Suppression record** — the retained data that lets a product *not* contact someone who has opted out; note the tension with erasure, since honouring an opt-out requires keeping enough identifying data to recognise the person.
- **Enforcement model** — Microsoft's term for how strictly a purpose is applied on send (Restrictive / Nonrestrictive / Disabled); used generically here for any product's send-time strictness [27].

# Market Context

Marketing automation in the UK/EU is bought across three overlapping tiers. At the **SME end**, Mailchimp and Zoho compete on time-to-value and low entry price, with self-service audiences, signup forms and templated automations [32][36][38]. In the **mid-market**, HubSpot Marketing Hub is the category reference point, selling a unified contact record with subscription types, workflows, forms, landing pages and lead scoring [12][15][16][17][18]. At the **enterprise end**, Salesforce splits its offer between Marketing Cloud Engagement (high-volume B2C journeys) [19] and Account Engagement / Pardot (B2B nurturing) [23][24], while Microsoft positions Dynamics 365 Customer Insights - Journeys as the marketing surface of the Dataverse/Dynamics estate [26]. Dotdigital anchors a UK-native mid-market position with an explicitly UK/EU-compliance-first framing [40][41].

Two forces specific to UK/EU shape demand and are the reason this document exists. First, **PECR plus UK GDPR make lawful electronic-mail marketing a hard gate, not a nicety**: consent (or the narrow soft opt-in) is required for most unsolicited marketing email to individual subscribers, and the consent must meet the UK GDPR standard of freely given, specific, informed and unambiguous, as easy to withdraw as to give [1][2][3]. Second, **regulatory attention to consent UX is rising**: the ICO's direct-marketing guidance and the EDPB's guidelines on consent and on deceptive design patterns put default opt-ins, bundled consent and unsubscribe friction squarely in scope [3][10][11]. As `crm-foundations` observed, consent is the sharpest UK/EU differentiator in CRM; marketing automation is precisely where that differentiator is tested, because it is the subsystem that actually sends.

# Documented Capability

**Evidence layer — cited.** What these products documentably do, first for the automation core, then for the consent layer wrapped around it.

**1. The marketing-automation core is convergent.** Every anchor product documents the same building blocks. HubSpot documents forms [15], workflows for journeys and nurturing [16], lead scoring [17], and landing pages [18]. Microsoft documents Customer Insights - Journeys with marketing forms [31], journeys, segmentation and lead-scoring models [30]. Salesforce Marketing Cloud Engagement documents high-volume email, subscriber management and journey building [19], while Account Engagement (Pardot) documents B2B email, nurturing and email preference pages [24]. Zoho documents Marketing Automation as a product with journeys, segmentation and lead management [32][33]. Mailchimp documents audiences, signup forms and automations [36][39]. Dotdigital documents preference-driven programs and consent-aware contact management [40][42]. The core is a commodity; the consent layer is where designs diverge.

**2. Consent is captured, stored and (variably) enforced.** HubSpot models consent through *subscription types* — categories of communication a contact opts into — and, when GDPR functionality is switched on, adds legal-basis tracking (consent vs legitimate interest) to the contact record [12][13]. Crucially, HubSpot's own documentation states that only when data-privacy settings are on *and* the "only allow marketing emails to be sent to contacts who have a legal basis to communicate" option is selected are sends restricted to contacts with a valid basis and an opted-in status [13] — i.e. enforcement is a setting, not a default. Contacts manage their own state through messaging-subscription preferences [14].

Microsoft models consent as a **compliance profile → purpose → topic hierarchy**, storing consent *per contact point* (each email address or phone number, not per contact record), and enforcing each purpose with an explicit **enforcement model**: *Restrictive* sends only on explicit opt-in, *Nonrestrictive* sends unless the address has opted out, and *Disabled* "turns off consent checks and lets all messages be delivered" [27][28]. Business-unit and compliance-profile settings support multi-brand senders [29]. This is the most granular native model in the set.

Salesforce provides consent tooling on both marketing products and at the platform layer. Marketing Cloud Engagement documents user/subscriber preferences [20], unsubscribe handling and list-management [21], and a Data Protection and Privacy toolset for honouring subject rights [22]. Account Engagement documents Consent Management for Account Engagement [23] and email preference pages [24]. At the core CRM layer, Salesforce's Consent Management data model records channel-level preferences on the Individual object [25].

Zoho Campaigns documents GDPR features — enabling consent management, recording one of the six lawful bases, and gathering consent through forms — with double opt-in available [34][35]. Mailchimp documents GDPR-compliant signup forms that capture per-purpose consent [36], and both single and double opt-in as configurable options [37][38]. Dotdigital documents recording consent for contacts (its ConsentInsight data), GDPR-compliance features, and marketing-preference management [40][41][42].

**3. Double opt-in and preference centres are widely available but not uniformly default.** Mailchimp documents double opt-in as an option and is explicit that single opt-in adds subscribers immediately without a confirmation step [37][38]. HubSpot, Salesforce Account Engagement and Dotdigital all document preference centres / subscription management that let a contact choose what they receive rather than only opt out wholesale [14][24][42].

| Consent capability | HubSpot | Salesforce (MCE / Pardot) | Microsoft CI-Journeys | Zoho | Mailchimp | Dotdigital |
|---|---|---|---|---|---|---|
| Consent model | Subscription types + legal-basis field [12][13] | Preferences/lists; Consent Mgmt; Individual object [20][23][25] | Compliance profile → purpose → topic, per contact point [27][28] | GDPR settings; six lawful bases as field [34] | Per-purpose GDPR form fields [36] | ConsentInsight + marketing preferences [40][42] |
| Native send gate (default) | Opt-in setting, off by default [13] | Marketer must build suppression into send [21][22] | Enforcement model per purpose (incl. Disabled) [27] | Consent management must be enabled [34] | Opt-in status on audience [37] | Preference/consent-driven programs [42] |
| Double opt-in | Documented [12] | Account Engagement forms | Double opt-in transition documented [28] | Documented [34][35] | Documented; single opt-in default [37][38] | Documented [40] |
| Preference centre | Subscription preferences [14] | Email preference pages [24] | Preference-centre form type [31] | Subscription management [35] | Update-profile / preferences [39] | Marketing preferences [42] |
| Subject-rights tooling | Data privacy settings [13] | Data Protection & Privacy tools [22] | Consent + DSR guidance [27] | Erase via unsubscribe footer [34] | Audience management [39] | GDPR-compliance features [41] |

# Standards & Interoperability

There is **no cross-vendor standard for a consent record**. Each product models consent, purpose and preference proprietarily — HubSpot subscription types [12], Microsoft compliance profiles/purposes [27], Salesforce's Individual/Consent objects [25], Dotdigital ConsentInsight [40] — so a consent state is not portable between platforms, and a migration re-implements the entire consent model by hand. This is a structural lock-in at the level of *permission*, above the data layer, and it is the reason erasure and re-import are so error-prone (see Gaps 5 and 6). Interoperability that *does* exist is generic: contact and consent data move over REST APIs (each vendor publishes its own), forms post to the platform, and unsubscribe is carried by the email **List-Unsubscribe** header (IETF RFC 8058 one-click) that Marketing Cloud Engagement's unsubscribe handling relies on [21]. The obligation layer, by contrast, *is* standardised — PECR [7], UK/EU GDPR [8] and the ePrivacy Directive [9] are common texts — but none of them prescribes a machine-readable consent schema, so the "similar products", "in the course of a sale" and "specific purpose" conditions live only in prose and must be encoded, differently, by each product and each customer.

# User-Reported Pain Points

**Evidence layer — cited, attributed and dated.** Documented friction in the consent layer.

**Suppression is not the same as consent, and teams learn this the hard way.** The Pedowitz Group's practitioner guidance *Why does unsubscribing a contact require more than email suppression?* argues that a B2B organisation relying on email suppression alone saw "rising complaints from contacts still getting ads and sales touches," because suppressing a marketing email does not stop other automated or sales-driven contact — a gap between what operators think "unsubscribe" does and what the platform actually gates [44]. This is precisely the "consent is a flag, not a gate" pattern, reported from the field.

**Preference centres degrade into a wall of checkboxes, so recipients opt out of everything.** CRM Curator's practitioner analysis of HubSpot subscription-type governance observes that once a preference centre carries too many subscription types it "becomes a wall of checkboxes and unsubscribers tend to hit 'unsubscribe from all' rather than read the menu," and that a global "unsubscribe all" then opts the contact out of every subscription type in the portal [45]. Granularity intended to *preserve* permission instead accelerates its total loss — and the same articles document that a coarse setup under-serves the lawful-basis audit trail that GDPR functionality is meant to create [45].

**The enterprise consent stack is hard enough that specialists are required.** Independent voice-of-customer for Salesforce Account Engagement (Pardot) repeatedly cites a steep learning curve, a non-intuitive interface and setup that needs consultant or admin support before consent, scoring and preference configuration behave correctly; PeerSpot's aggregated Account Engagement reviews record complexity and configuration burden as recurring themes [43], and G2's Account Engagement review corpus echoes the steep-learning-curve and complex-setup sentiment [46]. Configuration difficulty is itself a compliance risk: a consent model that only specialists can wire correctly is a consent model that ordinary teams misconfigure.

# Assessed Design Gaps

**Judgement layer — labelled analysis, not cited fact.** Each gap states its evidence basis, a confidence rating specific to that gap, and the practical consequence. Sub-headings are the gaps themselves.

## Gap 1 — Consent is a stored attribute, not a gate on send

- **Gap:** most products model consent as a property of the contact (a flag, status or subscription) and treat *enforcement on send* as separately-enabled configuration; the pipeline's default behaviour is to send to whoever is in the segment.
- **Evidence basis:** HubSpot restricts sends to contacts with a legal basis only when data-privacy settings are on *and* the corresponding option is ticked [13]; Microsoft ships an explicit *Disabled* enforcement model that turns consent checks off entirely [27]; Marketing Cloud Engagement honours a preference only if the marketer builds suppression/exclusion into the send [21][22]; the field-reported "suppression ≠ consent" failure mode corroborates it [44]. Microsoft's Restrictive purpose model [27][28] shows a native gate is achievable, which is why this is a design choice, not a technical necessity.
- **Confidence:** Medium-High. The per-product enforcement mechanics are primary-documented; "default is to send" is a reading of default configuration that varies by tenant and edition, hence not High.
- **So what:** under default settings a lawful send and an unlawful one are indistinguishable to the operator, so PECR/UK GDPR exposure depends on an administrator having found and enabled the right checkbox — a fragile foundation for a legal gate.

## Gap 2 — Lawful-basis-per-purpose tracking is coarse

- **Gap:** UK GDPR requires a lawful basis for *each* processing purpose [4], but products track basis at the grain of a single contact field or a flat set of subscription types, not a true purpose-by-basis lattice.
- **Evidence basis:** HubSpot ties legal basis to subscription type and contact [12][13]; Zoho exposes the six lawful bases as a selectable field [34]; only Microsoft's purpose/topic hierarchy approaches per-purpose modelling [27][28]. Nothing in the mainstream model records a *different* basis for the same contact across different purposes cleanly, nor evidences the basis at the moment of each send.
- **Confidence:** Medium. Well-supported that the grain is coarse for most; Microsoft is a genuine exception that softens the "market-wide" claim.
- **So what:** controllers cannot readily demonstrate which basis justified which message — the exact accountability UK GDPR Art. 6/7 demands — so an ICO challenge meets a spreadsheet reconstruction rather than a system-of-record answer.

## Gap 3 — The PECR soft opt-in is under-modelled

- **Gap:** the soft opt-in has three cumulative statutory conditions — details obtained *in the course of a sale or negotiations for a sale*, marketing of *similar products/services only*, and a *simple opt-out in every message* [1][2] — yet in-product it collapses to a boolean "legitimate interest / consent" label the operator asserts, with no structural check of the conditions.
- **Evidence basis:** ICO sets the three conditions explicitly [1][2]; the vendor consent models record a basis label [12][13][34] but none documents modelling of "similar products", the sale/negotiation origin, or an automatic tie between soft-opt-in eligibility and the specific product line marketed.
- **Confidence:** Medium. The obligation is primary-cited; the "no product models the conditions" claim argues partly from absence of documented capability.
- **So what:** teams claim soft opt-in as a catch-all lawful basis for cold-ish lists it does not actually cover, converting a narrow exemption into a de-facto default and inviting exactly the enforcement PECR is tightening.

## Gap 4 — Preference-centre granularity is coarse or self-defeating

- **Gap:** preference centres oscillate between too coarse (a single global unsubscribe) and too fine (a wall of checkboxes that pushes recipients to "unsubscribe from all"), and few designs default to a middle that preserves useful, purpose-specific permission.
- **Evidence basis:** documented global unsubscribe alongside per-type subscription management [14][24]; the practitioner finding that excess subscription types drive "unsubscribe from all" behaviour [45]; the same governance analysis ties this to a weakened audit trail [45].
- **Confidence:** Medium. Rests on documented capability plus a named practitioner source; the behavioural claim is illustrative, not measured across vendors.
- **So what:** the tool meant to *retain* permission granularly instead accelerates blanket opt-out, shrinking the lawful audience and destroying the purpose-level consent record that Gap 2 already found thin.

## Gap 5 — Erasure/DSAR propagation into live campaigns and suppression is incomplete and self-contradictory

- **Gap:** honouring erasure (Art. 17) requires deleting personal data, but honouring an opt-out requires *retaining* enough identity to suppress future sends — and products provide DSR tooling without guaranteeing that an erasure propagates cleanly into queued journeys, in-flight sends, and the suppression list, or that a subsequent re-import will not resurrect the contact as marketable.
- **Evidence basis:** ICO sets the one-month erasure and subject-access duties and the duty to notify recipients [5][6]; vendors document DSR/data-protection tooling [13][22][34] but the interaction between erasure, retained suppression, live journeys and re-import is not documented as a solved, atomic operation; the "suppression ≠ consent / re-marketing on re-import" failure mode is reported in practice [44]. Marketing Cloud Engagement's separation of unsubscribe/list state from contact data illustrates where the seam sits [21].
- **Confidence:** Medium. The obligations and the individual capabilities are cited; the "propagation is incomplete" claim is reasoned from documented seams rather than a measured failure rate — recorded as an Open Question.
- **So what:** a data subject who asked to be erased can reappear in a later import and be marketed to again, or a queued journey can fire after erasure — both reportable breaches that look, in the tool, like normal operation.

## Gap 6 — Cross-border / ePrivacy variation is not modelled

- **Gap:** ePrivacy is a Directive, so the electronic-marketing consent rules (the existence and scope of a soft opt-in, B2B-corporate vs individual treatment, prior-consent requirements) vary by member state [9], yet products present one consent model with no jurisdiction awareness for a sender addressing UK *and* multiple EU markets.
- **Evidence basis:** the ePrivacy Directive is a directive requiring national transposition [9], against a single per-product consent model [12][27][34]; none of the vendor docs reviewed documents per-jurisdiction consent rule variation as a built-in capability.
- **Confidence:** Medium-Low. The legal premise is primary-cited; the "no product models it" claim argues from absence and from the reviewed doc set, not exhaustive testing.
- **So what:** a UK+EU sender either over-restricts (losing lawful reach) or applies UK soft-opt-in logic in states that do not permit it, and the platform offers no guard-rail either way.

## Gap 7 — Dark-pattern-adjacent defaults persist

- **Gap:** default settings and UX patterns still nudge toward more marketing than a free, specific, informed choice would yield — single opt-in as the default, pre-checked or bundled consent on forms, and unsubscribe friction — in tension with the ICO/EDPB standard for valid consent.
- **Evidence basis:** ICO requires consent to be unambiguous and rejects pre-ticked boxes/default opt-in [3]; the EDPB's consent guidelines and its deceptive-design-patterns guidelines set the bar and name the anti-patterns [10][11]; Mailchimp documents single opt-in (no confirmation step) as an available and low-friction default [37][38]; the academic record (Nouwens et al.) demonstrates how default and design choices measurably inflate "consent" [47].
- **Confidence:** Medium. Obligations and the single-opt-in default are cited; that products *ship* dark patterns is partly a characterisation of configurable UX, so not High.
- **So what:** a form that technically "captures consent" may capture consent that is not valid under UK GDPR, so the entire downstream audience rests on a basis an ICO auditor could void — the worst kind of silent compliance debt.

# Opportunity & Recommendations

**Forward-looking — separated from the evidence above.**

- **Consent as a native send gate.** The clearest product opportunity targets Gap 1: make the pipeline *refuse to send by default* without a valid, purpose-specific basis, with the permissive mode the deliberate exception — Microsoft's Restrictive enforcement model [27] is the template the rest of the market could adopt. A send should carry its lawful basis as a first-class, logged attribute of the *message*, not merely the contact.
- **Purpose-first data model.** Against Gaps 2 and 3, model lawful basis per purpose and encode the soft-opt-in conditions structurally — bind soft opt-in to the originating product line and the sale/negotiation event, and refuse to extend it to dissimilar products — so the exemption is enforced, not asserted.
- **Preference centres that default to a sensible middle.** Against Gap 4, cap visible subscription types, group them by purpose, and offer "pause/downgrade" alternatives to a single scorched-earth unsubscribe, while still honouring one-click opt-out.
- **Atomic erasure with retained suppression.** Against Gap 5, treat an erasure as a single operation that redacts personal data, cancels queued and in-flight sends, and writes a minimal, hashed suppression token that survives re-import — so a re-uploaded contact stays suppressed without retaining a full profile.
- **Jurisdiction-aware consent.** Against Gap 6, let a sender tag markets and apply the correct electronic-marketing rules per recipient jurisdiction, defaulting to the stricter rule when ambiguous.
- **Anti-dark-pattern defaults.** Against Gap 7, ship unchecked, unbundled, specific consent as the default form state and double opt-in as the recommended path, with the audit trail the ICO expects.
- **Buyer work-arounds now:** during evaluation, run a *consent drill* — attempt to send to a non-consented contact under default settings and see whether the tool stops you; test an erasure followed by a re-import; and inspect whether the soft opt-in is anything more than a label. Treat consent configuration as a funded project with named ownership, not a switch.

# Vendor Landscape

Snapshot as of 2026-07-12; current editions. Consent tooling moves quickly — verify against live product versions and your own tenant's defaults.

| Vendor / product | Segment | Consent-layer strength (documented) | Native send gate | Notable friction (evidence-led) |
|---|---|---|---|---|
| HubSpot Marketing Hub | SME → mid-market | Subscription types + legal-basis tracking; self-service preferences [12][13][14] | Opt-in setting, off by default [13] | Preference-centre "unsubscribe all" behaviour [45] |
| Salesforce Marketing Cloud Engagement | Enterprise (B2C) | Subscriber preferences; unsubscribe; Data Protection & Privacy tools [20][21][22] | Marketer builds suppression into send [21] | Configuration depth; specialist-dependent |
| Salesforce Account Engagement (Pardot) | Enterprise (B2B) | Consent Management; email preference pages [23][24] | Preference pages honoured per config [24] | Steep learning curve, complex setup [43][46] |
| Microsoft D365 Customer Insights - Journeys | Enterprise | Compliance profile → purpose → topic; per-contact-point consent [27][28][29] | Per-purpose enforcement (Restrictive) [27] | *Disabled* enforcement model exists [27] |
| Zoho (Marketing Automation / Campaigns) | SME → mid-market | GDPR settings; six lawful bases; double opt-in [32][34][35] | Consent management must be enabled [34] | Basis modelled as a single field [34] |
| Mailchimp | SME | GDPR signup forms; single/double opt-in [36][37][38] | Opt-in status on audience [37] | Single opt-in default [38] |
| Dotdigital | Mid-market (UK) | ConsentInsight; marketing preferences; GDPR framing [40][41][42] | Preference/consent-driven programs [42] | Multi-consent preference centres partly custom [42] |

# Data Protection & Compliance Touchpoints

This capability *is* a data-protection touchpoint; the obligations below are load-bearing, not incidental.

- **Lawful basis (UK GDPR Art. 6).** Each marketing purpose needs an identified, documented basis; the controller must demonstrate which applies [4]. The EU GDPR text is the parallel obligation for EU processing [8].
- **Marketing consent and the soft opt-in (PECR).** PECR normally requires consent for unsolicited electronic-mail marketing to individual subscribers, taking its consent standard from the UK GDPR; the soft opt-in permits marketing similar products to existing customers whose details were obtained in the course of a sale/negotiation and who did not opt out, provided an opt-out is offered in every message [1][2]. PECR is SI 2003/2426 [7].
- **Consent quality (UK GDPR Art. 7).** Consent must be freely given, specific, informed and unambiguous, and as easy to withdraw as to give; pre-ticked boxes and default opt-in do not meet the standard, per ICO and EDPB guidance [3][10].
- **Deceptive design.** The EDPB's deceptive-design-patterns guidelines and the academic record on consent dark patterns bear directly on form and preference-centre UX [11][47].
- **Individual rights.** Erasure (Art. 17) and subject access carry one-month response duties and, for erasure, a duty to notify recipients of the data [5][6] — obligations that must reach into marketing lists, suppression records and live journeys.
- **EU ePrivacy.** Directive 2002/58/EC governs electronic-marketing consent at EU level and, as a directive, is transposed with national variation [9] — the basis for Gap 6.

# Integration & Architecture

Marketing automation sits at a busy seam: it ingests contacts and consent from web forms, the CRM sales record, imports and events; it writes campaign engagement back to the contact/lead record and to lead scores [17][30]; and it must reconcile consent state with the system of record (Salesforce's Account Engagement/CRM opt-out sync, or Microsoft's per-contact-point store on Dataverse) [21][27]. Two failure modes dominate. First, the **consent-reconciliation seam**: when marketing consent lives in one system and the sales/CRM opt-out in another, the two can diverge, and the documented resolution (e.g. Salesforce letting the CRM value overwrite Account Engagement's) is a precedence rule, not a merge — so a stale record can re-enable marketing [21][23]. Second, the **erasure/re-import seam** (Gap 5): because there is no portable consent schema [12][25][27][40], an erased contact re-imported from a spreadsheet or an integration arrives with no memory of its opt-out unless a suppression token was deliberately retained. Offline/edge behaviour is not relevant here; the architectural risk is entirely in cross-system consent state, which is why the `crm-data-integration` document is a necessary companion.

# Risks & Caveats

- **Default-configuration dependence.** Several gaps (1, 4, 7) turn on *default* settings, which vary by edition, tenant and how the customer configured them; a well-run tenant can close a gap this document flags at the product-default level. Read the gaps as "what the design makes easy", not "what every deployment does".
- **Vendor-marketing bias.** Capability claims come from vendor documentation describing intended behaviour; the practitioner and regulator sources are the counterweight, but buyers should test in their own tenant.
- **Source asymmetry.** Microsoft and HubSpot document their consent models unusually explicitly, so evidence tilts toward them; Zoho, Mailchimp and Dotdigital are cited more on capability than on independently-documented failure, and gaps generalise across them by reasoning.
- **Practitioner-sample limits.** Pedowitz [44] and CRM Curator [45] are named and dated but individually illustrative, not statistically representative; PeerSpot [43] is aggregate, and the G2 corpus [46] is bot-block-allowlisted (verify in-browser).
- **Evidence-absence gaps.** Gaps 3, 5 and 6 argue partly from the *absence* of documented capability and are rated Medium or lower accordingly; a hands-on tenant audit could confirm or overturn them.
- **Regulatory movement.** UK direct-marketing reform and EU ePrivacy proposals are live; the obligation layer may shift within this document's review cycle.

# Evaluation Criteria

Questions a buyer or product team should ask to test a product against the gaps above:

1. **Consent drill (Gap 1).** Under default settings, attempt to send a campaign to a contact with no recorded consent. Does the tool *stop* the send, warn, or send silently [13][27]?
2. **Purpose grain (Gap 2).** Can we record a *different* lawful basis for the same contact across two purposes, and evidence the basis that justified a specific send [4][27]?
3. **Soft opt-in (Gap 3).** Is the soft opt-in anything more than a label — does the tool tie it to the originating product line and enforce "similar products" [1][2]?
4. **Preference centre (Gap 4).** How many subscription types display, is there a middle option between "manage" and "unsubscribe all", and is one-click opt-out honoured [24][45]?
5. **Erasure propagation (Gap 5).** Erase a contact, then re-import it. Is it suppressed, or marketable again? Do queued journeys cancel [5][22]?
6. **Jurisdiction (Gap 6).** For a UK+EU list, can consent rules differ by recipient country, and what is the default when ambiguous [9]?
7. **Form defaults (Gap 7).** Out of the box, are consent checkboxes unchecked, unbundled and specific, and is double opt-in offered [3][37]?

# Implementation Checklist

- [ ] Map every marketing *purpose* and its lawful basis before configuring, and confirm the tool can store basis at that grain [4].
- [ ] Turn on consent enforcement explicitly (do not assume it is default) and verify with the consent drill [13][27].
- [ ] Configure the soft opt-in only where its three conditions genuinely hold, and document the sale/negotiation origin per list [1][2].
- [ ] Design the preference centre for a sensible middle: purpose-grouped, capped, with pause/downgrade and honoured one-click unsubscribe [24][45].
- [ ] Define the erasure runbook end-to-end — queued sends, live journeys, suppression token, re-import behaviour — and test it [5][22].
- [ ] For UK+EU sending, record per-market consent rules and set the default to the stricter rule [9].
- [ ] Audit form defaults against the ICO/EDPB standard: unchecked, unbundled, specific consent; double opt-in where practical [3][10][37].
- [ ] Fund consent configuration as an owned project — the enterprise stacks need specialist setup [43][46].

# Open Questions

- Under *default* settings, how many of these products actually block a non-consented send versus sending silently? This document infers "sends by default" from documented enforcement being opt-in [13][27]; a tenant-by-tenant audit would confirm it.
- How completely does an erasure propagate into queued journeys, in-flight sends and suppression, product by product [5][22]? No independent test located.
- Does any mainstream product model the PECR soft-opt-in *conditions* (not just a basis label), and if not, what is the compliance cost in practice [1][2]?
- How do senders addressing UK + multiple EU states handle per-jurisdiction ePrivacy variation today, given no product models it [9]?
- What is the measured effect of preference-centre design on opt-out rates and on the validity of the resulting consent [45][47]?

# References

Cited sources, numbered contiguously. Every marker resolves here; every entry is cited in the text. Links verified 2026-07-12.

**Primary Sources** — vendor documentation, official product/release notes, standards texts, regulator guidance.

- [1] **ICO** — *How do we comply with the PECR electronic mail marketing rules? (soft opt-in)*. https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-direct-marketing-using-electronic-mail/how-do-we-comply-with-the-pecr-electronic-mail-marketing-rules/. Accessed 2026-07-12.
- [2] **ICO** — *Guide to PECR: electronic mail marketing*. https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guide-to-pecr/electronic-and-telephone-marketing/electronic-mail-marketing/. Accessed 2026-07-12.
- [3] **ICO** — *Consent (UK GDPR lawful basis)*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/consent/. Accessed 2026-07-12.
- [4] **ICO** — *A guide to lawful basis (UK GDPR)*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/a-guide-to-lawful-basis/. Accessed 2026-07-12.
- [5] **ICO** — *Right to erasure (UK GDPR)*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/individual-rights/right-to-erasure/. Accessed 2026-07-12.
- [6] **ICO** — *Right of access (subject access requests)*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/right-of-access/. Accessed 2026-07-12.
- [7] **legislation.gov.uk** — *Privacy and Electronic Communications (EC Directive) Regulations 2003 (SI 2003/2426)*. https://www.legislation.gov.uk/uksi/2003/2426/contents/made. Accessed 2026-07-12.
- [8] **EUR-Lex** — *Regulation (EU) 2016/679 (GDPR), consolidated text*. https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng. Accessed 2026-07-12.
- [9] **EUR-Lex** — *Directive 2002/58/EC (ePrivacy Directive)*. https://eur-lex.europa.eu/eli/dir/2002/58/oj/eng. Accessed 2026-07-12.
- [10] **EDPB** — *Guidelines 05/2020 on consent under Regulation 2016/679*. https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-052020-consent-under-regulation-2016679_en. Accessed 2026-07-12.
- [11] **EDPB** — *Guidelines 03/2022 on deceptive design patterns in social media platform interfaces*. https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-032022-deceptive-design-patterns-social-media_en. Accessed 2026-07-12.
- [12] **HubSpot** — *Set up email subscription types*. https://knowledge.hubspot.com/marketing-email/set-up-email-subscription-types. Accessed 2026-07-12.
- [13] **HubSpot** — *Manage data privacy settings in your HubSpot account (turn on GDPR functionality)*. https://knowledge.hubspot.com/privacy-and-consent/how-do-i-turn-on-gdpr-functionality-in-my-hubspot-account. Accessed 2026-07-12.
- [14] **HubSpot** — *Manage your contacts' messaging subscriptions*. https://knowledge.hubspot.com/records/manage-your-subscription-preferences-and-types. Accessed 2026-07-12.
- [15] **HubSpot** — *Create forms*. https://knowledge.hubspot.com/forms/create-forms. Accessed 2026-07-12.
- [16] **HubSpot** — *Create workflows*. https://knowledge.hubspot.com/workflows/create-workflows. Accessed 2026-07-12.
- [17] **HubSpot** — *Build lead scores to qualify contacts, companies, and deals*. https://knowledge.hubspot.com/scoring/build-lead-scores. Accessed 2026-07-12.
- [18] **HubSpot** — *Create and customize pages (landing pages)*. https://knowledge.hubspot.com/website-and-landing-pages/create-and-customize-pages. Accessed 2026-07-12.
- [19] **Salesforce** — *Marketing Cloud Engagement*. https://help.salesforce.com/s/articleView?id=mktg.mc_overview_marketing_cloud.htm&type=5. Accessed 2026-07-12.
- [20] **Salesforce** — *Marketing Cloud Engagement User Preferences*. https://help.salesforce.com/s/articleView?id=mktg.mc_overview_user_pref.htm&type=5. Accessed 2026-07-12.
- [21] **Salesforce** — *Unsubscribes in Marketing Cloud Engagement*. https://help.salesforce.com/s/articleView?id=mktg.mc_co_unsubscribes.htm&type=5. Accessed 2026-07-12.
- [22] **Salesforce** — *Marketing Cloud Engagement Data Protection and Privacy*. https://help.salesforce.com/s/articleView?id=mktg.mc_es_data_protection_privacy.htm&type=5. Accessed 2026-07-12.
- [23] **Salesforce** — *Consent Management for Account Engagement (Pardot)*. https://help.salesforce.com/s/articleView?id=sf.consent_management_pardot.htm&type=5. Accessed 2026-07-12.
- [24] **Salesforce** — *Considerations for Using Email Preference Pages (Account Engagement)*. https://help.salesforce.com/s/articleView?id=mktg.pardot_emails_preference_center_considerations.htm&type=5. Accessed 2026-07-12.
- [25] **Salesforce** — *Consent Management data model (Individual object)*. https://help.salesforce.com/s/articleView?id=sf.consent_management_parent.htm&type=5. Accessed 2026-07-12.
- [26] **Microsoft** — *Customer Insights - Journeys overview*. https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/real-time-marketing-overview. Accessed 2026-07-12.
- [27] **Microsoft** — *Consent management overview (compliance settings)*. https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/real-time-marketing-compliance-settings. Accessed 2026-07-12.
- [28] **Microsoft** — *Manage consent for email, SMS (text), and custom channel messages*. https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/real-time-marketing-email-text-consent. Accessed 2026-07-12.
- [29] **Microsoft** — *Set up business units and compliance profiles for multi-brand businesses*. https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/real-time-marketing-business-unit-compliance. Accessed 2026-07-12.
- [30] **Microsoft** — *Create scoring models for Customer Insights - Journeys (lead scoring)*. https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/real-time-marketing-create-lead-scoring-model. Accessed 2026-07-12.
- [31] **Microsoft** — *Overview of Customer Insights - Journeys forms*. https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/real-time-marketing-form-overview. Accessed 2026-07-12.
- [32] **Zoho** — *Zoho Marketing Automation (product)*. https://www.zoho.com/marketingautomation/. Accessed 2026-07-12.
- [33] **Zoho** — *Zoho Marketing Automation features*. https://www.zoho.com/marketingautomation/features.html. Accessed 2026-07-12.
- [34] **Zoho** — *Zoho Campaigns features for GDPR compliance*. https://www.zoho.com/campaigns/gdpr/features.html. Accessed 2026-07-12.
- [35] **Zoho** — *Get consent from contacts (Zoho Campaigns online help)*. https://help.zoho.com/portal/en/kb/campaigns/user-guide/gdpr/articles/how-to-get-consent. Accessed 2026-07-12.
- [36] **Mailchimp** — *Collect consent with GDPR forms*. https://mailchimp.com/help/collect-consent-with-gdpr-forms/. Accessed 2026-07-12.
- [37] **Mailchimp** — *About double opt-in*. https://mailchimp.com/help/about-double-opt-in/. Accessed 2026-07-12.
- [38] **Mailchimp** — *Single opt-in vs. double opt-in*. https://mailchimp.com/help/single-opt-in-vs-double-opt-in/. Accessed 2026-07-12.
- [39] **Mailchimp** — *About signup form options*. https://mailchimp.com/help/about-signup-form-options/. Accessed 2026-07-12.
- [40] **Dotdigital** — *Record consent for your contacts*. https://support.dotdigital.com/en/articles/8199471-record-consent-for-your-contacts. Accessed 2026-07-12.
- [41] **Dotdigital** — *How Dotdigital helps with GDPR compliance*. https://support.dotdigital.com/en/articles/8199409-how-dotdigital-helps-with-gdpr-compliance. Accessed 2026-07-12.
- [42] **Dotdigital** — *How to use marketing preferences*. https://marketing.help.dotdigital.com/en/articles/8198838-how-to-use-marketing-preferences. Accessed 2026-07-12.

**Analyst & Market Research**

- None cited separately. Market structure and analyst positioning for the CRM/marketing category are covered in `market-uk-eu-landscape`; this document's evidence base is primary vendor/regulator documentation plus named practitioner and academic sources.

**Practitioner & User Evidence** — named review sites, forums, case studies (dated where possible).

- [43] **PeerSpot** — *Salesforce Marketing Cloud Account Engagement reviews* (aggregated voice-of-customer; complexity and configuration-burden themes). https://www.peerspot.com/products/salesforce-marketing-cloud-account-engagement-reviews. Accessed 2026-07-12.
- [44] **The Pedowitz Group** — *Why does unsubscribing a contact require more than email suppression?* (practitioner guidance). https://www.pedowitzgroup.com/why-does-unsubscribing-a-contact-require-more-than-email-suppression. Accessed 2026-07-12.
- [45] **CRM Curator** — *HubSpot Subscription Types: A Governance Model That Scales* (practitioner analysis of preference-centre granularity and audit trail). https://crmcurator.com/articles/hubspot/hubspot-subscription-types-governance/. Accessed 2026-07-12.
- [46] **G2** — *Salesforce Marketing Cloud Account Engagement reviews* (voice-of-customer; bot-block allowlisted — verify in-browser). https://www.g2.com/products/salesforce-marketing-cloud-account-engagement/reviews. Accessed 2026-07-12.

**Academic Sources**

- [47] **Nouwens, M.; Liccardi, I.; Veale, M.; Karger, D.; Kagal, L.** — *Dark Patterns after the GDPR: Scraping Consent Pop-ups and Demonstrating their Influence* (CHI 2020; arXiv:2001.02479). https://arxiv.org/abs/2001.02479. Accessed 2026-07-12.

**Further Reading**

See the dedicated section below.

# Further Reading

Non-cited background:

- ICO — *Guide to PECR* (overview of the electronic-marketing and cookie rules): <https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guide-to-pecr/>.
- ICO — *Direct marketing guidance hub*: <https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/direct-marketing-guidance/>.
- GDPR article text in readable form — Article 6 (lawful basis) and Article 7 (consent): <https://gdpr-info.eu/art-6-gdpr/> and <https://gdpr-info.eu/art-7-gdpr/>.

# Related Documents

- `crm-foundations` — parent; this document deepens its Gap 2 ("consent and lawful basis are bolted on, not native").
- `crm-sales-lead-management` — the lead/pipeline layer that feeds and consumes marketing-automation scoring and consent.
- `crm-service-case-management` — service messaging shares the consent model and preference centre.
- `crm-data-integration` — the cross-system consent-reconciliation and erasure/re-import architecture on which Gaps 5 and 6 depend.

# Revision History

| Version | Date | Author | Change | Approved By |
|---------|------|--------|--------|-------------|
| 0.1.0 | 2026-07-12 | Research Pipeline (virtual agent) | Initial draft — marketing-automation & consent capability deep-dive; seven assessed design gaps developing crm-foundations Gap 2. Awaiting QA and human approval gate. | — |
| 1.0.0 | 2026-07-12 | Orchestrator (virtual agent) | Approved under standing auto-approve mandate (Cluster 3, CRM depth); full QA green; independent link re-verification. Frozen in release 0.4.0. | Human reviewer (standing mandate) |
