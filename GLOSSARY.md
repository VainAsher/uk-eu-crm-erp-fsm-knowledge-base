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
