---
id: fsm-mobile-offline
title: "FSM Mobile Experience & Offline Operation (UK & EU): Capabilities & Design Gaps"
version: 1.0.0
status: approved
confidence: Medium
category: FSM
topic: "FSM Mobile Experience & Offline"
market: "UK, EU"
document_type: capability-deep-dive
created: 2026-07-12
updated: 2026-07-12
review_due: 2027-07-12
sources_verified: 2026-07-12
supersedes: null
related: [fsm-foundations, fsm-scheduling-dispatch, fsm-work-orders-parts, fsm-assets-iot-predictive, fsm-contracts-slas-billing]
tags: [fsm, field-service, mobile, offline, sync, conflict-resolution, data-capture, rugged-devices, battery, attachments]
vendors_reviewed: [Salesforce Field Service, Microsoft Dynamics 365 Field Service, ServiceNow FSM, ServiceTitan, BigChange, Commusoft, Joblogic]
---

<!--
  GENRE = analysis / gap study. Evidence layer (Documented Capability,
  User-Reported Pain Points) is cited to vendor docs, vendors' own known-issue /
  troubleshooting pages, standards, and named/dated forum sources with working
  links. Judgement layer (Assessed Design Gaps, Opportunity & Recommendations)
  is labelled analysis, each gap confidence-rated and pointed back to evidence.
  Section order below is enforced by scripts/validate.py.
-->

# Document Control

| Field | Value |
|-------|-------|
| Document ID | fsm-mobile-offline |
| Version | 1.0.0 |
| Status | approved (frozen in release 0.3.0) |
| Confidence | Medium |
| Category | FSM |
| Market | UK, EU |
| Owner | Enterprise-Software Research Pipeline |
| Created | 2026-07-12 |
| Updated | 2026-07-12 |
| Review due | 2027-07-12 |
| Vendors reviewed | Salesforce Field Service, Microsoft Dynamics 365 Field Service, ServiceNow FSM, ServiceTitan, BigChange, Commusoft, Joblogic |

# Executive Summary

This is the deep dive behind the parent foundation document's central thesis: in Field Service Management (FSM), **offline reliability is the load-bearing capability for field work, and it is the one current designs most consistently under-deliver.** The parent (`fsm-foundations`) established that the leading platforms document offline operation and that their own support pages record it failing; this document goes further, reading the vendors' *own* offline-architecture, known-issue and troubleshooting documentation closely to locate *where in the design* the fragility lives — the sync engine, the conflict model, the configuration surface, the attachment path, the device assumptions and the field UX.

The picture the evidence supports is not that offline "doesn't work" but that it is engineered as an **admin-configured, best-effort convenience layered on an online-first data model**, rather than as a resilient local-first system. Microsoft's Field Service app documents that offline sync conflicts are resolved **at the table level, not the field level**, and that by default the field technician's offline edits silently overwrite a dispatcher's changes [12]; Microsoft's troubleshooting pages catalogue blank agenda screens and silently-failing syncs as *common issues* [15][16]; Salesforce publishes known-issue articles for syncs that will not complete or get stuck [7][8], alongside substantial device-memory requirements and an explicit warning that lower-spec devices suffer "degraded offline performance" [3]. Correctness depends heavily on how an administrator scopes the offline profile, its filters and sync intervals — and over-restrictive filters produce a "Record Not Found" state in the field [10][11][12].

Document-level confidence is **Medium**. The offline-fragility and conflict-model findings rest on multiple primary vendor sources and are rated High individually; the SME-tier and rugged-device gaps rest partly on evidence *absence* (SME vendors publish offline claims but little troubleshooting or telemetry) and are rated Low/Medium. No independent, large-sample academic study of real-world FSM offline reliability was located — the same gap the parent flagged.

# Key Takeaways

- Offline is architected as **offline-first behaviour on an online-first data model**: the app primes a configured record subset to the device and syncs deltas, but correctness hinges on admin configuration rather than a self-healing local store *(documented)* [1][10][14].
- Sync **conflict resolution is coarse and lossy by design**: Microsoft resolves conflicts at the table (record) level, not per field, and the *default* setting lets the technician's offline edit overwrite the dispatcher's server change with no merge *(documented)* [12]. This is the sharpest single piece of new evidence in this document.
- Vendors' **own troubleshooting pages** describe blank booking/agenda screens and syncs that "fail silently" so data doesn't appear, plus incorrect/missing offline data, as *common* conditions *(documented)* [15][16]; Salesforce publishes parallel known-issue articles for stuck/incomplete syncs *(documented)* [7][8].
- **Large attachments (photos, images, service reports) are a documented bandwidth/storage cliff**: Microsoft advises limiting files/images in the offline profile, and Salesforce documents heavy device-memory requirements and "degraded offline performance" on lower-spec hardware *(documented)* [3][11].
- **Some records simply cannot go offline** at all — Microsoft states Purchase Order, Agreements, RTV and RMA tables can't be used offline — so parts/returns workflows partially break in the field *(documented)* [11].
- **Configuration burden is real and consequential**: offline correctness depends on profile scope, filters and sync intervals; over-restrictive filters cause a "Record Not Found" error on site *(documented)* [10][11][12].
- **SME apps (Commusoft, Joblogic, BigChange) assert offline capability** but publish far less offline-failure documentation and no telemetry story — an evidence asymmetry, not proof of superiority *(documented + assessed)* [19][20][21].
- The reader should treat offline as a **capability to stress-test in a real dead zone before signing**, not a checkbox — the highest-cost failure in field work (losing the agenda or the job record) is exactly the failure the vendors document *(assessed)* [15][16].

# Purpose

This document answers, for an FSM buyer, product team or researcher: *how does the field mobile app actually behave offline across the UK/EU market, what do the vendors' own documents admit about its failure modes, and — as labelled analysis — where do those designs fall short of gloved-hands, no-signal field reality?* It is the depth companion to `fsm-foundations`, developing that document's offline-reliability thesis into a component-level gap study without repeating its market or scheduling material.

# Scope

**In scope:** the engineer-facing mobile app and, centrally, **offline operation** — offline architecture (priming / offline profiles, the local store, and sync engines), sync conflict handling, field data capture (photos, signatures, forms/checklists, service reports), in-app navigation, and device/battery/rugged-hardware considerations. Vendors anchoring the evidence: Salesforce Field Service and Microsoft Dynamics 365 Field Service mobile (enterprise), ServiceTitan and ServiceNow FSM mobile (enterprise/mid), and BigChange, Commusoft and Joblogic (UK SME). Market lens: UK/EU, full SME→enterprise spectrum.

**Out of scope:** scheduling/optimisation engines and the dispatch board (`fsm-scheduling-dispatch`); the server-side work-order, parts and returns model except where the offline boundary breaks it (`fsm-work-orders-parts`); asset/IoT telemetry (`fsm-assets-iot-predictive`); contracts/SLA/billing (`fsm-contracts-slas-billing`); and deep per-vendor admin how-to. Capability statements are "as of" the 2026-07-12 verification date and current product editions; mobile behaviour changes release-to-release.

# Definitions

Terms of art live in the shared `GLOSSARY.md` (FSM, Offline priming / offline profile, Documented capability, Assessed design gap). Document-specific or narrowed usages:

- **Offline-first** — an app that reads and writes to a local device database as the normal case and reconciles with the server on connectivity, as opposed to *online-first* apps that treat offline as a degraded fallback. Microsoft explicitly describes the Field Service app as running "offline-first" once the profile has primed [12][14].
- **Sync conflict** — a divergence between the copy of a record on the device and the copy on the server when both were edited before syncing; resolved by a policy, not necessarily by merging [12].
- **Local store / offline database** — the on-device datastore holding primed records; cleared on app reset [12].
- **Priming (initial sync)** — the first full download of the configured record set to the device before offline use is reliable [1][10].

# Market Context

The competitive picture is set by the parent and by `market-uk-eu-landscape`: enterprise platforms (Salesforce Field Service, Microsoft Dynamics 365 Field Service, ServiceNow, IFS, ServiceMax) versus UK-native SME products (BigChange, Commusoft, Joblogic) and trades-focused ServiceTitan. For the *mobile/offline* capability specifically, one market signal matters most: after Gartner retired its FSM Magic Quadrant citing broad functional parity [26], headline feature lists converged and differentiation moved into execution — and the field app is where "execution" is most visible and least demoable. Every anchor vendor ships a dedicated engineer app and every one *claims* offline operation [1][9][17][18][19][20]; the buyer-relevant differences are therefore not "does it do offline" but "how does its offline fail, and who carries the burden of preventing that failure."

UK/EU demand adds two pressures the mobile app must absorb: engineers routinely work in genuine dead zones (plant rooms, basements, risers, rural sites), so offline is not an edge case but the daily norm; and the app continuously captures personal and location data, pulling it into UK/EU GDPR scope [25]. Neither pressure is met by a feature checkbox — both are met or missed in the offline design.

# Documented Capability

**Evidence layer — cited.** What the field apps documentably do offline.

**Offline architecture — priming, profile, local store, sync engine.** Salesforce documents an offline-first Field Service mobile app that "primes" a configured set of records to the device so engineers can work without connectivity, with published offline considerations and limitations [1][2][4]. Microsoft's Field Service app is configured by a **mobile offline profile** that defines which tables and records download and how often each syncs [9][10]; once primed, the app "runs offline-first," and engineers create and update records locally that reconcile on reconnection [12][13][14]. Sync is delta-based on a per-table interval "as short as five minutes or as long as one day," and can complete in the background after starting [12]. The app exposes an offline-sync (globe) icon and an Offline Status / Device Status page showing last-sync times and errors [12].

**Sync conflict handling.** Microsoft documents an explicit conflict model: "Sync conflicts happen if there's a mismatch between data on the device and data on the server," and — critically — "Conflicts happen at the table level, not the field level… The system doesn't try to merge changes field by field. Instead, it looks at the entire record and decides which one to keep" [12]. The resolution is an admin toggle: with detection **off (the default)**, "The changes the field technician made offline 'win,' overwriting the changes the dispatcher made"; with detection **on**, "The changes the dispatcher made 'win,' overwriting the changes the field technician made offline" [12]. Salesforce's offline model likewise reconciles on reconnect and surfaces sync errors rather than field-level merges [2][4].

**Data capture — photos, signatures, forms, service reports.** Field data capture is a first-class documented capability. Salesforce documents creating **service reports** in the mobile app and capturing **customer/technician signatures** on them, with published signature guidelines [5][6]. ServiceNow's mobile agent captures signatures and scans barcodes using native device capabilities and can close work-order tasks offline [17]. ServiceTitan states its Field Mobile App works in offline mode with forms syncing on reconnection [18]. SME apps document the same field kit: Commusoft engineers "record information, take site photos, and complete jobs" offline, syncing on reconnection [19]; Joblogic's engineer app lets engineers "complete visits, complete any forms, and collect signatures" offline, storing data until it can sync [20]; BigChange documents custom worksheets, service records and asset barcode scanning in its mobile app [21].

**Navigation and device support.** Navigation and maps are documented as **network-dependent** and therefore *not* available offline — Microsoft notes that when the app is offline, "network-dependent features of the app, such as maps or Dataverse searches, don't work" [12]. Device support is documented with real hardware floors: Salesforce publishes technical requirements for the Field Service mobile app, including substantial device memory/storage expectations [3].

| Offline sub-capability | Enterprise anchor (documented) | SME anchor (documented) |
|---|---|---|
| Priming / offline profile | Salesforce offline priming [1]; D365 offline profile [10] | Commusoft/Joblogic offline job data [19][20] |
| Delta sync + intervals | D365 per-table sync intervals [12] | (fixed/auto sync on reconnect) [19][20] |
| Conflict handling | D365 table-level, admin-toggled [12] | (not documented at record level) |
| Data capture (photo/sig/forms) | Salesforce service reports & signatures [5][6] | Joblogic forms & signatures [20]; BigChange worksheets [21] |
| Navigation | Online-only maps [12] | Online-only routing |

# Standards & Interoperability

Offline FSM rests on general platform standards rather than an offline-specific one. The device talks to the server through the platform data layer — **OData/REST** for the Dynamics/Power Platform stack [22], described with **OpenAPI** where public APIs are exposed [23]. There is no cross-vendor standard for the *offline sync protocol* itself: each vendor implements a proprietary priming-and-delta engine (Salesforce's offline priming [1]; the Power Platform mobile-offline engine underlying Field Service [14]), so offline behaviour is not portable between platforms and cannot be independently conformance-tested. Accessibility is the one interoperability lever that bites the field UX directly: **WCAG 2.2** [24] sets testable criteria (target size, contrast, input methods) that map exactly to gloved-hands, bright-sunlight field use — yet none of the vendor mobile docs reviewed here claim a WCAG conformance level for the field app, which this document treats as an evidence gap rather than a failure. The absence of an offline-sync standard and of published accessibility conformance is itself the interoperability story here.

# User-Reported Pain Points

**Evidence layer — cited, attributed and dated. Anchored on the vendors' own known-issue and troubleshooting pages.**

**Microsoft's own troubleshooting pages record offline failures as *common*.** The "Troubleshoot Field Service mobile app common issues" article (Microsoft Learn, updated March 2026) documents a blank booking/agenda screen — reported "most frequently… on Android devices" — that occurs when "the mobile offline profile doesn't finish its initial synchronization, or if a previous sync is interrupted," and an offline sync error, "The view has related entities that aren't available offline," in which the sync "fails silently and data doesn't appear" [15]. A companion article, "Incorrect or missing data in offline mode," is dedicated to offline data that is wrong or absent [16]. The offline-sync configuration article itself documents a "Record Not Found" error when a viewed record has been removed from the device because it no longer meets the offline filter, advising admins to check that filters "aren't too restrictive" [12], and a "Network or Service Unavailable" state that disables maps and searches [12].

**Salesforce publishes parallel known-issue articles.** "Unable to Complete Data Sync in Salesforce Field Service Mobile App" documents the error "We couldn't complete your sync. Please try again," with causes including orphaned Service Appointment records and missing field-level security, and a large number of Service Appointments overwhelming the default list view [7]. A second known-issue article covers the mobile app's data sync being "stuck or not completing" [8]. Salesforce's technical-requirements page sets a high hardware floor and warns that devices at or below 4 GB RAM are unsupported and "prone to app crashes, memory issues, and degraded offline performance" [3].

**Community threads corroborate, from named practitioners.** A Salesforce Trailblazer Community thread, "Field Service Mobile Sync issues," records practitioners troubleshooting mobile sync failures [27], and a Dynamics 365 Community thread discusses offline-functionality problems on the Field Service mobile app [28]. These are illustrative, not statistically representative, but they align with the vendor-published pattern above rather than contradicting it.

**SME-tier pain is under-documented, not absent.** Commusoft, Joblogic and BigChange advertise offline operation [19][20][21] but publish little public troubleshooting or known-issue material at the granularity Microsoft and Salesforce do; the honest reading is an evidence asymmetry (large platforms document their failure modes; smaller vendors market the happy path), addressed as an assessed gap below rather than asserted as a fact about reliability.

# Assessed Design Gaps

**Judgement layer — labelled analysis, not cited fact.** Each gap states its evidence basis, a confidence rating specific to that gap, and the practical consequence. Sub-parts are kept at this heading level deliberately.

## Gap 1 — Offline is best-effort behaviour on an online-first model, so it fails unsafe

- **Gap:** the field app treats offline as a primed subset of an online data model, and when priming is incomplete, a sync is interrupted, or a filter removes a record, it degrades to a blank agenda, a silent no-data sync, or a "Record Not Found" — it fails *open* (data disappears) rather than *safe* (last-known-good is preserved and the failure is loud).
- **Evidence basis:** vendors' own troubleshooting pages describing blank agenda screens and silently-failing syncs as *common* [15][16], the "Record Not Found" behaviour on over-restrictive filters [12], and Salesforce known-issue articles for stuck/incomplete syncs [7][8], set against the documented priming/offline-first architecture [1][10][14].
- **Confidence:** High. Multiple primary vendor sources, not inference.
- **So what:** in exactly the low-connectivity conditions offline exists to serve, an engineer can arrive on site to a blank agenda or a job record that has vanished — the highest-cost failure in field work — and the design puts prevention on admin configuration, not the product.

## Gap 2 — Conflict resolution is coarse and lossy by design

- **Gap:** the sync engine resolves conflicts at the whole-record level with a fixed winner, not by field-level merge, so two people editing different fields of the same work order produce a *silent overwrite* of one side's work; the *default* even lets an offline device overwrite a more recent server change.
- **Evidence basis:** Microsoft states conflicts "happen at the table level, not the field level… doesn't try to merge changes field by field," and that with the default setting the technician's offline edit "wins," overwriting the dispatcher, while the alternative discards the technician's on-site edits [12]. Salesforce likewise reconciles by surfacing sync errors rather than field-merges [2][4].
- **Confidence:** High for Microsoft (verbatim from the vendor doc); Medium as a cross-vendor generalisation.
- **So what:** whichever toggle is chosen, someone's real work is silently lost — either the dispatcher's re-plan or the engineer's on-site completion, parts and notes. There is no "both changes kept" option, so data integrity depends on humans never touching the same record concurrently, which field operations cannot guarantee.

## Gap 3 — Offline correctness is a configuration burden, not a product guarantee

- **Gap:** whether offline works correctly is largely a function of how well an administrator scopes the offline profile — which tables, which filters, which sync intervals — and the design offers many ways to misconfigure it into missing or removed data, while some records cannot be taken offline at all.
- **Evidence basis:** the offline profile is admin-defined with per-table filters and intervals [10][12]; Microsoft's own best-practices page warns against "All records" filters and wide date ranges and states Purchase Order, Agreements, RTV and RMA tables "can't be used offline" [11]; over-restrictive filters yield "Record Not Found" [12]; the blank-screen issue is rooted in incomplete initial priming [15].
- **Confidence:** Medium-High. The configuration levers and their failure states are documented; the characterisation of the *burden* as a design gap is assessed.
- **So what:** the buyer inherits an ongoing admin obligation to tune offline profiles per role and region, and a partial parts/returns workflow that breaks offline (no PO/RMA) — costs and constraints that rarely surface in a demo.

## Gap 4 — Large-attachment and media sync is a bandwidth/storage cliff

- **Gap:** photos, images and rich service reports are central to proof-of-service, yet the offline design treats large files as a special case to be *limited* rather than a first-class, reliably-syncing payload, and pushes the cost onto device hardware and cellular plans.
- **Evidence basis:** Microsoft advises that "large files and images require special handling… and should be limited to avoid consuming excessive amounts of bandwidth or disc space" [11]; Salesforce sets high RAM/storage requirements and warns of "degraded offline performance" on lower-spec devices [3]; data capture (photos, service reports, signatures) is documented as core [5][6][19][20].
- **Confidence:** Medium. The constraint is documented; that it constitutes a *design* shortfall (rather than physics) is assessed.
- **So what:** a day of high-resolution site photos on a poor connection can stall a sync or fill a device, so proof-of-service — the artefact that unlocks billing and closes SLAs — is the payload most at risk of not making it back.

## Gap 5 — The field UX is shaped by the back-office data model, not the gloved worker

- **Gap:** engineer apps largely mirror the platform's tables, security roles and form complexity, surfacing configuration and permission concepts to the person least able to act on them, and none of the reviewed field apps publishes an accessibility (WCAG) conformance level for one-handed, gloved, bright-light use.
- **Evidence basis:** the class of documented "common issues" that are really configuration/permission artefacts reaching the technician (silent related-entity sync errors, Record Not Found, Network or Service Unavailable) [12][15][16]; the profile-driven data model [10][11]; and the absence of any WCAG 2.2 [24] conformance claim in the reviewed mobile docs.
- **Confidence:** Medium. Inferred from the *shape* of documented issues and a documentation absence, not from HCI field studies.
- **So what:** friction and error-handling land on the on-site engineer, depressing adoption and data quality precisely where accurate capture matters most.

## Gap 6 — Battery and rugged-device reality is under-served; mitigations shift the burden to users

- **Gap:** a large local store plus frequent delta sync is battery- and resource-hungry, and the design's answer is user/admin-managed mitigations (Wi-Fi-only sync, on-demand sync, longer intervals) plus high device specs — an assumption of modern, well-charged consumer hardware that field fleets and rugged devices do not always meet.
- **Evidence basis:** Microsoft documents Wi-Fi-only and on-demand sync settings explicitly "to save mobile device bandwidth and battery life when technicians work in areas with poor cellular connectivity" [12]; Salesforce documents high RAM/storage floors and unsupported low-spec devices [3][4].
- **Confidence:** Medium. Battery mitigations and device floors are documented; the fleet-reality shortfall is a reasoned consequence, not a measured one.
- **So what:** buyers must standardise on higher-spec (and often rugged) devices and train engineers to manage sync/battery trade-offs manually — a hidden hardware and change cost, and a reliability risk when a device dies mid-shift.

## Gap 7 — SME offline is asserted but under-evidenced and under-instrumented

- **Gap:** SME apps advertise offline operation but expose neither the failure-mode documentation nor the sync telemetry that would let a buyer judge reliability, so their offline is a marketing claim rather than a demonstrable, observable property.
- **Evidence basis:** Commusoft, Joblogic and BigChange document offline capability in feature terms [19][20][21] but publish little public known-issue/troubleshooting material comparable to Microsoft's [12][15][16] or Salesforce's [7][8]; the enterprise platforms additionally expose offline telemetry (e.g. Microsoft's Application Insights feed) that the SME tier does not surface [12].
- **Confidence:** Low-Medium. This is partly an evidence-absence argument; absence of published failure docs is not proof of reliability *or* of unreliability.
- **So what:** SME buyers cannot due-diligence offline from documentation and must rely entirely on their own dead-zone testing — raising the value of a scripted offline pilot before purchase.

# Opportunity & Recommendations

**Forward-looking — separate from the evidence.**

- **Fail safe, not open.** The clearest product opportunity is an offline design that preserves last-known-good and *announces* failure loudly instead of blanking the agenda — targeting Gap 1. Local-first frameworks (CRDT-style merge, durable local queues) make this feasible; the market leaders have not adopted them for FSM.
- **Field-level, non-lossy conflict handling.** A "keep both / merge fields" path, with human review only for true field-level collisions, would close Gap 2's silent-overwrite problem. Today's binary "technician wins / dispatcher wins" toggle [12] is the weakest documented part of the sync design.
- **Attachments as a first-class, resumable payload.** Chunked, resumable, background media sync with visible per-photo status would turn Gap 4 from a cliff into a queue.
- **Buyer work-arounds now.** Until designs improve: run a *scripted* offline stress test in a genuine dead zone before signing (lose signal mid-job; add parts, photos and a signature; force-quit; restart; reconnect; verify nothing is lost or overwritten); decide the conflict-detection setting deliberately and document who can lose data [12]; scope offline profiles per role/region and re-test after every change [10][11]; standardise on devices above the vendor's RAM/storage floor [3]; and for SME tools, treat your own pilot as the only reliable evidence (Gap 7).
- **Accessibility as a field requirement.** Buyers should demand a WCAG 2.2 conformance statement [24] and test the app gloved, one-handed and in sunlight — closing the observability half of Gap 5.

# Vendor Landscape

As of 2026-07-12; current editions. Mobile behaviour moves quickly — verify against live app versions.

| Vendor | Offline model (documented) | Conflict handling (documented) | Notable field-capture (documented) | Notes |
|---|---|---|---|---|
| Salesforce Field Service | Offline priming of a configured set; offline-first [1][2] | Reconciles on reconnect; surfaces sync errors [2][4] | Service reports + signatures [5][6] | High device RAM/storage floor; low-spec unsupported [3] |
| Microsoft D365 Field Service | Admin offline profile; per-table delta sync; offline-first [10][12][14] | Table-level, admin toggle; default = technician overwrites dispatcher [12] | Photos/forms; PO/RMA can't go offline [11] | Best-documented offline *and* best-documented failure modes [11][12][15][16] |
| ServiceNow FSM | Mobile Agent works offline; closes tasks offline [17] | Not documented at record level here | Signature capture, barcode scan [17] | Strong where Now Platform already present |
| ServiceTitan | Field Mobile App offline mode; forms sync on reconnect [18] | Not documented at record level here | Forms; nav online-only [18] | Trades focus; US-origin |
| BigChange | Mobile worksheets/service records offline [21] | Not documented publicly | Worksheets, asset barcode scan [21] | UK-native SME |
| Commusoft | Offline job data, photos, forms; sync on reconnect [19] | Not documented publicly | Site photos, forms [19] | UK-native SME |
| Joblogic | Offline visits/forms/signatures; sync on reconnect [20] | Not documented publicly | Forms, signatures, job sheets [20] | UK-native SME |

# Data Protection & Compliance Touchpoints

Offline operation *adds* data-protection surface rather than removing it. A primed device holds a local copy of customer names, addresses, site-access details and sometimes special-category context, plus engineer location and timestamps — personal data under **UK GDPR / EU GDPR** [25] that now sits on a phone that can be lost, stolen or left unwiped. The offline local store is cleared on app reset [12], but retention, device encryption, remote wipe and the lawful basis for continuous geolocation are the buyer's responsibility to configure and justify [25]. Data residency also applies to the *sync target*: where the primed data replicates from and to (EU/UK region) should be confirmed. Accessibility obligations (WCAG 2.2 [24]) are a compliance touchpoint in public-sector and many enterprise procurements and, as noted, are not evidenced by the reviewed field apps. This section signposts; specific obligations are developed in the cross-cutting compliance document.

# Integration & Architecture

Architecturally the field app is a thin client over a proprietary offline engine: a primed local store, a per-table delta-sync scheduler, and a conflict resolver, talking to the platform data layer over OData/REST [22][14]. The **dominant failure mode is the offline edge itself** — the boundary between a low-connectivity device and the server is where the parent document located FSM's central weakness, and this document localises it further: (1) *priming* incompleteness → blank agenda [15]; (2) *filter scope* removing records → Record Not Found [12]; (3) *conflict* at reconnect → silent overwrite [12]; (4) *attachment* size → stalled sync [11]; (5) *records that can't go offline* (PO/RMA/Agreements) → broken parts/returns flows in the field [11]. The second integration seam is capture-to-billing: a service report and signature captured offline [5][6] only unlock invoicing once they survive the sync — so the offline engine sits directly on the revenue path. Observability is asymmetric: the enterprise stack exposes offline telemetry (Application Insights) [12] while the SME tier does not, which shapes how a buyer can monitor the edge in production.

# Risks & Caveats

- **Vendor-marketing vs vendor-troubleshooting.** Capability claims come from vendor documentation (intended behaviour); the counterweight here is unusually strong because the vendors *also* publish troubleshooting and known-issue pages [7][8][15][16] — but readers should still test in their own environment.
- **Evidence asymmetry across tiers.** Microsoft and Salesforce document their offline failure modes in detail; SME vendors document mostly the happy path. This makes the enterprise apps *look* worse purely because they are more transparent — a bias the Gap 7 rating explicitly accounts for.
- **Recency.** Mobile apps change fast; the Microsoft offline-sync article was last updated in early 2026 [12] and the troubleshooting article in March 2026 [15], but any specific behaviour should be re-verified against the installed app version.
- **Community sources are illustrative.** The named forum threads [27][28] are corroborating, not representative; no independent large-sample benchmark of offline reliability was located.
- **Single-vendor conflict evidence.** The strongest conflict-model evidence is Microsoft's [12]; other vendors' conflict internals are less publicly documented, so Gap 2's cross-vendor generalisation is rated Medium.

# Evaluation Criteria

Questions a buyer or product team should ask to test a field app's offline design:

1. **Dead-zone stress test.** In a genuine no-signal location: start a job, add parts, capture photos and a signature, force-quit, restart, then reconnect. Does *everything* sync with zero loss or duplication? What happens if priming was interrupted [15][12]?
2. **Conflict policy.** How are conflicts resolved — field-level merge or whole-record overwrite? What is the default, and who loses data under it [12]?
3. **Filter/scope safety.** How does the app behave when an offline filter removes a record the engineer needs (Record Not Found)? How is the offline profile tuned per role/region [11][12]?
4. **Attachment resilience.** Sync a day of high-resolution photos on a throttled connection — does it stall, and is per-attachment status visible [11][3]?
5. **Offline coverage gaps.** Which records *cannot* go offline (e.g. PO/RMA/Agreements) and which field workflows therefore break with no signal [11]?
6. **Device and battery reality.** Test on the actual (often rugged) fleet devices; does the app meet its own RAM/storage floor, and what is battery drain over a full shift with sync on [3][12]?
7. **Field-worker UX and accessibility.** Have engineers (not admins) used it gloved, one-handed, in sunlight? Is there a WCAG 2.2 conformance statement [24]?
8. **Observability.** Can you see offline sync telemetry/errors in production, or only in the field [12]?

# Implementation Checklist

- [ ] Map your field's connectivity reality (dead zones, plant rooms, rural sites) before shortlisting.
- [ ] Run the scripted offline stress test (Evaluation Criteria #1) as a *gating* pilot on real devices.
- [ ] Decide and document the conflict-detection setting, and name who can lose data under it [12].
- [ ] Define offline profiles per role/region; list which records cannot go offline and design the manual work-around [11].
- [ ] Set an attachment policy (resolution caps, Wi-Fi-only sync) and test media sync under throttling [11][12].
- [ ] Standardise on devices above the vendor's RAM/storage floor; validate battery over a full shift [3].
- [ ] Complete a UK/EU data-protection assessment for the on-device local store: encryption, remote wipe, retention, geolocation basis [25].
- [ ] Require a WCAG 2.2 accessibility statement and run a gloved/sunlight usability test [24].

# Open Questions

- What is the *measured* offline failure and data-loss rate across the leading FSM apps in genuine field use? No independent, large-sample study was located — the same open question the parent recorded.
- How often, in practice, do table-level conflicts [12] cause real data loss, and what share of buyers even change the default setting?
- Do SME apps (Commusoft, Joblogic, BigChange) resolve conflicts and handle interrupted priming as robustly as the enterprise tier, or is the absence of documentation masking weaker handling (Gap 7)?
- What is the real battery and rugged-device cost of full-day offline sync across vendors?
- Will any vendor adopt local-first / field-level-merge sync, or does the online-first model persist across the market?

# References

Cited sources, numbered contiguously. Every marker resolves here; every entry is cited in the text. Links verified 2026-07-12.

**Primary Sources** — vendor documentation, vendors' own known-issue / troubleshooting pages, standards texts, regulator guidance.

- [1] **Salesforce** — *Work with Offline Priming in the Field Service Mobile App*. https://help.salesforce.com/s/articleView?id=service.mfs_offline_parent.htm&language=en_US&type=5. Accessed 2026-07-12.
- [2] **Salesforce** — *Offline Considerations in the Field Service Mobile App*. https://help.salesforce.com/s/articleView?id=service.mfs_offline_considerations.htm&language=en_US&type=5. Accessed 2026-07-12.
- [3] **Salesforce** — *Technical Requirements for the Field Service Mobile App*. https://help.salesforce.com/s/articleView?language=en_US&id=service.mfs_requirements.htm&type=5. Accessed 2026-07-12.
- [4] **Salesforce** — *Field Service Mobile App Limitations*. https://help.salesforce.com/s/articleView?id=service.mfs_limits.htm&language=en_US&type=5. Accessed 2026-07-12.
- [5] **Salesforce** — *Create Service Reports in the Field Service Mobile App*. https://help.salesforce.com/s/articleView?id=service.mfs_service_report.htm&language=en_US&type=5. Accessed 2026-07-12.
- [6] **Salesforce** — *Field Service Guidelines for Using Signatures on Service Reports*. https://help.salesforce.com/s/articleView?id=service.fs_signature_guidelines.htm&language=en_US&type=5. Accessed 2026-07-12.
- [7] **Salesforce Help** — *Unable to Complete Data Sync in Salesforce Field Service Mobile App* (known-issue article). https://help.salesforce.com/s/articleView?id=000395367&language=en_US&type=1. Accessed 2026-07-12.
- [8] **Salesforce Help** — *Salesforce Field Service (SFS) Mobile App — Data Sync Stuck or Not Completing* (known-issue article). https://help.salesforce.com/s/articleView?id=000393708&language=en_US&type=1. Accessed 2026-07-12.
- [9] **Microsoft** — *Field Service mobile app overview* (Microsoft Learn). https://learn.microsoft.com/en-us/dynamics365/field-service/mobile-power-app-overview. Accessed 2026-07-12.
- [10] **Microsoft** — *Set up the mobile offline profile* (Microsoft Learn). https://learn.microsoft.com/en-us/dynamics365/field-service/mobile/set-up-offline-profile. Accessed 2026-07-12.
- [11] **Microsoft** — *Best practices and limitations for the offline profile* (Microsoft Learn). https://learn.microsoft.com/en-us/dynamics365/field-service/mobile/best-practices-limitations-offline-profile. Accessed 2026-07-12.
- [12] **Microsoft** — *Configure offline data synchronization* (Microsoft Learn; conflict detection, sync intervals, Record Not Found; updated 2026-02). https://learn.microsoft.com/en-us/dynamics365/field-service/mobile/offline-data-sync. Accessed 2026-07-12.
- [13] **Microsoft** — *Work offline and update offline data* (Microsoft Learn). https://learn.microsoft.com/en-us/dynamics365/field-service/mobile/work-offline. Accessed 2026-07-12.
- [14] **Microsoft** — *Set up mobile offline (offline-first overview)* (Power Apps, Microsoft Learn). https://learn.microsoft.com/en-us/power-apps/mobile/mobile-offline-overview. Accessed 2026-07-12.
- [15] **Microsoft** — *Troubleshoot Field Service mobile app common issues* (Microsoft Learn; updated 2026-03). https://learn.microsoft.com/en-us/troubleshoot/dynamics-365/field-service/mobile-app/mobile-app-common-issues. Accessed 2026-07-12.
- [16] **Microsoft** — *Incorrect or missing data in offline mode error* (Microsoft Learn). https://learn.microsoft.com/en-us/troubleshoot/dynamics-365/field-service/mobile-app/incorrect-missing-data-offline-mode. Accessed 2026-07-12.
- [17] **ServiceNow** — *Field Service mobile offline application* (product documentation). https://www.servicenow.com/docs/bundle/xanadu-field-service-management/page/product/field-service-management/concept/work-offline-fieldservice-mobile.html. Accessed 2026-07-12.
- [18] **ServiceTitan** — *Field Mobile App*. https://www.servicetitan.com/features/field-mobile-app. Accessed 2026-07-12.
- [19] **Commusoft** — *Field Service Mobile App*. https://www.commusoft.com/en-us/field-service-mobile-app/. Accessed 2026-07-12.
- [20] **Joblogic** — *Mobile Engineer App*. https://www.joblogic.com/features/mobile-engineer-app/. Accessed 2026-07-12.
- [21] **BigChange** — *Features (mobile worksheets, service records, asset scanning)*. https://www.bigchange.com/features/. Accessed 2026-07-12.
- [22] **OData** — *Open Data Protocol*. https://www.odata.org/. Accessed 2026-07-12.
- [23] **OpenAPI Initiative** — *OpenAPI Specification*. https://www.openapis.org/. Accessed 2026-07-12.
- [24] **W3C** — *Web Content Accessibility Guidelines (WCAG) 2.2*. https://www.w3.org/TR/WCAG22/. Accessed 2026-07-12.
- [25] **ICO** — *UK GDPR guidance and resources*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/. Accessed 2026-07-12.

**Analyst & Market Research**

- [26] **Future of Field Service** — *The Gartner Magic Quadrant for Field Service Management: End of an Era* (FSM functional parity / MQ retirement). https://www.futureoffieldservice.com/the-gartner-magic-quadrant-for-field-service-management-end-of-an-era/. Accessed 2026-07-12.

**Practitioner & User Evidence** — named review sites, forums, case studies.

- [27] **Salesforce Trailblazer Community** — *Field Service Mobile Sync issues* (thread). https://trailhead.salesforce.com/trailblazer-community/feed/0D5KX00000SYEZk0AP. Accessed 2026-07-12.
- [28] **Dynamics 365 Community** — *Offline Functionality on Field Service Mobile App* (forum thread). https://community.dynamics.com/forums/thread/details/?threadid=ff46c01c-5a33-4362-8c09-f6a094f12dab. Accessed 2026-07-12.

**Academic Sources**

- None cited. No independent, peer-reviewed study of real-world FSM mobile offline reliability or sync-conflict data loss was located during research; this is recorded as an Open Question and a driver of the Medium document-level confidence.

**Further Reading**

- Microsoft Dynamics 365 Blog — *Best Practices for Offline Mode in the Field Service mobile app* (three-part series, 2023) for offline-profile scoping and attachment guidance: https://www.microsoft.com/en-us/dynamics-365/blog/it-professional/2023/11/06/best-practices-for-offline-mode-in-the-field-service-mobile-app-part-1/.
- `fsm-foundations` — the parent foundation document whose offline-reliability thesis this deep dive develops.

# Further Reading

- The forthcoming FSM topic documents in this knowledge base (`fsm-scheduling-dispatch`; `fsm-work-orders-parts`; `fsm-assets-iot-predictive`; `fsm-contracts-slas-billing`) develop the adjacent capability areas; this document is the mobile/offline depth companion.
- Vendor mobile release notes (Salesforce Field Service and Dynamics 365 Field Service) for per-release changes to offline behaviour, which moves quickly.

# Related Documents

- `fsm-foundations` — parent foundation; this document is the deep dive on its central offline-reliability gap.
- `fsm-scheduling-dispatch` — the dispatch side of the conflict that surfaces in offline sync (dispatcher vs technician edits).
- `fsm-work-orders-parts` — the parts/returns workflows that partially break offline (PO/RMA can't go offline).
- `fsm-assets-iot-predictive` — asset data captured/updated in the field app.
- `fsm-contracts-slas-billing` — service reports and signatures captured offline sit on the billing/SLA path.

# Revision History

| Version | Date | Author | Change | Approved By |
|---------|------|--------|--------|-------------|
| 0.1.0 | 2026-07-12 | Research Pipeline (virtual agent) | Initial draft — FSM mobile experience & offline deep dive; offline-reliability gap thesis developed from `fsm-foundations`. | — |
| 1.0.0 | 2026-07-12 | Orchestrator (virtual agent) | Approved under standing auto-approve mandate (Cluster 2, FSM depth); full QA green; independent link re-verification 144/145 live (1 allowlisted). Frozen in release 0.3.0. | Human reviewer (standing mandate) |
