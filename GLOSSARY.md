# Glossary

Shared, authoritative definitions of terms of art used across the knowledge base.
Documents reference this glossary for common terms and reserve their own
Definitions section for document-specific or narrowed usages.

**Convention:** where a term has an authoritative definition (a standard, a
vendor's canonical usage), cite its source key from `SOURCE_REGISTRY.md`.

**Last updated:** 2026-07-12 (bootstrap — seed terms only).

| Term | Definition | Source |
|------|------------|--------|
| CRM | Customer Relationship Management software — systems managing accounts, contacts, sales pipeline, marketing and service interactions. | — |
| ERP | Enterprise Resource Planning software — integrated management of finance, procurement, inventory, manufacturing, HR and related back-office processes. | — |
| FSM | Field Service Management software — scheduling, dispatch, mobile work execution, assets and parts for organisations that send engineers to site. | — |
| Documented capability | A product feature evidenced by the vendor's own documentation or an authoritative source — the cited, factual layer of a document. | — |
| Assessed design gap | A shortcoming in current product designs identified by analysis; labelled and confidence-rated, never presented as a cited fact. | — |
| Dispatch | The assignment and routing of field engineers to jobs, manually or via an optimisation engine. | — |
| Work order | The record of a service job — customer, asset, tasks, parts, labour and status. | — |
| Sales pipeline | A stage-based representation of open opportunities/deals from prospecting to closed-won/closed-lost. | sf-pipeline-forecast |
| Marketing automation | Software that automates repetitive marketing tasks (email campaigns, lead nurturing, segmentation) across a contact database. | hubspot-pipelines |
| Lawful basis | One of the six Article 6 UK/EU GDPR grounds a controller must identify and document for each processing purpose. | ico-lawful-basis |
| Consent (UK GDPR) | A freely given, specific, informed and unambiguous indication of a data subject's wishes; as easy to withdraw as to give. | ico-consent |
| Soft opt-in | The narrow PECR exemption allowing electronic-mail marketing of similar products to existing customers whose details were obtained directly and who did not opt out. | ico-pecr-comply |
| PECR | Privacy and Electronic Communications (EC Directive) Regulations 2003; UK rules on electronic marketing/cookies, taking their consent standard from the UK GDPR. | leggov-pecr-2003 |
| Data-model rigidity | The degree to which a CRM/ERP's fixed object/field structure and platform limits constrain modelling of real-world entities. | sf-edition-limits |
| Governor limits | Platform-enforced ceilings on resource use (queries, records, API calls) in a multi-tenant system, bounding in-platform logic. | salesforceben-governor-limits |
| Universal Journal | SAP S/4HANA's single line-item table (ACDOCA) unifying Financial Accounting and Controlling so financial data reconciles by construction. | sap-universal-journal |
| Multi-book accounting | Maintaining multiple parallel sets of books (e.g. local GAAP and IFRS) from one stream of transactions. | oracle-netsuite-multibook |
| MTD (Making Tax Digital) | HMRC's mandatory digital VAT record-keeping and return-submission regime for VAT-registered UK businesses. | govuk-mtd-vat |
| RTI (Real Time Information) | UK PAYE regime under which employers report pay and deductions to HMRC on or before each payday (FPS/EPS). | govuk-running-payroll |
| ViDA (VAT in the Digital Age) | EU package mandating structured e-invoicing and digital reporting, adopted 11 March 2025, phased to 2035. | ec-vida |
| EN 16931 | European semantic data model for the core elements of an electronic invoice, underpinning EU e-invoicing/ViDA. | ec-en16931-einvoicing |
| Offline priming / offline profile | The configured subset of records pre-downloaded to a device so an FSM mobile app functions without connectivity. | salesforce-fsm-offline-parent |
| Optimisation engine (FSM) | An automated scheduler that assigns and sequences many jobs at once against goals (minimise travel, maximise utilisation), distinct from a manual board. | ms-d365fs-rso-overview |
| Van stock (trunk stock) | Parts inventory held on an engineer's vehicle and decremented as consumed on jobs. | salesforce-fsm-inventory |
| Connected / predictive service | Service triggered by asset telemetry (IoT) rather than a customer call or fixed maintenance calendar. | ms-d365fs-connected |
| Suite vendor | A supplier offering CRM, ERP and/or FSM as integrated modules under one platform and data model (e.g. Salesforce, Dynamics 365, SAP, Oracle). | msft-d365-sales-pricing |
| SME specialist | A vendor whose primary design point is the small/medium business, sold on simple per-user pricing (e.g. Pipedrive, Zoho, Odoo, Sage). | pipedrive-pricing |
| Mid-market | Buyers between SME and enterprise (broadly 100–1,000 employees); often the least-well-served segment in this market. | mdf-europe-cloud-erp |
| Total cost of ownership (TCO) | The multi-year cost of a system — licences plus implementation, integration, administration and change — not the headline subscription alone. | nutshell-salesforce-issues |
| Data residency vs data sovereignty | Residency is where data is stored; sovereignty is whose law can compel access to it. EU residency does not by itself confer sovereignty. | edpb-schrems2-recs |
| EU Data Boundary | Microsoft's commitment to store and process specified customer data within the EU/EFTA, a market response to sovereignty demand. | msft-eu-data-boundary |
| Offline-first | An app that reads/writes a local device store as the normal case and reconciles with the server on connectivity, versus treating offline as a degraded fallback. | ms-d365fs-offline-sync |
| Sync conflict (FSM mobile) | A divergence between device and server copies of a record edited on both sides before syncing; often resolved by whole-record overwrite rather than field-level merge. | ms-d365fs-offline-sync |
| Priming (initial sync) | The first full download of the configured offline record set to a device before offline use is reliable; incomplete priming causes blank agenda screens. | salesforce-fsm-offline-parent |
| Scheduling policy | The named bundle of work rules and service objectives that governs an FSM scheduling run — the ruleset the optimiser consults. | sf-fsm-scheduling-policies |
| Work rule (scheduling constraint) | A hard, pass/fail filter eliminating resources ineligible for a service appointment (skill, territory, availability, time window). | sf-fsm-work-rules |
| Service objective (optimisation goal) | A weighted, soft scoring criterion applied to eligible candidates (minimise travel, ASAP, minimise overtime, preferred resource). | sf-fsm-service-objectives |
| Engine effort level | An FSM optimisation setting trading solution quality against computation time per scheduling run. | ms-rso-configuration |
| In-day / single-resource optimisation | A narrower re-optimisation pass over today's remaining bookings or one technician's day, used to absorb cancellations/disruption. | ms-rso-schedule-optimization |
| Line status (estimated / allocated / used) | The state of a product line on a work order; *allocated* reserves stock without deducting it, *used* deducts it from the resource's warehouse. | ms-d365fs-inventory-overview |
| Inventory journal | Append-only ledger entry written on every stock change (allocation, use, receipt, adjustment, transfer, RMA receipt); the FSM→ERP integration hook. | ms-d365fs-inventory-overview |
| RMA (Return Merchandise Authorization) | The record authorising a return (what may be returned, price, action), finalised by an RMA receipt that adjusts inventory and assets. | ms-d365fs-inventory-overview |
| First-time fix (FTF) | Completing a job on the first visit; in the parts context, its dependence on the correct part being on the van. | — |
| Entitlement | Record of the service a customer is contractually owed (coverage, hours, SLA tier), checked and ideally decremented against work. | sf-entitlements-milestones |
| Not-to-exceed (NTE) | A pre-approved ceiling on the price/cost of a work order above which special approval is required. | ms-d365fs-nte |
| Contract-to-cash | The path from signed contract and entitlements, through delivered work, to a raised, compliant invoice posted in finance. | ms-d365fs-agreements-overview |
| Outcome-based (servitization) billing | Charging for a guaranteed result (uptime, output) rather than time, materials or a fixed fee. | ifs-outcome-based-paas |
| Install base | The population of deployed assets with configuration, location and service history; the record against which field service is planned. | servicemax-asset360 |
| Condition-based maintenance (CBM) | Maintenance triggered when a monitored parameter crosses a defined threshold — distinct from forecasting. | ifs-apm |
| Predictive maintenance (PdM) | Maintenance timed by a learned forecast of imminent failure / remaining useful life; materially harder than CBM and data-dependent. | ms-cfs-architecture |
| Digital twin (device twin) | A synchronised digital representation of a physical asset fed by live telemetry; in FSM most often a narrow IoT device twin (cf. ISO 23247). | iso-23247-1 |
| Predictive lead scoring | A lead score from a model trained on the tenant's own historical won/lost records, not admin-set point rules; data-hungry, needs a minimum training volume. | ms-d365-predictive-lead-scoring |
| Lead routing / assignment rule | Rule- or model-driven allocation of a new lead to an owner or queue; typically one active ruleset with a default-owner fallback. | sf-lead-assignment-rules |
| Forecast category (rollup) | Aggregation of opportunity amounts into buckets (Pipeline, Best Case, Commit, Closed) driven by stage; a "forecast" is the gross rollup of rep-entered opportunities. | sf-collaborative-forecasts |
| Sales cadence / sequence | A defined, sometimes branched series of outreach steps (call, email, task) sellers work against a prioritised list. | sf-sales-engagement-cadences |
| Activity capture | Automatic logging of emails/meetings against CRM records; may store data outside the standard reporting model. | sf-einstein-activity-capture |
| CPQ (configure-price-quote) | Tooling that configures products, applies pricing/discount rules and generates a quote; depth concentrates in premium tiers. | sf-cpq-quotes |
| Custom object / table | A buyer-defined entity added to model something the standard schema omits; typically tier-gated and capped. | sf-custom-objects |
| Matching rule vs duplicate rule | A matching rule defines how two records are judged the same; a duplicate rule defines the action on a match (block/warn/allow). | sf-matching-rules |
| Service-protection / rolling API limit | A platform ceiling on API calls over a moving window (per user/licence/company), returning 429/403 on exhaustion. | sf-api-rolling-limits |
| iPaaS | Integration Platform as a Service — hosted middleware (MuleSoft, Zapier, Make) connecting the CRM to other systems. | sf-mulesoft |
| Change Data Capture (CDC) | A near-real-time feed of record changes the CRM publishes so downstream systems sync without polling. | sf-change-data-capture |
| Customer Data Platform (CDP) | A system that unifies multi-source customer data into a persistent resolved profile (Data Cloud; Customer Insights). | sf-data-cloud |
| Case (service) | The unit of work in a service desk — a customer question, issue or request tracked from intake to closure with fields, owner, status and a thread. | sf-service-cases |
| Omnichannel (service) | The promise that intake from email, chat, phone, social and messaging lands in one work queue and one customer context, not per-channel silos. | ms-d365cs-omnichannel |
| Deflection | Resolving a customer need via self-service or a bot so it never becomes a human-handled contact; the headline metric AI service tooling is sold on. | zendesk-ai-agents |
| Agent-assist / Copilot | AI that supports a human representative (summaries, reply drafts, knowledge lookup) rather than replacing them. | ms-d365cs-copilot |
| Autonomous agent (agentic AI) | AI configured to conduct and resolve a customer conversation end-to-end without a human in the loop ("Agentforce"-style). | sf-agentforce |
| Send gate | The point in a marketing-automation pipeline where the product decides whether a message may lawfully be sent; *native* if it refuses to send without a valid basis by default, *bolted-on* if enforcement is separately enabled. | ms-ci-consent-settings |
| Preference centre | The self-service page where a contact chooses which marketing purposes they receive, versus a single global unsubscribe. | sf-pardot-pref-pages |
| Suppression record | Retained data that lets a product *not* re-contact an opted-out person; in tension with erasure, which removes identifying data. | ico-consent |
| Perpetual inventory | An inventory record continuously updated by each receipt, issue and adjustment so on-hand quantity and value are always current; contrasts with periodic stocktake-only accounting. | design-details-costing-methods |
| Costing / valuation method (FIFO / standard / average) | The rule valuing stock decreases: FIFO (oldest cost first), standard (fixed baseline + variances), average/moving-average (rolling weighted average). | design-details-costing-methods |
| MRP (Material Requirements Planning) | Calculation netting gross demand (orders, forecasts, BoM-dependent demand) against supply (on-hand, on-order), generating lead-time-offset planned orders. | sap-mrp-pp |
| Reorder point / reordering rule | A min/max threshold that triggers a replenishment order — restocking logic distinct from statistical forecasting. | odoo-reordering-rules |
| Tracking dimension (batch / serial) | An inventory dimension that, once enabled per item, tracks that item by lot or unit through receipt, storage, issue and return. | d365scm-tracked-components |
| EORI number | Economic Operators Registration and Identification number (GB- or XI-prefixed) required to move goods into/out of the UK customs territory. | govuk-eori |
| Intrastat | EU statistical declaration of intra-EU goods movements above set thresholds; for GB traders now applies only to Northern Ireland↔EU movements post-Brexit. | hmrc-notice60-intrastat |
| GTIN (Global Trade Item Number) | GS1's globally unique item identifier encoded in retail/trade barcodes, linking a physical item to its data record and enabling traceability. | gs1uk-gtin |
| Bullwhip effect | Amplification of demand variability up a supply chain, driven by batching, lead-time and forecasting behaviour; a design pressure against rigid MRP. | sloan-bullwhip |
| HCM (Human Capital Management) | System of record for people data (records, org structure, absence, benefits), distinct from the payroll calculation engine. | ms-d365hr-payroll-api |
| Gross-to-net | Payroll calculation turning gross pay into net pay via tax, NI, pension and other deductions. | govuk-running-payroll |
| FPS (Full Payment Submission) | RTI return sent to HMRC on or before payday reporting pay/deductions for each employee. | govuk-running-payroll |
| EPS (Employer Payment Summary) | RTI return for adjustments HMRC cannot derive from the FPS (statutory-pay recoveries, no-payment periods). | govuk-running-payroll |
| Auto-enrolment | Legal duty to automatically enrol eligible jobholders into a qualifying workplace pension and contribute. | tpr-employers |
| Payroll integration (vs native payroll) | An HCM suite passing employee/pay data to a separate payroll engine rather than computing net pay itself. | ms-d365hr-payroll-api |
| Cost of realisation | Total spend/effort to turn licensed ERP capability into a working, adopted system (services, migration, integration, customisation, change, upgrade tail) — distinct from the licence fee. | rand-erp-cost |
| Licence-to-services multiple | Ratio of implementation-services cost to first-year software licence/subscription; rule of thumb 1–3×. | rand-erp-cost |
| Clean core | SAP's principle of keeping the standard core free of unsupported modifications so upgrades stay low-cost/low-risk; extensions live in sanctioned layers. | sap-clean-core |
| Upgrade debt | Accumulated future cost of re-testing/re-working customisations at every release, created by modifying the core. | sap-clean-core |
| Big-bang go-live | Switching the whole organisation to the new ERP at once, versus phased or parallel-run rollout. | cio-hershey |
| Systems integrator (SI) | Third-party consultancy that implements the ERP; in the UK/EU the partner ecosystem, not the vendor, does most realisation work. | rand-erp-cost |
| Record-to-report (R2R) | End-to-end finance process from posting transactions, through reconciliation and adjustment, to consolidated management and statutory reporting. | oracle-fusion-fcc |
| Financial close (period close) | Periodic finalising of the books — locking sub-ledgers, reconciling, posting adjustments, running intercompany/consolidation, producing reportable results. | ns-period-close-checklist |
| Account reconciliation | Control tying a GL balance to an independent source and evidencing it; distinct from bank-statement matching. | oracle-account-reconciliation |
| Close checklist / task management | A governed, dependency-aware list of close tasks with owners, due dates and status. | ms-d365-period-close-workspace |
| Financial close management (FCM) | Software category automating reconciliation, close tasks and consolidation on top of or beside the ERP ledger. | blackline-fcm |
| SAF-T (Standard Audit File for Tax) | OECD-defined XML schema for handing accounting data to a tax authority/auditor; scope varies by EU member state. | oecd-saf-t |
| Data residency | Where personal data is physically stored and processed — a geography choice; distinct from sovereignty. | ico-international-transfers |
| Data sovereignty | Whose law can compel access to data, regardless of where it is stored; EU residency does not by itself confer sovereignty (Schrems II; US CLOUD Act). | edpb-schrems2-recs |
| Transfer instrument (SCC / IDTA) | The legal mechanism making a restricted transfer lawful — adequacy, the EU 2021 Standard Contractual Clauses, or the UK IDTA/Addendum. | eurlex-scc-2021-914 |
| DSAR propagation | Executing an access or erasure request across every system holding the person's data (CRM + ERP + FSM + warehouse + backups), not just the system of entry. | ico-right-of-access |
| ROPA (Records of Processing Activities) | The controller/processor register of processing activities required by UK/EU GDPR Article 30. | ico-ropa-documentation |
| Sub-processor | A third party a vendor engages to process customer personal data; the controller needs visibility and objection rights (Article 28). | ico-controller-processor-contracts |
| US CLOUD Act | US law enabling US-jurisdiction orders for data held abroad; the sovereignty exposure that EU residency alone does not remove. | doj-cloud-act |
