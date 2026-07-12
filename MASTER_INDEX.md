# Master Index

Catalogue of all knowledge-base documents. Updated by the orchestrator after
every approved document.

**Last updated:** 2026-07-12 — Cluster 1 (4 foundations) approved & frozen at v1.0.0 (release 0.2.0). **4 documents.**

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

## Topic coverage

Cluster 1 (foundations + market) complete. Remaining topics are depth/gap
sub-topics beneath each category.

| Topic | Category | Status |
|-------|----------|--------|
| CRM foundations & landscape | CRM | ✅ `crm-foundations` (v1.0.0) |
| ERP foundations & landscape | ERP | ✅ `erp-foundations` (v1.0.0) |
| FSM foundations & landscape | FSM | ✅ `fsm-foundations` (v1.0.0) |
| UK/EU market structure & vendor landscape | Market | ✅ `market-uk-eu-landscape` (v1.0.0) |
| FSM scheduling & dispatch | FSM | depth — next cluster |
| FSM mobile experience & offline | FSM | depth — next cluster |
| FSM work orders, parts & returns | FSM | depth — next cluster |
| FSM assets, IoT & predictive service | FSM | depth — next cluster |
| FSM contracts, SLAs & billing | FSM | depth — next cluster |
| CRM sales, marketing-consent, service | CRM | depth — planned |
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
