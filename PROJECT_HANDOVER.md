# Project Handover

**Read this first.** State of the repository and the standing plan for anyone
(human or agent) picking up the work.

**Status:** Bootstrapped. Chassis in place; taxonomy, source authority list and
genre template proposed. **Awaiting human approval of scope before any document
is generated.** 0 documents so far.

---

## 1. What this knowledge base is

Evidence-based analysis of **CRM, ERP and Field Service Management (FSM)
software in the UK & EU market** — what current products documentably do, and
where their designs fall short. Genre: **analysis / gap study**, so every
document separates a cited *evidence* layer from a labelled *judgement* layer
(see `CLAUDE.md`).

## 2. Review-first findings (the mandated survey)

**Chassis reused from the compliance pipeline, unchanged:** orchestrator +
parallel single-file workers; the QA toolchain (`validate`, `check_links`,
`build_graph`, `build_rag`, `build_site`); CI + MkDocs publishing; the
governance file set; and the operating rules (evidence-over-confidence,
one-writer-per-file, freeze/version/release, human gate).

**Parts rebuilt for this subject:**

- **Taxonomy** — 17 topics across CRM / ERP / FSM / cross-cutting / market (see
  §3 and `MASTER_INDEX.md`).
- **Source authority list** — see `SOURCE_REGISTRY.md`; priority order is vendor
  docs → standards → UK/EU regulators → analysts → named practitioner reviews →
  academic.
- **Document template** — a gap-analysis skeleton whose defining feature is the
  structural split of `Documented Capability` / `User-Reported Pain Points`
  (cited evidence) from `Assessed Design Gaps` (labelled, confidence-rated
  judgement). `scripts/validate.py` enforces it.
- **Confidence posture** — because "gaps" are analytical, confidence ratings do
  real work here. Expect a healthy share of Medium/Low on gap-analysis docs;
  that honesty is a feature.

## 3. Proposed topic taxonomy (awaiting approval)

| # | Topic | Category |
|---|-------|----------|
| 1 | CRM core (accounts, contacts, pipeline) | CRM |
| 2 | Sales & lead management | CRM |
| 3 | Marketing automation & consent (UK PECR/GDPR) | CRM |
| 4 | Customer service & case management | CRM |
| 5 | ERP core (finance, GL, procurement) | ERP |
| 6 | Inventory, supply chain & assets | ERP |
| 7 | Manufacturing / project operations | ERP |
| 8 | HR & payroll (UK/EU specifics) | ERP |
| 9 | FSM scheduling & dispatch | FSM |
| 10 | Mobile engineer experience & offline | FSM |
| 11 | Work orders, parts & returns | FSM |
| 12 | Asset, IoT & remote/predictive service | FSM |
| 13 | Contracts, SLAs, warranty & billing | FSM |
| 14 | Integration & platform architecture | Cross-cutting |
| 15 | Data protection, residency & compliance (UK/EU) | Cross-cutting |
| 16 | AI & automation in CRM/ERP/FSM | Cross-cutting |
| 17 | UK/EU market structure & vendor landscape | Market |

**Candidate vendors to anchor evidence** (indicative, not exhaustive):
Salesforce (Sales/Service/Field Service), Microsoft Dynamics 365 (Sales, F&O,
Business Central, Field Service), SAP (S/4HANA, C4C), Oracle (NetSuite, Fusion),
HubSpot, Zoho, IFS, ServiceNow, ServiceMax, ServiceTitan, BigChange (UK),
Commusoft (UK), Joblogic (UK), Sage, Pegasus/Opera, Odoo.

## 4. Open scope questions for the human (please confirm at the gate)

1. **Breadth vs depth** — all 17 topics, or start with one category (e.g. FSM
   first, since the original interest was field-service gaps)?
2. **Buyer segment** — SME, mid-market, enterprise, or all? (Changes which
   vendors anchor the evidence.)
3. **"Gaps" emphasis** — equal capability+gap treatment, or lead with the
   design-gap thesis?
4. **Vendor neutrality** — confirm this stays vendor-neutral analysis (no
   product endorsements).

## 5. Next actions (once scope is approved)

1. Generate foundation documents per approved topic (one worker each, parallel
   cluster), starting with the agreed first batch.
2. Merge metadata, run the full QA suite, freeze at v1.0.0, cut release 0.2.0.
3. Stand up the GitHub remote + Pages (mirror the compliance repo's setup).
