# Master Index

Catalogue of all knowledge-base documents. Updated by the orchestrator after
every approved document.

**Last updated:** 2026-07-12 — Cluster 2 (5 FSM depth docs) approved & frozen at v1.0.0 (release 0.3.0). **9 documents.**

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
| CRM sales, marketing-consent, service | CRM | depth — next cluster |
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
