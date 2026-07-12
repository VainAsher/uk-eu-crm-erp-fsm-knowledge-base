# UK & EU CRM / ERP / Field-Service Software Knowledge Base

!!! warning "Independent analysis — not vendor or purchasing advice"
    This is a research reference produced by an automated, source-cited pipeline. Documented capabilities are cited to vendor and authoritative sources; assessed design gaps are labelled analysis with a confidence rating, not fact. Verify against current product versions before relying.

Evidence-based, source-cited analysis of CRM, ERP and Field Service Management software in the UK & EU market — capabilities and design gaps.

**9 documents** across **9 topics** — every factual claim carries a citation to a vendor or authoritative source, assessed gaps are labelled and confidence-rated, and links, citations and structure are checked automatically in CI.

*Confidence: 0 High · 8 Medium · 1 Low.*  *Market: UK, EU 9.*

## Class 1 — Category foundations (CRM / ERP / FSM)

- [CRM Software (UK & EU): Foundations, Capabilities & Design Gaps](01-crm/crm-foundations.md) — *CRM: Foundations, Capabilities & Design Gaps* (UK, EU)
- [ERP Software (UK & EU): Foundations, Capabilities & Design Gaps](02-erp/erp-foundations.md) — *ERP: Foundations, Capabilities & Design Gaps* (UK, EU)
- [Field Service Management Software (UK & EU): Foundations, Capabilities & Design Gaps](03-fsm/fsm-foundations.md) — *FSM: Foundations, Capabilities & Design Gaps* (UK, EU)

## Class 2 — Capability deep-dives

- [FSM Assets, IoT & Predictive Service (UK & EU): Capabilities & Design Gaps](03-fsm/fsm-assets-iot-predictive.md) — *FSM Assets, IoT & Predictive Service* (UK, EU)
- [FSM Contracts, SLAs & Billing (UK & EU): Capabilities & Design Gaps](03-fsm/fsm-contracts-slas-billing.md) — *FSM Contracts, SLAs & Billing* (UK, EU)
- [FSM Mobile Experience & Offline Operation (UK & EU): Capabilities & Design Gaps](03-fsm/fsm-mobile-offline.md) — *FSM Mobile Experience & Offline* (UK, EU)
- [FSM Scheduling & Dispatch (UK & EU): Capabilities & Design Gaps](03-fsm/fsm-scheduling-dispatch.md) — *FSM Scheduling & Dispatch* (UK, EU)
- [FSM Work Orders, Parts & Returns (UK & EU): Capabilities & Design Gaps](03-fsm/fsm-work-orders-parts.md) — *FSM Work Orders, Parts & Returns* (UK, EU)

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
        fsm_assets_iot_predictive["fsm-assets-iot-predictive"]
        fsm_contracts_slas_billing["fsm-contracts-slas-billing"]
        fsm_mobile_offline["fsm-mobile-offline"]
        fsm_scheduling_dispatch["fsm-scheduling-dispatch"]
        fsm_work_orders_parts["fsm-work-orders-parts"]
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
    ```

## Machine-readable exports

Generated artefacts live in the repository's `exports/` directory: a knowledge graph (JSON + Mermaid), a capability/gap matrix (CSV/JSON), a coverage report, and a section-level RAG export (`exports/rag/`).

*Site generated by `scripts/build_site.py` — do not edit by hand.*

