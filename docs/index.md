# UK & EU CRM / ERP / Field-Service Software Knowledge Base

!!! warning "Independent analysis — not vendor or purchasing advice"
    This is a research reference produced by an automated, source-cited pipeline. Documented capabilities are cited to vendor and authoritative sources; assessed design gaps are labelled analysis with a confidence rating, not fact. Verify against current product versions before relying.

Evidence-based, source-cited analysis of CRM, ERP and Field Service Management software in the UK & EU market — capabilities and design gaps.

**20 documents** across **20 topics** — every factual claim carries a citation to a vendor or authoritative source, assessed gaps are labelled and confidence-rated, and links, citations and structure are checked automatically in CI.

*Confidence: 0 High · 18 Medium · 2 Low.*  *Market: UK, EU 20.*

## Class 1 — Category foundations (CRM / ERP / FSM)

- [CRM Software (UK & EU): Foundations, Capabilities & Design Gaps](01-crm/crm-foundations.md) — *CRM: Foundations, Capabilities & Design Gaps* (UK, EU)
- [ERP Software (UK & EU): Foundations, Capabilities & Design Gaps](02-erp/erp-foundations.md) — *ERP: Foundations, Capabilities & Design Gaps* (UK, EU)
- [Field Service Management Software (UK & EU): Foundations, Capabilities & Design Gaps](03-fsm/fsm-foundations.md) — *FSM: Foundations, Capabilities & Design Gaps* (UK, EU)

## Class 2 — Capability deep-dives

- [CRM Data Model, Quality & Integration (UK & EU): Capabilities & Design Gaps](01-crm/crm-data-integration.md) — *CRM Data Model, Quality & Integration* (UK, EU)
- [CRM Marketing Automation & Consent (UK & EU): Capabilities & Design Gaps](01-crm/crm-marketing-automation-consent.md) — *CRM Marketing Automation & Consent* (UK, EU)
- [CRM Sales & Lead Management (UK & EU): Capabilities & Design Gaps](01-crm/crm-sales-lead-management.md) — *CRM Sales & Lead Management* (UK, EU)
- [CRM Customer Service & Case Management (UK & EU): Capabilities & Design Gaps](01-crm/crm-service-case-management.md) — *CRM Customer Service & Case Management* (UK, EU)
- [ERP Finance & Financial Close (UK & EU): Capabilities & Design Gaps](02-erp/erp-finance-close.md) — *ERP Finance & Financial Close* (UK, EU)
- [ERP HR & Payroll (UK & EU): Capabilities & Design Gaps](02-erp/erp-hr-payroll.md) — *ERP HR & Payroll (UK/EU)* (UK, EU)
- [ERP Implementation, Cost & Failure Risk (UK & EU): The Cost-of-Realisation Gap](02-erp/erp-implementation-tco.md) — *ERP Implementation, Cost & Failure Risk* (UK, EU)
- [ERP Inventory & Supply Chain (UK & EU): Capabilities & Design Gaps](02-erp/erp-inventory-supply-chain.md) — *ERP Inventory & Supply Chain* (UK, EU)
- [FSM Assets, IoT & Predictive Service (UK & EU): Capabilities & Design Gaps](03-fsm/fsm-assets-iot-predictive.md) — *FSM Assets, IoT & Predictive Service* (UK, EU)
- [FSM Contracts, SLAs & Billing (UK & EU): Capabilities & Design Gaps](03-fsm/fsm-contracts-slas-billing.md) — *FSM Contracts, SLAs & Billing* (UK, EU)
- [FSM Mobile Experience & Offline Operation (UK & EU): Capabilities & Design Gaps](03-fsm/fsm-mobile-offline.md) — *FSM Mobile Experience & Offline* (UK, EU)
- [FSM Scheduling & Dispatch (UK & EU): Capabilities & Design Gaps](03-fsm/fsm-scheduling-dispatch.md) — *FSM Scheduling & Dispatch* (UK, EU)
- [FSM Work Orders, Parts & Returns (UK & EU): Capabilities & Design Gaps](03-fsm/fsm-work-orders-parts.md) — *FSM Work Orders, Parts & Returns* (UK, EU)

## Class 3 — Gap analyses

- [AI & Automation across CRM/ERP/FSM (UK & EU): Capabilities & Design Gaps](05-cross-cutting/ai-automation.md) — *AI & Automation in CRM/ERP/FSM* (UK, EU)
- [Data Protection, Residency & Compliance across CRM/ERP/FSM (UK & EU): Capabilities & Design Gaps](05-cross-cutting/data-protection-residency.md) — *Data Protection, Residency & Compliance* (UK, EU)
- [Integration & Platform Architecture across CRM/ERP/FSM (UK & EU): Capabilities & Design Gaps](05-cross-cutting/integration-platform-architecture.md) — *Integration & Platform Architecture* (UK, EU)

## Class 4 — Cross-cutting & market context

- [CRM / ERP / FSM in the UK & EU: Market Structure & Vendor Landscape](04-market/market-uk-eu-landscape.md) — *UK/EU Market Structure & Vendor Landscape* (UK, EU)

## Knowledge graph

??? note "Cross-reference graph (click to expand)"

    ```mermaid
    graph LR
      subgraph Tier1["Tier 1"]
        crm_foundations["crm-foundations"]
        erp_foundations["erp-foundations"]
        fsm_foundations["fsm-foundations"]
      end
      subgraph Tier2["Tier 2"]
        crm_data_integration["crm-data-integration"]
        crm_marketing_automation_consent["crm-marketing-automation-consent"]
        crm_sales_lead_management["crm-sales-lead-management"]
        crm_service_case_management["crm-service-case-management"]
        erp_finance_close["erp-finance-close"]
        erp_hr_payroll["erp-hr-payroll"]
        erp_implementation_tco["erp-implementation-tco"]
        erp_inventory_supply_chain["erp-inventory-supply-chain"]
        fsm_assets_iot_predictive["fsm-assets-iot-predictive"]
        fsm_contracts_slas_billing["fsm-contracts-slas-billing"]
        fsm_mobile_offline["fsm-mobile-offline"]
        fsm_scheduling_dispatch["fsm-scheduling-dispatch"]
        fsm_work_orders_parts["fsm-work-orders-parts"]
      end
      subgraph Tier3["Tier 3"]
        ai_automation["ai-automation"]
        data_protection_residency["data-protection-residency"]
        integration_platform_architecture["integration-platform-architecture"]
      end
      subgraph Tier4["Tier 4"]
        market_uk_eu_landscape["market-uk-eu-landscape"]
      end
      crm_foundations -->|integrates with / bought| erp_foundations
      crm_foundations -->|integrates with / bought| fsm_foundations
      crm_foundations -->|integrates with / bought| market_uk_eu_landscape
      erp_foundations -->|shares master data with| crm_foundations
      erp_foundations -->|shares master data with| fsm_foundations
      erp_foundations -->|shares master data with| market_uk_eu_landscape
      fsm_foundations -->|depends on| crm_foundations
      fsm_foundations -->|depends on| erp_foundations
      fsm_foundations -->|depends on| market_uk_eu_landscape
      market_uk_eu_landscape -->|provides market context | crm_foundations
      market_uk_eu_landscape -->|provides market context | erp_foundations
      market_uk_eu_landscape -->|provides market context | fsm_foundations
      fsm_scheduling_dispatch -->|deepens| fsm_foundations
      fsm_scheduling_dispatch -->|deepens| fsm_mobile_offline
      fsm_scheduling_dispatch -->|deepens| fsm_work_orders_parts
      fsm_scheduling_dispatch -->|deepens| fsm_assets_iot_predictive
      fsm_scheduling_dispatch -->|deepens| fsm_contracts_slas_billing
      fsm_mobile_offline -->|deepens| fsm_foundations
      fsm_mobile_offline -->|deepens| fsm_scheduling_dispatch
      fsm_mobile_offline -->|deepens| fsm_work_orders_parts
      fsm_mobile_offline -->|deepens| fsm_assets_iot_predictive
      fsm_mobile_offline -->|deepens| fsm_contracts_slas_billing
      fsm_work_orders_parts -->|deepens| fsm_foundations
      fsm_work_orders_parts -->|deepens| fsm_scheduling_dispatch
      fsm_work_orders_parts -->|deepens| fsm_mobile_offline
      fsm_work_orders_parts -->|deepens| fsm_assets_iot_predictive
      fsm_work_orders_parts -->|deepens| fsm_contracts_slas_billing
      fsm_work_orders_parts -->|deepens| erp_foundations
      fsm_assets_iot_predictive -->|deepens| fsm_foundations
      fsm_assets_iot_predictive -->|deepens| fsm_work_orders_parts
      fsm_assets_iot_predictive -->|deepens| fsm_scheduling_dispatch
      fsm_assets_iot_predictive -->|deepens| fsm_mobile_offline
      fsm_assets_iot_predictive -->|deepens| fsm_contracts_slas_billing
      fsm_contracts_slas_billing -->|deepens| fsm_foundations
      fsm_contracts_slas_billing -->|deepens| fsm_work_orders_parts
      fsm_contracts_slas_billing -->|deepens| fsm_assets_iot_predictive
      fsm_contracts_slas_billing -->|deepens| fsm_scheduling_dispatch
      fsm_contracts_slas_billing -->|deepens| erp_foundations
      crm_sales_lead_management -->|deepens| crm_foundations
      crm_sales_lead_management -->|deepens| crm_marketing_automation_consent
      crm_sales_lead_management -->|deepens| crm_service_case_management
      crm_sales_lead_management -->|deepens| crm_data_integration
      crm_sales_lead_management -->|deepens| erp_foundations
      crm_marketing_automation_consent -->|deepens| crm_foundations
      crm_marketing_automation_consent -->|deepens| crm_sales_lead_management
      crm_marketing_automation_consent -->|deepens| crm_service_case_management
      crm_marketing_automation_consent -->|deepens| crm_data_integration
      crm_service_case_management -->|deepens| crm_foundations
      crm_service_case_management -->|deepens| crm_sales_lead_management
      crm_service_case_management -->|deepens| crm_marketing_automation_consent
      crm_service_case_management -->|deepens| crm_data_integration
      crm_service_case_management -->|deepens| fsm_foundations
      crm_data_integration -->|deepens| crm_foundations
      crm_data_integration -->|deepens| crm_sales_lead_management
      crm_data_integration -->|deepens| crm_marketing_automation_consent
      crm_data_integration -->|deepens| crm_service_case_management
      crm_data_integration -->|deepens| erp_foundations
      erp_finance_close -->|deepens| erp_foundations
      erp_finance_close -->|deepens| erp_inventory_supply_chain
      erp_finance_close -->|deepens| erp_hr_payroll
      erp_finance_close -->|deepens| erp_implementation_tco
      erp_finance_close -->|deepens| crm_foundations
      erp_inventory_supply_chain -->|deepens| erp_foundations
      erp_inventory_supply_chain -->|deepens| erp_finance_close
      erp_inventory_supply_chain -->|deepens| erp_hr_payroll
      erp_inventory_supply_chain -->|deepens| erp_implementation_tco
      erp_inventory_supply_chain -->|deepens| fsm_work_orders_parts
      erp_hr_payroll -->|deepens| erp_foundations
      erp_hr_payroll -->|deepens| erp_finance_close
      erp_hr_payroll -->|deepens| erp_inventory_supply_chain
      erp_hr_payroll -->|deepens| erp_implementation_tco
      erp_implementation_tco -->|deepens| erp_foundations
      erp_implementation_tco -->|deepens| market_uk_eu_landscape
      erp_implementation_tco -->|deepens| erp_finance_close
      erp_implementation_tco -->|deepens| erp_inventory_supply_chain
      erp_implementation_tco -->|deepens| erp_hr_payroll
      integration_platform_architecture -->|synthesises| crm_foundations
      integration_platform_architecture -->|synthesises| erp_foundations
      integration_platform_architecture -->|synthesises| fsm_foundations
      integration_platform_architecture -->|synthesises| crm_data_integration
      integration_platform_architecture -->|synthesises| data_protection_residency
      integration_platform_architecture -->|synthesises| ai_automation
      data_protection_residency -->|synthesises| crm_foundations
      data_protection_residency -->|synthesises| erp_foundations
      data_protection_residency -->|synthesises| fsm_foundations
      data_protection_residency -->|synthesises| crm_marketing_automation_consent
      data_protection_residency -->|synthesises| market_uk_eu_landscape
      data_protection_residency -->|synthesises| integration_platform_architecture
      data_protection_residency -->|synthesises| ai_automation
      ai_automation -->|synthesises| crm_foundations
      ai_automation -->|synthesises| erp_foundations
      ai_automation -->|synthesises| fsm_foundations
      ai_automation -->|synthesises| crm_sales_lead_management
      ai_automation -->|synthesises| crm_service_case_management
      ai_automation -->|synthesises| fsm_assets_iot_predictive
      ai_automation -->|synthesises| data_protection_residency
      ai_automation -->|synthesises| integration_platform_architecture
      data_protection_residency -->|related| crm_data_integration
    ```

## Machine-readable exports

Generated artefacts live in the repository's `exports/` directory: a knowledge graph (JSON + Mermaid), a capability/gap matrix (CSV/JSON), a coverage report, and a section-level RAG export (`exports/rag/`).

*Site generated by `scripts/build_site.py` — do not edit by hand.*

