# Source Registry

Every source cited anywhere in the knowledge base is registered here once, with
a stable key, and classified. Documents reference sources by key.

## Source classes

| Class | Meaning | Trust for this KB |
|-------|---------|-------------------|
| Primary | Vendor documentation, official product/release notes, standards texts, regulator guidance | Highest — a documented capability claim needs one of these |
| Analyst | Gartner, Forrester, IDC and similar market research | High for market/positioning; note paywalls |
| Practitioner | Named review platforms (G2, Capterra, Gartner Peer Insights, TrustRadius) and reputable community forums | Evidence of *user-reported* pain only, attributed and dated |
| Academic | Peer-reviewed HCI / operations / information-systems research | High for methodology and general findings |
| Further | Background reading, press, blogs | Context only — never the sole support for a factual claim |

## Source-priority order (what to reach for first)

1. **The vendor's own current documentation / release notes** for any capability claim.
2. **Standards bodies** (W3C/OASIS/ISO/IEC, OpenAPI, OData, OAuth/OIDC/SCIM, iCalendar) for interoperability claims.
3. **UK/EU regulators & official guidance** (ICO, EDPB, GOV.UK, EUR-Lex) for compliance touchpoints.
4. **Analyst research** (Gartner Magic Quadrant / Peer Insights, Forrester Wave, IDC) for market structure and positioning.
5. **Named practitioner evidence** (G2/Capterra/TrustRadius reviews, vendor community forums) for user-reported pain — always attributed.
6. **Academic / independent studies** for cross-vendor or methodological points.

> **Genre rule:** documented capability and user pain must be *cited*; an
> assessed gap is *analysis* and is labelled and confidence-rated, never dressed
> as a cited fact.

## Registry

Each document's own **References** section is the complete, CI-link-checked
citation list for that document. This registry indexes shared, cross-document
and glossary-referenced sources (so every glossary source-key resolves). Keys
are stable; reuse an existing key rather than minting a duplicate.

| Key | Source | Class | Publisher | URL |
|-----|--------|-------|-----------|-----|
| sf-pipeline-forecast | Opportunities & pipeline / forecast detail | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=sales.forecasts3_opportunity_detail.htm&type=5 |
| sf-edition-limits | Edition limits | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=sf.overview_edition_limits.htm&type=5 |
| salesforceben-governor-limits | What Are Salesforce Governor Limits? | Practitioner | Salesforce Ben | https://www.salesforceben.com/what-are-salesforce-governor-limits-best-practices-examples/ |
| hubspot-pipelines | Set up and customize pipelines | Primary | HubSpot | https://knowledge.hubspot.com/object-settings/set-up-and-customize-pipelines |
| pipedrive-pricing | Pipedrive Pricing | Primary | Pipedrive | https://www.pipedrive.com/en/pricing |
| ico-lawful-basis | A guide to lawful basis (UK GDPR) | Primary | ICO | https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/a-guide-to-lawful-basis/ |
| ico-consent | Consent (UK GDPR lawful basis) | Primary | ICO | https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/consent/ |
| ico-pecr-comply | How to comply with the PECR electronic-mail rules (soft opt-in) | Primary | ICO | https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-direct-marketing-using-electronic-mail/how-do-we-comply-with-the-pecr-electronic-mail-marketing-rules/ |
| leggov-pecr-2003 | PECR 2003 (SI 2003/2426) | Primary | legislation.gov.uk | https://www.legislation.gov.uk/uksi/2003/2426/contents/made |
| eurlex-gdpr | Regulation (EU) 2016/679 (GDPR) | Primary | EUR-Lex | https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng |
| sap-universal-journal | Universal Journal (S/4HANA Cloud) | Primary | SAP | https://help.sap.com/docs/SAP_S4HANA_CLOUD/0fa84c9d9c634132b7c4abb9ffdd8f06/523b8a55559ad007e10000000a44538d.html |
| oracle-netsuite-multibook | NetSuite Multi-Book Accounting Overview | Primary | Oracle | https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/chapter_3831567542.html |
| govuk-mtd-vat | Making Tax Digital for VAT (collection) | Primary | GOV.UK / HMRC | https://www.gov.uk/government/collections/making-tax-digital-for-vat |
| govuk-running-payroll | Running payroll: reporting to HMRC (FPS/EPS) | Primary | GOV.UK | https://www.gov.uk/running-payroll |
| ec-vida | VAT in the Digital Age (ViDA) | Primary | European Commission (DG TAXUD) | https://taxation-customs.ec.europa.eu/taxation/vat/vat-digital-age-vida_en |
| ec-en16931-einvoicing | Obtaining a copy of EN 16931 (eInvoicing standard) | Primary | European Commission | https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108971/Obtaining+a+copy+of+the+European+standard+on+eInvoicing |
| salesforce-fsm-offline-parent | Work with Offline Priming in the Field Service Mobile App | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=service.mfs_offline_parent.htm&language=en_US&type=5 |
| salesforce-fsm-inventory | Manage Your Inventory (Field Service) | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=service.fs_manage_your_inventory.htm&type=5 |
| ms-d365fs-rso-overview | Overview of Resource Scheduling Optimization | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/field-service/rso-overview |
| ms-d365fs-connected | Connected Field Service (IoT) | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/field-service/connected-field-service |
| msft-d365-sales-pricing | Dynamics 365 Sales Pricing | Primary | Microsoft | https://www.microsoft.com/en-us/dynamics-365/products/sales/pricing |
| msft-eu-data-boundary | EU Data Boundary | Primary | Microsoft | https://learn.microsoft.com/en-us/privacy/eudb/eu-data-boundary-learn |
| edpb-schrems2-recs | Recommendations 01/2020 on measures that supplement transfer tools | Primary | EDPB | https://www.edpb.europa.eu/our-work-tools/our-documents/recommendations/recommendations-012020-measures-supplement-transfer_en |
| mdf-europe-cloud-erp | Europe Cloud ERP Market Size, Share & Growth | Analyst | MarketDataForecast | https://www.marketdataforecast.com/market-reports/europe-cloud-erp-market |
| nutshell-salesforce-issues | Salesforce issues: TCO analysis | Practitioner | Nutshell | https://www.nutshell.com/nutshell-vs-salesforce/salesforce-issues |
| ms-d365fs-offline-sync | Configure offline data synchronization (conflict detection) | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/field-service/mobile/offline-data-sync |
| sf-fsm-scheduling-policies | Create and Manage Field Service Scheduling Policies | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=service.pfs_scheduling.htm&language=en_US&type=5 |
| sf-fsm-work-rules | Create and Manage Field Service Work Rules | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=sf.pfs_optimization_theory_work_rules.htm&language=en_US&type=5 |
| sf-fsm-service-objectives | Create and Manage Field Service Objectives | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=sf.pfs_optimization_theory_service_objectives.htm&language=en_US&type=5 |
| ms-rso-configuration | Configure Resource Scheduling Optimization | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/field-service/rso-configuration |
| ms-rso-schedule-optimization | Create optimization schedules in RSO | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/field-service/rso-schedule-optimization |
| ms-d365fs-inventory-overview | Overview of inventory, purchasing, and returns (D365 Field Service) | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/field-service/inventory-purchasing-returns-overview |
| sf-entitlements-milestones | Set Up Entitlements and Milestones | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=service.entitlements_milestones_parent.htm&type=5 |
| ms-d365fs-nte | Not-to-exceed values on work orders | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/field-service/work-order-not-to-exceed |
| ms-d365fs-agreements-overview | Customer agreements overview (D365 Field Service) | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/field-service/agreements-overview |
| ifs-outcome-based-paas | The shift to Outcome-Based Selling and Product-as-a-Service | Further | IFS | https://blog.ifs.com/the-shift-to-outcome-based-selling-and-product-as-a-service-paas/ |
| servicemax-asset360 | ServiceMax Asset 360 for Salesforce | Primary | PTC | https://www.ptc.com/en/products/servicemax/asset-360 |
| ms-cfs-architecture | How Connected Field Service with IoT Hub works | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/field-service/connected-field-service-architecture |
| ifs-apm | Asset Performance Management (IFS Cloud EAM) | Primary | IFS | https://www.ifs.com/en/products/alm/eam/ifs-cloud-eam/asset-performance-management |
| iso-23247-1 | ISO 23247-1:2021 — Digital twin framework for manufacturing | Primary | ISO | https://www.iso.org/standard/75066.html |
| sf-custom-objects | Create Custom Objects | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=platform.dev_objectcreate_task_parent.htm&type=5 |
| sf-matching-rules | Matching Rules | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=sf.matching_rules_about.htm&type=5 |
| sf-api-rolling-limits | Understanding API Rolling Limits | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=002888831&language=en_US&type=1 |
| sf-mulesoft | MuleSoft (integration/API platform) | Primary | Salesforce | https://www.salesforce.com/mulesoft/ |
| sf-change-data-capture | Change Data Capture | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=platform.change_data_capture.htm&type=5 |
| sf-data-cloud | Data Cloud (introduction) | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=platform.data_cloud_intro.htm&type=5 |
| ms-d365-predictive-lead-scoring | Prioritize leads through predictive scores | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/sales/work-predictive-lead-scoring |
| sf-lead-assignment-rules | Guidelines for Assignment Rules | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=service.customize_leadrules.htm&language=en_US&type=5 |
| sf-collaborative-forecasts | Set Up Collaborative Forecasts | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=sf.forecasts3_setup_intro.htm&language=en_US&type=5 |
| sf-sales-engagement-cadences | Cadence Builder (Sales Engagement) | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=sales.hvs_cadences.htm&language=en_US&type=5 |
| sf-einstein-activity-capture | Setup Considerations for Einstein Activity Capture | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=sales.aac_setup_things_to_know.htm&language=en_US&type=5 |
| sf-cpq-quotes | Create and Edit Salesforce CPQ Quotes | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=sales.cpq_make_a_quote.htm&language=en_US&type=5 |
| sf-service-cases | Set Up and Manage Cases in Service Cloud | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=service.cases_intro.htm&type=5 |
| sf-agentforce | Agentforce (agentic AI platform) | Primary | Salesforce | https://www.salesforce.com/agentforce/ |
| ms-d365cs-omnichannel | Omnichannel for Customer Service (introduction) | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/customer-service/introduction-omnichannel |
| ms-d365cs-copilot | Manage Copilot features in Customer Service | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/customer-service/administer/configure-copilot-features |
| zendesk-ai-agents | AI agents / Zendesk AI | Primary | Zendesk | https://www.zendesk.com/service/ai/ |
| ms-ci-consent-settings | Consent management overview (real-time marketing compliance settings) | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/real-time-marketing-compliance-settings |
| sf-pardot-pref-pages | Considerations for Using Email Preference Pages (Account Engagement) | Primary | Salesforce | https://help.salesforce.com/s/articleView?id=mktg.pardot_emails_preference_center_considerations.htm&type=5 |
| design-details-costing-methods | Business Central: Design Details — Costing Methods | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/business-central/design-details-costing-methods |
| sap-mrp-pp | Material Requirements Planning (PP-MRP) | Primary | SAP | https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/fe39e10a9a864a8f8dc9537704f0fa13/a084b853dcfcb44ce10000000a174cb4.html |
| odoo-reordering-rules | Odoo 17.0: Reordering rules | Primary | Odoo | https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/product_management/product_replenishment/reordering_rules.html |
| d365scm-tracked-components | D365 SCM: Register and track batch/serial numbers | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/supply-chain/production-control/tracked-components |
| govuk-eori | Get an EORI number | Primary | GOV.UK / HMRC | https://www.gov.uk/eori |
| hmrc-notice60-intrastat | Notice 60: Intrastat general guide | Primary | HMRC (uktradeinfo) | https://www.uktradeinfo.com/intrastat/notice-60-intrastat-general-guide/ |
| gs1uk-gtin | Barcode numbers and GTINs | Primary | GS1 UK | https://www.gs1uk.org/standards-services/start-with-the-essentials/gtins-and-barcodes |
| sloan-bullwhip | The Bullwhip Effect in Supply Chains | Academic | MIT Sloan Management Review | https://sloanreview.mit.edu/article/the-bullwhip-effect-in-supply-chains/ |
| tpr-employers | Employers (automatic-enrolment duties) | Primary | The Pensions Regulator | https://www.thepensionsregulator.gov.uk/en/employers |
| ms-d365hr-payroll-api | D365 Human Resources: Payroll integration API introduction | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/human-resources/hr-admin-integration-payroll-api-introduction |
| rand-erp-cost | How much does ERP cost? (implementation-to-licence ratios) | Practitioner | Rand Group | https://www.randgroup.com/insights/services/evaluation-selection/how-much-does-erp-cost-pricing-implementation-and-hidden-costs-explained/ |
| sap-clean-core | Clean Core (concept & guidance) | Primary | SAP | https://help.sap.com/docs/clean-core |
| cio-hershey | Supply Chain Management: Hershey's Bittersweet Lesson | Practitioner | CIO | https://www.cio.com/article/270245/supply-chain-management-supply-chain-hershey-s-bittersweet-lesson.html |
| oracle-netsuite-multibook-using | NetSuite: Using Multi-Book Accounting | Primary | Oracle | https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/chapter_3831569045.html |
| oracle-fusion-fcc | Financial Consolidation and Close (Oracle Cloud EPM) | Primary | Oracle | https://www.oracle.com/performance-management/financial-consolidation-close/ |
| ns-period-close-checklist | NetSuite: Using the Period Close Checklist | Primary | Oracle | https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_N1455781.html |
| oracle-account-reconciliation | Account Reconciliation (Oracle Cloud EPM) | Primary | Oracle | https://www.oracle.com/performance-management/account-reconciliation/ |
| ms-d365-period-close-workspace | D365 Finance: Financial period close workspace | Primary | Microsoft | https://learn.microsoft.com/en-us/dynamics365/finance/general-ledger/financial-period-close-workspace |
| blackline-fcm | Financial Close Management | Analyst | BlackLine | https://www.blackline.com/solutions/financial-close-management/ |
| oecd-saf-t | Guidance for the Standard Audit File — Tax, v2.0 | Primary | OECD | https://web-archive-storage.oecd.org/aemint-web-archive-prod/web-archive/cc/ccd3b76ffdaf3c1f3e185a390dba41be2876b0e826925278bbb3e62ad37442bf.pdf |
| ico-international-transfers | International transfers (UK GDPR): IDTA / Addendum / TRA | Primary | ICO | https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/international-transfers/ |
| eurlex-scc-2021-914 | Commission Implementing Decision (EU) 2021/914 (Standard Contractual Clauses) | Primary | EUR-Lex | https://eur-lex.europa.eu/eli/dec_impl/2021/914/oj |
| ico-right-of-access | Right of access (subject access requests) | Primary | ICO | https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/right-of-access/ |
| ico-ropa-documentation | Documentation (Article 30 records of processing) | Primary | ICO | https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/documentation/ |
| ico-controller-processor-contracts | Contracts and liabilities (Article 28 / sub-processors) | Primary | ICO | https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/contracts/ |
| doj-cloud-act | CLOUD Act resources | Primary | US Department of Justice | https://www.justice.gov/criminal/cloud-act-resources |
