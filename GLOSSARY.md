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
