# Master Index

Catalogue of all knowledge-base documents. Updated by the orchestrator after
every approved document.

**Last updated:** 2026-07-12 — Cluster 3 (4 CRM depth docs) approved & frozen at v1.0.0 (release 0.4.0). **13 documents.**

## Legend

Status: `draft` · `in-review` · `approved` · `frozen` · `superseded`
Confidence: evidence sufficiency — `High` · `Medium` · `Low`
Category: `CRM` · `ERP` · `FSM` · `Cross-cutting` · `Market`

## Documents

| ID | Title | Topic | Tier | Market | Version | Status | Confidence | Path |
|----|-------|-------|------|--------|---------|--------|-----------|------|
| crm-foundations | CRM Software (UK & EU): Foundations, Capabilities & Design Gaps | CRM: Foundations, Capabilities & Design Gaps | 1 | UK, EU | 1.0.0 | approved | Medium | `docs/01-crm/crm-foundations.md` |
| erp-foundations | ERP Software (UK & EU): Foundations, Capabilities & Design Gaps | ERP: Foundations, Capabilities & Design Gaps | 1 | UK, EU | 1.0.0 | approved | Medium | `docs/02-erp/erp-foundations.md` |
| fsm-foundations | Field Service Management Software (UK & EU): Foundations, Capabilities & Design Gaps | FSM: Foundations, Capabilities & Design Gaps | 1 | UK, EU | 1.0.0 | approved | Medium | `docs/03-fsm/fsm-foundations.md` |
| market-uk-eu-landscape | CRM / ERP / FSM in the UK & EU: Market Structure & Vendor Landscape | UK/EU Market Structure & Vendor Landscape | 4 | UK, EU | 1.0.0 | approved | Medium | `docs/04-market/market-uk-eu-landscape.md` |
| fsm-scheduling-dispatch | FSM Scheduling & Dispatch (UK & EU): Capabilities & Design Gaps | FSM Scheduling & Dispatch | 2 | UK, EU | 1.0.0 | approved | Medium | `docs/03-fsm/fsm-scheduling-dispatch.md` |
| fsm-mobile-offline | FSM Mobile Experience & Offline Operation (UK & EU): Capabilities & Design Gaps | FSM Mobile Experience & Offline | 2 | UK, EU | 1.0.0 | approved | Medium | `docs/03-fsm/fsm-mobile-offline.md` |
| fsm-work-orders-parts | FSM Work Orders, Parts & Returns (UK & EU): Capabilities & Design Gaps | FSM Work Orders, Parts & Returns | 2 | UK, EU | 1.0.0 | approved | Medium | `docs/03-fsm/fsm-work-orders-parts.md` |
| fsm-assets-iot-predictive | FSM Assets, IoT & Predictive Service (UK & EU): Capabilities & Design Gaps | FSM Assets, IoT & Predictive Service | 2 | UK, EU | 1.0.0 | approved | Low | `docs/03-fsm/fsm-assets-iot-predictive.md` |
| fsm-contracts-slas-billing | FSM Contracts, SLAs & Billing (UK & EU): Capabilities & Design Gaps | FSM Contracts, SLAs & Billing | 2 | UK, EU | 1.0.0 | approved | Medium | `docs/03-fsm/fsm-contracts-slas-billing.md` |
| crm-sales-lead-management | CRM Sales & Lead Management (UK & EU): Capabilities & Design Gaps | CRM Sales & Lead Management | 2 | UK, EU | 1.0.0 | approved | Medium | `docs/01-crm/crm-sales-lead-management.md` |
| crm-marketing-automation-consent | CRM Marketing Automation & Consent (UK & EU): Capabilities & Design Gaps | CRM Marketing Automation & Consent | 2 | UK, EU | 1.0.0 | approved | Medium | `docs/01-crm/crm-marketing-automation-consent.md` |
| crm-service-case-management | CRM Customer Service & Case Management (UK & EU): Capabilities & Design Gaps | CRM Customer Service & Case Management | 2 | UK, EU | 1.0.0 | approved | Medium | `docs/01-crm/crm-service-case-management.md` |
| crm-data-integration | CRM Data Model, Quality & Integration (UK & EU): Capabilities & Design Gaps | CRM Data Model, Quality & Integration | 2 | UK, EU | 1.0.0 | approved | Medium | `docs/01-crm/crm-data-integration.md` |

## Topic coverage

Cluster 1 (foundations + market) complete. Remaining topics are depth/gap
sub-topics beneath each category.

| Topic | Category | Status |
|-------|----------|--------|
| CRM foundations & landscape | CRM | ✅ `crm-foundations` (v1.0.0) |
| ERP foundations & landscape | ERP | ✅ `erp-foundations` (v1.0.0) |
| FSM foundations & landscape | FSM | ✅ `fsm-foundations` (v1.0.0) |
| UK/EU market structure & vendor landscape | Market | ✅ `market-uk-eu-landscape` (v1.0.0) |
| FSM scheduling & dispatch | FSM | ✅ `fsm-scheduling-dispatch` (v1.0.0) |
| FSM mobile experience & offline | FSM | ✅ `fsm-mobile-offline` (v1.0.0) |
| FSM work orders, parts & returns | FSM | ✅ `fsm-work-orders-parts` (v1.0.0) |
| FSM assets, IoT & predictive service | FSM | ✅ `fsm-assets-iot-predictive` (v1.0.0) |
| FSM contracts, SLAs & billing | FSM | ✅ `fsm-contracts-slas-billing` (v1.0.0) |
| CRM sales & lead management | CRM | ✅ `crm-sales-lead-management` (v1.0.0) |
| CRM marketing automation & consent | CRM | ✅ `crm-marketing-automation-consent` (v1.0.0) |
| CRM customer service & case management | CRM | ✅ `crm-service-case-management` (v1.0.0) |
| CRM data model, quality & integration | CRM | ✅ `crm-data-integration` (v1.0.0) |
| ERP finance, inventory, HR/payroll | ERP | depth — planned |
| Integration & platform architecture | Cross-cutting | planned |
| Data protection, residency & compliance | Cross-cutting | planned |
| AI & automation in CRM/ERP/FSM | Cross-cutting | planned |

## Knowledge graph (cross-references)

*Format: `doc-a → relationship → doc-b`.*

- `crm-foundations` → *integrates with / bought alongside* → `erp-foundations`; *shares customer model with* → `fsm-foundations`; *contextualised by* → `market-uk-eu-landscape`
- `erp-foundations` → *shares master data with* → `crm-foundations`; *provides finance/inventory backend for* → `fsm-foundations`; *situated within* → `market-uk-eu-landscape`
- `fsm-foundations` → *depends on* → `crm-foundations`, `erp-foundations`; *contextualised by* → `market-uk-eu-landscape`
- `market-uk-eu-landscape` → *provides market context for* → `crm-foundations`, `erp-foundations`, `fsm-foundations`
- `fsm-scheduling-dispatch` → *deepens* → `fsm-foundations`; *feeds schedule to* → `fsm-mobile-offline`; *assigns demand from* → `fsm-work-orders-parts`; *schedules triggers from* → `fsm-assets-iot-predictive`; *constrained by SLA clock of* → `fsm-contracts-slas-billing`
- `fsm-mobile-offline` → *deepens* → `fsm-foundations`; *surfaces edit conflicts from* → `fsm-scheduling-dispatch`; *records consumption/returns for* → `fsm-work-orders-parts`; *captures asset data for* → `fsm-assets-iot-predictive`; *captures reports/signatures for* → `fsm-contracts-slas-billing`
- `fsm-work-orders-parts` → *deepens* → `fsm-foundations`; *depends on booking mechanics of* → `fsm-scheduling-dispatch`; *records consumption via* → `fsm-mobile-offline`; *updates service history of* → `fsm-assets-iot-predictive`; *supplies parts/warranty data to* → `fsm-contracts-slas-billing`; *hands off inventory/finance to* → `erp-foundations`
- `fsm-assets-iot-predictive` → *deepens* → `fsm-foundations`; *feeds work orders into* → `fsm-work-orders-parts`; *triggers scheduling in* → `fsm-scheduling-dispatch`; *surfaces telemetry in* → `fsm-mobile-offline`; *enables outcome/uptime contracts in* → `fsm-contracts-slas-billing`
- `fsm-contracts-slas-billing` → *deepens* → `fsm-foundations`; *consumes entitlements from* → `fsm-work-orders-parts`; *prices uptime from* → `fsm-assets-iot-predictive`; *generates visits into* → `fsm-scheduling-dispatch`; *bills through* → `erp-foundations`
- `crm-sales-lead-management` → *deepens* → `crm-foundations`; *hands consent posture to* → `crm-marketing-automation-consent`; *shares account/contact model with* → `crm-service-case-management`; *depends on integration analysis of* → `crm-data-integration`; *hands won deals to* → `erp-foundations`
- `crm-marketing-automation-consent` → *deepens* → `crm-foundations`; *exchanges scoring/consent with* → `crm-sales-lead-management`; *shares consent model with* → `crm-service-case-management`; *depends on erasure/reconciliation architecture of* → `crm-data-integration`
- `crm-service-case-management` → *deepens* → `crm-foundations`; *shares account/contact model with* → `crm-sales-lead-management`; *shares consent/preference model with* → `crm-marketing-automation-consent`; *depends on single-customer-view of* → `crm-data-integration`; *bounded by field dispatch of* → `fsm-foundations`
- `crm-data-integration` → *deepens* → `crm-foundations`; *supplies data model/dedupe to* → `crm-sales-lead-management`; *provides record accuracy/consent-data model for* → `crm-marketing-automation-consent`; *governs data quality for* → `crm-service-case-management`; *syncs master data with* → `erp-foundations`
