---
id: fsm-assets-iot-predictive
title: "FSM Assets, IoT & Predictive Service (UK & EU): Capabilities & Design Gaps"
version: 1.0.0
status: approved
confidence: Low
category: FSM
topic: "FSM Assets, IoT & Predictive Service"
market: "UK, EU"
document_type: capability-deep-dive
created: 2026-07-12
updated: 2026-07-12
review_due: 2027-07-12
sources_verified: 2026-07-12
supersedes: null
related: [fsm-foundations, fsm-scheduling-dispatch, fsm-mobile-offline, fsm-work-orders-parts, fsm-contracts-slas-billing]
tags: [fsm, asset-management, install-base, iot, connected-field-service, condition-based-maintenance, predictive-maintenance, digital-twin, telemetry]
vendors_reviewed: [Microsoft Dynamics 365 Connected Field Service, Salesforce Asset Service Management, IFS, ServiceMax Asset 360, ServiceNow]
---

<!--
  GENRE = analysis / gap study, going DEEPER than fsm-foundations Gap 5.
  Evidence layer (Documented Capability, Standards & Interoperability,
  User-Reported Pain Points) is cited to vendor docs, standards bodies,
  named/dated practitioner sources and peer-reviewed studies with working links.
  Judgement layer (Assessed Design Gaps, Opportunity & Recommendations) is
  labelled analysis; each gap is confidence-rated and pointed back to evidence.
  Honesty note: the "predictive-maintenance ROI" claim space is dominated by
  vendor/advisory marketing; where independent evidence is thin the gaps are
  rated Medium/Low and say so. Section order is enforced by scripts/validate.py.
  Assessed Design Gap sub-parts are H2 (##) to satisfy MD001.
-->

# Document Control

| Field | Value |
|-------|-------|
| Document ID | fsm-assets-iot-predictive |
| Version | 1.0.0 |
| Status | approved (frozen in release 0.3.0) |
| Confidence | Low (see Executive Summary for the split rationale) |
| Category | FSM |
| Market | UK, EU |
| Owner | Enterprise-Software Research Pipeline |
| Created | 2026-07-12 |
| Updated | 2026-07-12 |
| Review due | 2027-07-12 |
| Vendors reviewed | Microsoft Dynamics 365 Connected Field Service, Salesforce Asset Service Management, IFS, ServiceMax Asset 360, ServiceNow |

# Executive Summary

This document takes the single least-evidenced finding of the FSM foundation study — that connected/predictive service is "demo-ready but deployment-immature," rated there at **Low** confidence on an evidence-*absence* argument — and examines it closely. It covers three linked capability layers that vendors sell as one story: **asset management** (asset hierarchy, install base, service history), **IoT / connected field service** (telemetry-triggered work orders), and **condition-based and predictive maintenance** (analytics that forecast failure), plus the **digital-twin** claims that increasingly wrap them.

The gap thesis is a judgement and this is where the document concentrates: **the asset-and-telemetry *plumbing* is genuinely well-built and well-documented, but the *predictive* promise that justifies buying it rests on a chain of preconditions — clean install-base data, reliable connectivity, tuned alert thresholds, and enough real failure history to learn from — that the products do not supply and that independent evidence suggests most deployments do not achieve.** The headline "predict failures before they happen / cut downtime 30-50%" numbers overwhelmingly originate in vendor and advisory marketing [17]; the peer-reviewed literature that actually measures predictive maintenance is preoccupied with benchmark model accuracy and repeatedly flags data scarcity, class imbalance and the research-to-production gap as unresolved [22][23][24][25]. That asymmetry — strong capability evidence, weak outcome evidence — is the finding.

Document-level confidence is deliberately set **Low**, and the reason is itself the point: the *capability* claims here are High-confidence (they rest on primary vendor documentation and standards texts), but the *value* claims that the capability is sold on are Low-confidence (independent, outcome-level evidence in the UK/EU field-service context is thin, and much of what exists is marketing). Rating the whole document by its weakest, decision-critical layer is the honest posture for a buyer deciding whether to pay for predictive service.

# Key Takeaways

- Asset hierarchy, install base and service history are mature, documented capabilities across the enterprise anchors — Salesforce surfaces *as-installed*, *current* and *as-maintained* hierarchy views; ServiceMax Asset 360 is built on the installed base; IFS and Microsoft model assets richly *(documented)* [1][3][5][11].
- The telemetry-to-work-order pipeline is real and specified: Microsoft Connected Field Service uses Azure IoT device twins and Stream Analytics threshold rules to turn a sensor breach into an alert and a work order *(documented)* [6][7][8].
- Interoperability is where openness thins out: MQTT, OGC SensorThings, OPC UA and the ISO 23247 digital-twin framework exist [12][13][14][15], but FSM products predominantly ingest telemetry through vendor/cloud-specific connectors (e.g. Azure IoT Hub) rather than implementing the open models directly *(documented + assessed)* [7].
- The jump from **condition-based** (rule/threshold) to genuinely **predictive** (learned failure forecasting) maintenance is far larger than the marketing implies — the former is a documented product feature; the latter depends on data most operators lack *(assessed)* [11][24].
- Independent, peer-reviewed evidence measures model accuracy on benchmark datasets, not deployed ROI; it consistently reports **data scarcity, class imbalance (few real failures) and a research-to-production gap** as the binding constraints *(documented, academic)* [22][23][24][25].
- Headline predictive-maintenance ROI figures are advisory/vendor projections, not independent field measurement, and should be read as such *(assessed)* [17].
- Two concrete, evidenced field failure modes undercut the promise: **install-base data quality** (the model is only as good as the asset record) and **false-positive alert fatigue** (teams stop trusting noisy alerts) *(documented practitioner evidence)* [19][20][21].
- This capability sits almost entirely in the enterprise tier; SME FSM products largely lack it, widening the market's structural gap *(assessed, consistent with foundations)* [18].

# Purpose

This document answers, for an asset-intensive UK/EU service buyer or an FSM product team: *what do FSM asset, IoT and predictive-maintenance features actually do today, which parts are load-bearing versus aspirational, and where — as labelled analysis — do current designs fall short of the outcomes they are sold on?* It is a depth study beneath `fsm-foundations`, deliberately re-examining that document's most tentative gap rather than repeating its survey.

# Scope

**In scope:** asset management (asset hierarchy, install base, service history) as the data foundation; IoT / connected field service (telemetry ingestion, device registration, alert-to-work-order automation); condition-based and predictive maintenance; and digital-twin claims. Vendors anchoring the evidence are the enterprise asset-service platforms: Microsoft Dynamics 365 Connected Field Service, Salesforce Asset Service Management, IFS, ServiceMax (PTC) Asset 360, and ServiceNow. The market lens is UK/EU, SME through enterprise. Interoperability is assessed against MQTT, OGC SensorThings, OPC UA and the ISO 23247 digital-twin framework.

**Out of scope:** scheduling/optimisation (see `fsm-scheduling-dispatch`), the mobile/offline edge (see `fsm-mobile-offline`), work-order and parts mechanics (see `fsm-work-orders-parts`), and contract/warranty/billing (see `fsm-contracts-slas-billing`). Deep Azure/AWS IoT platform engineering is referenced only where it bears on the FSM capability. Capability statements are "as of" the 2026-07-12 verification date and current product editions.

# Definitions

Terms of art are in the shared `GLOSSARY.md` (FSM, Work order, Connected / predictive service, Documented capability, Assessed design gap). Document-specific or narrowed usages:

- **Install base** — the population of a customer's or manufacturer's deployed assets (units in the field), with their configuration, location and service history; the record against which service is planned [5].
- **Asset hierarchy** — a parent/child decomposition of an asset into sub-assemblies and components, navigable as a tree; Salesforce additionally distinguishes *as-installed*, *current* and *as-maintained* views [1][2].
- **Condition-based maintenance (CBM)** — maintenance triggered when a monitored parameter crosses a defined threshold (a *rule*), distinct from prediction [11].
- **Predictive maintenance (PdM)** — maintenance timed by a *forecast* of remaining useful life or imminent failure, learned from historical and live data — a materially harder capability than CBM [24].
- **Digital twin** — a synchronised digital representation of a physical asset fed by live telemetry; in FSM this is most often an IoT *device twin* (a metadata/state document), narrower than the manufacturing digital twin framed by ISO 23247 [7][15].

# Market Context

Asset/IoT/predictive capability is the deep end of the FSM market and it is bimodal. It is concentrated among **enterprise, asset-intensive** buyers — manufacturing OEMs, medical-device and industrial-equipment makers, utilities and telecoms — where service is an extension of the installed base and where Microsoft, Salesforce/ServiceMax, IFS and ServiceNow compete [5][6][9][11]. These are the sectors with the capital assets, the sensors and the failure-cost economics to justify the investment.

At the SME end of UK/EU FSM the capability is largely **absent**: the trades- and SME-focused products compete on scheduling, mobile and invoicing, not on telemetry-driven predictive service (a pattern recorded in `fsm-foundations`). This matters for market structure: predictive service is not just a feature some buyers skip, it is a capability the lower two-thirds of the market cannot practically access, reinforcing the "thin middle" characterisation.

A structural signal frames the demand honestly: Gartner retired its FSM Magic Quadrant after 2022 citing functional parity [18]. On paper, every enterprise anchor now lists IoT and predictive service; the differentiation — and the risk — has moved from *whether the feature exists* to *whether a given buyer can operationalise it*. That is precisely the terrain of this gap study.

# Documented Capability

**Evidence layer — cited.** What the anchor products documentably do across asset management, IoT and predictive maintenance.

**1. Asset management, install base and hierarchy.** Salesforce Asset Service Management tracks each asset's purchase timeline and maintenance history and links assets to cases, work orders, maintenance plans and entitlements; its Field Service mobile app surfaces three hierarchy views — *as-installed*, *current* and *as-maintained* — so a technician can triage on site [1][4]. Asset hierarchies are modelled via a Parent Asset field and Child Assets relationship and rendered as a collapsible tree grid / interactive hierarchy [2][3]. ServiceMax (PTC) Asset 360 is built explicitly around the *as-maintained installed base*, adding a multi-level Asset Hierarchy, an Asset Timeline of past and future activity, and Asset Technical Attributes that consume data from IoT platforms, telemetry devices and sensors [5]. IFS models assets within its Asset Performance Management and service lifecycle [11].

**2. IoT / connected field service — telemetry to work order.** Microsoft Connected Field Service integrates Azure IoT with Dynamics 365 Field Service to monitor connected equipment and *automate the creation of work orders and dispatch technicians when a device needs service* [6]. Architecturally, it uses the Azure IoT **device twin** (a JSON document holding device state, connectivity heartbeat and readings such as vibration), and **Azure Stream Analytics** queries telemetry against a Threshold Rules Store — readings beyond the boundary are treated as a fault that can raise an alert [7]. A registered IoT device is associated with a specific customer asset, tying telemetry to the install base [8]. ServiceNow brings IoT/operational-technology data onto the Now Platform and connects it to Field Service Management so that a monitored condition can trigger service work [9][10].

**3. Condition-based and predictive maintenance.** IFS Asset Performance Management positions the full ladder: *monitor asset health in real time and act only when needed* (condition-based), rising to embedded IFS.ai that *analyzes patterns and anomalies to predict failures before they occur* (predictive) [11]. Microsoft's rule/threshold model [7] is the condition-based rung; predictive framing across vendors leans on ML applied to the accumulated telemetry and service history.

**4. Digital-twin claims.** In FSM the term most concretely denotes the IoT **device twin** used by Connected Field Service to mirror device state [7]. The fuller, manufacturing sense of a digital twin is standardised separately by ISO 23247 [15]; FSM products generally implement the narrower device-twin form rather than a full simulation twin.

| Capability | Microsoft D365 CFS | Salesforce ASM / ServiceMax | IFS | ServiceNow |
|---|---|---|---|---|
| Asset hierarchy / install base | Customer assets linked to devices [8] | Interactive hierarchy; installed base [1][3][5] | APM asset records [11] | CMDB/asset on Now Platform [9] |
| Telemetry ingest | Azure IoT Hub / device twin [7] | Asset 360 technical attributes from IoT [5] | Sensor/PLC data into APM [11] | OT/IoT onto Now Platform [10] |
| Condition-based (threshold) | Stream Analytics threshold rules [7] | Rule-driven [5] | Real-time health, act when needed [11] | Trigger service on condition [10] |
| Predictive (learned forecast) | ML on telemetry (platform) [6] | IoT-fed analytics [5] | IFS.ai predict failures [11] | Predictive analytics [9] |
| Digital twin | Azure device twin [7] | Asset-centric model [5] | Digital-twin framing [11] | Asset model [9] |

# Standards & Interoperability

Asset/IoT interoperability rests on general IoT and industrial standards rather than an FSM-specific schema. **MQTT** is the dominant lightweight publish/subscribe protocol for device messaging [12]; the **OGC SensorThings API** provides an open, REST/JSON model for sensor observations [13]; **OPC UA** is the industrial interoperability standard for machine and sensor data on the plant floor [14]; and **ISO 23247** defines a reference framework for digital twins in manufacturing, layering observable elements, communication, the twin, and users [15].

The documented reality is that FSM products more often ingest telemetry through **vendor- and cloud-specific connectors** than by implementing these open models directly: Connected Field Service is architected on Azure IoT Hub and its device-twin/Stream Analytics stack [7], and Asset 360 consumes "data from IoT platforms" as an upstream dependency rather than being an open telemetry endpoint itself [5]. The standards exist and are cited by the ecosystem; the FSM integration surface tends to be proprietary. There is, as in the broader FSM picture, no cross-vendor standard for the *service* object that a telemetry event ultimately creates. The practical consequence is analysed under Assessed Design Gaps.

# User-Reported Pain Points

**Evidence layer — cited, attributed and dated.** Documented friction specific to the asset/IoT/predictive layer.

**Install-base data quality is a recurring, load-bearing dependency.** A practitioner analysis by industrial-monitoring vendor Tractian catalogues data-quality problems — missing operating-state context, inconsistent sensor placement and poor asset records — as primary causes of predictive-maintenance failure, noting that a model watching raw sensor data *without knowing current load, speed, or recipe* draws the wrong conclusions [20]. Because predictive models are trained and scored against the asset record, an incomplete or wrong install base propagates directly into wrong predictions.

**False-positive alert fatigue is a documented adoption killer.** A reliability-engineering practitioner source describes trust collapsing "fast when false positives flood the queue," reporting that maintenance teams experiencing high false-alert rates begin ignoring notifications and that a *healthy* programme keeps false positives low and response rates high [21]. This is the human failure mode that silently defeats a technically working alert pipeline.

**Enterprise asset platforms carry heavy integration and implementation burden.** PeerSpot reviews of ServiceMax record that connecting it with existing enterprise systems "can pose integration challenges, requiring additional development effort or specialized expertise," alongside performance degradation with large data volumes — friction that lands squarely on the asset/telemetry data plumbing this capability depends on [19]. The pattern is consistent with the platform-coupling cost recorded for enterprise FSM generally.

# Assessed Design Gaps

**Judgement layer — labelled analysis, not cited fact.** Each gap states its evidence basis, a confidence rating specific to that gap, and the practical consequence. Confidence is rated conservatively here by design: much of the value narrative in this space is marketing.

## Gap 1 — The predictive promise outruns its independent evidence base

- **Gap:** the outcome that justifies buying IoT/predictive service — reliably forecasting failures and cutting downtime — is asserted far more strongly than any independent, field-level measurement supports; the headline ROI numbers are advisory/vendor projections, while peer-reviewed work measures benchmark accuracy, not deployed value.
- **Evidence basis:** vendor/advisory ROI framing [11][17] set against academic literature that is preoccupied with model accuracy on benchmark datasets and explicitly flags the research-to-production gap [22][23][25]; no independent, large-sample UK/EU field study of predictive-maintenance ROI was located.
- **Confidence:** Medium. The *asymmetry* (marketing-strong, evidence-thin) is well supported; the stronger claim that predictive service *usually* underdelivers is not something the evidence can prove, so it is not made.
- **So what:** buyers should treat predictive ROI claims as hypotheses to be tested against their own baseline failure costs, not delivered outcomes, and should demand a production reference with measured false-positive rates before paying for the tier.

## Gap 2 — Condition-based is sold as predictive

- **Gap:** products blur a genuine capability step — from **rule/threshold** (condition-based) monitoring, which is documented and works, to **learned failure forecasting** (predictive), which requires data most operators lack — presenting the easier rung as if it were the harder one.
- **Evidence basis:** the documented mechanisms are largely threshold/rule engines (Stream Analytics Threshold Rules Store [7]; IFS "act only when needed" [11]); true prediction depends on failure-history data the literature repeatedly identifies as scarce and imbalanced [24].
- **Confidence:** Medium. The mechanism distinction is documented; the "sold as" characterisation is reasoned from vendor framing.
- **So what:** a buyer may pay for "predictive" and receive threshold alerting — useful, but neither the same capability nor the same value, and far more dependent on someone maintaining the thresholds.

## Gap 3 — Predictive accuracy is hostage to install-base data quality the product does not guarantee

- **Gap:** the model is only as good as the asset record and the operating-state context, yet FSM products treat install-base accuracy as a customer responsibility, not a guaranteed input — so the highest-value feature has the weakest-controlled precondition.
- **Evidence basis:** documented asset-record/hierarchy capability [1][3][5] combined with practitioner evidence that missing context and poor asset data are primary causes of predictive failure [20], and academic findings on data scarcity/quality as the binding constraint [24].
- **Confidence:** Medium. Both the dependency and the data-quality risk are evidenced; the magnitude in any given deployment is not measured.
- **So what:** "garbage in, garbage out" is designed into the value chain — organisations with imperfect install-base data (i.e. most) get unreliable predictions and may not know it.

## Gap 4 — Alert design offloads false-positive risk onto the field team

- **Gap:** the telemetry-to-work-order pipeline is engineered to *raise* alerts but not to *earn trust* in them; tuning to avoid false positives is left to configuration, so a technically-working pipeline can still fail through alert fatigue.
- **Evidence basis:** documented threshold-rule alerting [7] against practitioner evidence that false positives rapidly destroy technician trust and drive alert-ignoring behaviour [21].
- **Confidence:** Medium. The failure mode is well-documented in the reliability-engineering community; its prevalence across specific FSM deployments is not quantified here.
- **So what:** the most expensive failure is not a missed alert but a distrusted system — once teams ignore alerts, the entire investment stops producing value, silently.

## Gap 5 — Open telemetry standards exist but FSM integration stays proprietary

- **Gap:** despite mature open standards (MQTT, OGC SensorThings, OPC UA, ISO 23247), FSM products ingest telemetry mainly through vendor/cloud-specific connectors, locking asset telemetry to a platform.
- **Evidence basis:** the standards' existence [12][13][14][15] against documented reliance on Azure IoT Hub / device twins [7] and "IoT platform" upstream dependency [5]; no anchor product was found implementing SensorThings or OPC UA as its native FSM ingest model.
- **Confidence:** Medium. The proprietary-connector pattern is documented; a claim that *no* vendor supports open models would be too strong and is not made.
- **So what:** telemetry integration becomes a switching cost and a lock-in point; a buyer changing FSM platform may have to re-plumb its entire IoT layer.

## Gap 6 — Predictive service is enterprise-only, widening the market gap

- **Gap:** the asset/IoT/predictive capability is effectively unavailable below the enterprise tier, so the productivity benefits (where they exist) accrue only to buyers already best-resourced to capture them.
- **Evidence basis:** the anchor capability set is entirely enterprise [5][6][9][11]; SME FSM products lack it (consistent with `fsm-foundations`), against a market Gartner judged to have reached feature parity at the top [18].
- **Confidence:** Low. This is an evidence-*absence* argument about SME products plus cross-doc synthesis; it is directional, not measured.
- **So what:** mid-market and SME field-service businesses are structurally excluded from a capability that is heavily marketed to the whole market, reinforcing the "thin middle."

# Opportunity & Recommendations

**Forward-looking — separate from the evidence.**

- **Sell (and buy) the ladder honestly.** The clearest product-integrity opportunity is to name the rungs — telemetry, condition-based rules, predictive forecasting — and price and demo them distinctly, so buyers know which they are getting (addresses Gaps 1-2).
- **Make install-base quality a first-class, instrumented feature.** A product that measures and surfaces asset-record completeness/confidence — and degrades predictions gracefully when data is thin — would turn Gap 3's hidden dependency into a managed one.
- **Design alerts for trust, not just detection.** Built-in false-positive tracking, confidence scoring and a required alert-response protocol would target Gap 4 directly; the reliability-engineering evidence [21] is effectively a design brief.
- **Buyer work-arounds now.** Insist on a *production reference customer* (not a demo) with measured false-positive rates and a documented alert-response protocol before paying for predictive tiers; run a condition-based pilot first and only graduate to predictive once failure-history data exists; audit install-base data quality *before* enabling prediction; and map the telemetry-integration switching cost (Gap 5) as part of TCO.
- **A mid-market path (Gap 6).** Condition-based service with open-standard (SensorThings/MQTT) ingest, priced for the mid-market, is an underserved UK/EU position that would not require the full predictive apparatus to deliver value.

# Vendor Landscape

As of 2026-07-12; current editions. Capabilities move quickly — verify against live product versions.

| Vendor | Segment | Documented strength | Notes |
|---|---|---|---|
| Microsoft D365 Connected Field Service | Enterprise/mid | Azure IoT device-twin pipeline; telemetry → alert → work order [6][7][8] | Telemetry tied to Azure IoT Hub; predictive leans on platform ML |
| Salesforce Asset Service Management | Enterprise | Interactive asset hierarchy; as-installed/current/as-maintained views [1][3] | Asset-centric; IoT via ecosystem/ServiceMax |
| ServiceMax (PTC) Asset 360 | Enterprise (asset-centric) | Installed-base focus; asset timeline; IoT technical attributes [5] | Built on Salesforce platform; consumes upstream IoT |
| IFS | Enterprise (asset-intensive) | APM: condition-based → IFS.ai predictive [11] | Strongest explicit CBM→PdM ladder framing |
| ServiceNow | Enterprise | OT/IoT onto Now Platform, linked to FSM [9][10] | Strong where ITSM/OT already present |

# Data Protection & Compliance Touchpoints

Asset telemetry is often *not* personal data, but the surrounding FSM context frequently is, bringing this capability within **UK GDPR / EU GDPR** [16]. Three touchpoints: (1) telemetry tied to a named customer's site/premises, or to an identifiable individual's equipment (e.g. a domestic or medical device), can be personal data and must have a lawful basis and retention limit [16]; (2) predictive models trained on customer data raise purpose-limitation and (where automated action follows) profiling questions [16]; and (3) continuous device connectivity and any co-collected engineer/location data add worker-monitoring sensitivity. UK/EU buyers in regulated sectors (utilities, healthcare, critical infrastructure) should also confirm **data residency** for the IoT/telemetry store and consider sector obligations (NIS2/DORA where applicable). This section signposts; the primary obligation is cited where a claim is made and developed in the cross-cutting compliance document.

# Integration & Architecture

The reference architecture is a pipeline: **device → telemetry transport → cloud IoT platform → rules/ML → FSM asset & work-order layer**. In Connected Field Service the transport and platform are Azure IoT Hub, state is held in a device twin, and Stream Analytics evaluates threshold rules to raise faults that create work orders against the associated customer asset [7][8]. Asset 360 sits at the FSM end, consuming IoT platform output into asset technical attributes and the installed-base record [5]. The two dominant failure modes are architectural: (1) the **install-base seam** — if the asset record is wrong or incomplete, every downstream prediction is compromised [20]; and (2) the **telemetry-integration seam** — proprietary connectors (Gap 5) make the IoT layer a switching cost and a single-vendor dependency [7]. Extensibility is real (both Azure and Salesforce/PTC platforms are highly configurable) but that configurability is also the implementation burden practitioners report [19].

# Risks & Caveats

- **Marketing-bias asymmetry (the central caveat).** Capability claims come from vendor documentation (intended behaviour); ROI claims come from advisory/vendor sources [17]. The academic counterweight [22][23][24][25] measures accuracy, not deployed value, so *neither* side offers independent UK/EU field ROI evidence — hence the document's Low confidence.
- **Evidence by absence.** Gaps 5 and 6 argue partly from *absence* of contrary evidence (no open-standard-native FSM ingest found; no SME predictive capability found) and are rated accordingly.
- **Practitioner sample limits.** The install-base and alert-fatigue evidence [19][20][21] is drawn from named practitioner sources, illustrative rather than statistically representative; G2/Capterra/Gartner permalinks were avoided where automated link-checking is blocked, to keep every citation independently verifiable.
- **Academic transfer risk.** The PdM literature [22][23][24][25] is largely manufacturing/industrial and benchmark-dataset-based; transfer to distributed UK/EU field-service fleets is reasoned, not established.
- **Recency.** IoT/predictive features move fast; the Vendor Landscape is a 2026-07-12 snapshot, not a scorecard.

# Evaluation Criteria

Questions a buyer or product team should ask to test this capability in a specific product:

1. **Which rung?** Is the "predictive" offer actually threshold/condition-based alerting or learned failure forecasting? Ask to see the model, its training data, and how thresholds are maintained [7][11].
2. **Production reference.** Can the vendor name a *live* customer (not a demo) using predictive triggers, with measured false-positive rates and time-to-value [17][21]?
3. **Install-base readiness.** Audit your own asset-record completeness first — does the product measure/surface data quality, and how does it behave when the record is thin [20]?
4. **Alert trust.** Does the product track false-positive rates and enforce an alert-response protocol, or is tuning left to you [21]?
5. **Telemetry portability.** Does ingest use open standards (MQTT/SensorThings/OPC UA) or a proprietary connector, and what is the switching cost if you change FSM platform [12][13][14][7]?
6. **Data protection.** Is any telemetry personal data? Confirm lawful basis, residency of the IoT store, and retention [16].
7. **Total cost.** Price the IoT platform, integration and data-science effort separately from the FSM licence [19].

# Implementation Checklist

- [ ] Classify the offer on the CBM→PdM ladder before buying; get the distinction in writing.
- [ ] Audit and remediate install-base data quality as a *prerequisite*, not a follow-on.
- [ ] Run a condition-based pilot on a bounded asset population before committing to predictive tiers.
- [ ] Require a production reference with measured false-positive rates and an alert-response protocol.
- [ ] Define the alert-response protocol (who acts, how fast) before go-live.
- [ ] Map telemetry-integration switching cost into TCO; prefer open-standard ingest where offered.
- [ ] Complete a UK/EU data-protection assessment covering telemetry, residency and any profiling.

# Open Questions

- What is the *measured* real-world accuracy and false-positive rate of deployed FSM predictive maintenance in UK/EU field fleets? No independent, large-sample study was located — the single biggest evidence gap.
- What share of enterprise buyers who purchase predictive tiers actually operationalise learned prediction (vs threshold alerting)? Unverified.
- How much does install-base data quality vary in practice, and how strongly does it move prediction accuracy? Unquantified [20].
- Do open telemetry standards (SensorThings/OPC UA/MQTT) gain FSM ingest traction, or does proprietary connectivity persist [12][13][14]?
- Will any vendor bring credible condition-based (not full predictive) service to the UK/EU mid-market?

# References

Cited sources, numbered contiguously. Every marker resolves here; every entry is cited in the text. Links verified 2026-07-12.

**Primary Sources** — vendor documentation, official product/release notes, standards texts, regulator guidance.

- [1] **Salesforce** — *What Is Asset Service Management in Field Service* (as-installed / current / as-maintained hierarchy views). https://www.salesforce.com/blog/asset-service-management/. Accessed 2026-07-12.
- [2] **Salesforce** — *Create Asset Hierarchies* (Salesforce Help). https://help.salesforce.com/s/articleView?id=service.assets_rel_hierarchical.htm&language=en_US&type=5. Accessed 2026-07-12.
- [3] **Salesforce** — *Asset Interactive Hierarchy* (Salesforce Help). https://help.salesforce.com/s/articleView?id=xcloud.aslm_asset_interactive_hierarchy_overview.htm&language=en_US&type=5. Accessed 2026-07-12.
- [4] **Salesforce** — *Manage and Optimize Assets in Field Service* (Salesforce Help). https://help.salesforce.com/s/articleView?id=service.fs_manage_assets_in_field_service.htm&language=en_US&type=5. Accessed 2026-07-12.
- [5] **ServiceMax (PTC)** — *ServiceMax Asset 360 for Salesforce* (installed base, asset hierarchy, asset timeline, IoT technical attributes). https://www.ptc.com/en/products/servicemax/asset-360. Accessed 2026-07-12.
- [6] **Microsoft** — *Connected Field Service overview* (Microsoft Learn). https://learn.microsoft.com/en-us/dynamics365/field-service/connected-field-service. Accessed 2026-07-12.
- [7] **Microsoft** — *How Connected Field Service with IoT Hub works* (device twins; Azure Stream Analytics threshold rules) (Microsoft Learn). https://learn.microsoft.com/en-us/dynamics365/field-service/connected-field-service-architecture. Accessed 2026-07-12.
- [8] **Microsoft** — *Register IoT devices* (associate device with a customer asset) (Microsoft Learn). https://learn.microsoft.com/en-us/dynamics365/field-service/cfs-register-devices. Accessed 2026-07-12.
- [9] **ServiceNow** — *Field Service Management* (product documentation). https://docs.servicenow.com/bundle/vancouver-field-service-management/page/product/planning-and-policy/concept/c_FieldServiceManagement.html. Accessed 2026-07-12.
- [10] **ServiceNow** — *Operational Technology Management* (connecting OT/IoT to service; product documentation PDF). https://downloads.docs.servicenow.com/pdf/enus/servicenow-zurich-operational-technology-enus.pdf. Accessed 2026-07-12.
- [11] **IFS** — *Asset Performance Management (IFS Cloud EAM)* (condition-based monitoring; IFS.ai predictive). https://www.ifs.com/en/products/alm/eam/ifs-cloud-eam/asset-performance-management. Accessed 2026-07-12.
- [12] **MQTT** — *MQTT: The Standard for IoT Messaging*. https://mqtt.org/. Accessed 2026-07-12.
- [13] **OGC** — *SensorThings API*. https://www.ogc.org/standard/sensorthings/. Accessed 2026-07-12.
- [14] **OPC Foundation** — *Unified Architecture (OPC UA)*. https://opcfoundation.org/about/opc-technologies/opc-ua/. Accessed 2026-07-12.
- [15] **ISO** — *ISO 23247-1:2021 — Digital twin framework for manufacturing (Part 1: Overview and general principles)*. https://www.iso.org/standard/75066.html. Accessed 2026-07-12.
- [16] **ICO** — *UK GDPR guidance and resources*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/. Accessed 2026-07-12.

**Analyst & Market Research**

- [17] **Deloitte Insights** — *Using predictive technologies for asset maintenance* (advisory ROI framing). https://www2.deloitte.com/us/en/insights/focus/industry-4-0/using-predictive-technologies-for-asset-maintenance.html. Accessed 2026-07-12.
- [18] **Future of Field Service** — *The Gartner Magic Quadrant for Field Service Management: End of an Era* (functional parity; MQ retirement). https://www.futureoffieldservice.com/the-gartner-magic-quadrant-for-field-service-management-end-of-an-era/. Accessed 2026-07-12.

**Practitioner & User Evidence** — named review sites, forums, case studies.

- [19] **PeerSpot** — *ServiceMax reviews* (integration challenges; performance with large data volumes). https://www.peerspot.com/products/servicemax-reviews. Accessed 2026-07-12.
- [20] **Tractian** — *Data Quality Issues That Cause Predictive Maintenance Challenges* (operating-state context; asset-data quality). https://tractian.com/en/blog/data-quality-issues-that-cause-predictive-maintenance-challenges. Accessed 2026-07-12.
- [21] **ReliaMag** — *Avoiding Predictive Maintenance False Alarms: Building Trust in Every Alert* (false-positive alert fatigue). https://reliamag.com/cartoons/predictive-maintenance-false-alarms/. Accessed 2026-07-12.

**Academic Sources**

- [22] **A. Paleyes, R.-G. Urma & N. D. Lawrence** — *Challenges in Deploying Machine Learning: a Survey of Case Studies* (arXiv:2011.09926; ACM Computing Surveys, 2022). https://arxiv.org/abs/2011.09926. Accessed 2026-07-12.
- [23] **Serradilla et al.** — *Deep learning models for predictive maintenance: a survey, comparison, challenges and prospects* (arXiv:2010.03207). https://arxiv.org/abs/2010.03207. Accessed 2026-07-12.
- [24] **Strategies for overcoming data scarcity, imbalance, and feature-selection challenges in machine learning models for predictive maintenance** (peer-reviewed; PMC11053123). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11053123/. Accessed 2026-07-12.
- [25] **Comparison of deep learning models for predictive maintenance in industrial manufacturing systems using sensor data** (*Scientific Reports*, 2025). https://www.nature.com/articles/s41598-025-08515-z. Accessed 2026-07-12.

**Further Reading**

- *Predictive maintenance in Industry 4.0: a survey of planning models and machine-learning techniques* (PMC11157603). https://pmc.ncbi.nlm.nih.gov/articles/PMC11157603/
- *A Survey of Predictive Maintenance Methods: An Analysis of Prognostics via Classification and Regression* (arXiv:2506.20090). https://arxiv.org/abs/2506.20090

# Further Reading

- The FSM foundation document (`fsm-foundations`) for the cross-capability picture and the original Gap 5 this study deepens.
- ISO 23247 series (parts 2-4) for the full digital-twin reference architecture beyond the Part 1 overview cited above.

# Related Documents

- `fsm-foundations` — parent survey; this document deepens its IoT/predictive gap.
- `fsm-work-orders-parts` — the work orders and parts that telemetry-triggered service generates.
- `fsm-scheduling-dispatch` — how a telemetry-raised work order is then scheduled.
- `fsm-mobile-offline` — the technician-facing asset hierarchy and telemetry views in the field.
- `fsm-contracts-slas-billing` — outcome/uptime-based service contracts that predictive service is sold to enable.

# Revision History

| Version | Date | Author | Change | Approved By |
|---------|------|--------|--------|-------------|
| 0.1.0 | 2026-07-12 | Research Pipeline (virtual agent) | Initial draft — assets/IoT/predictive capability deep-dive; deepens fsm-foundations Gap 5; six labelled gaps; QA green. | — |
| 1.0.0 | 2026-07-12 | Orchestrator (virtual agent) | Approved under standing auto-approve mandate (Cluster 2, FSM depth); full QA green; independent link re-verification 144/145 live (1 allowlisted). Frozen in release 0.3.0. | Human reviewer (standing mandate) |
