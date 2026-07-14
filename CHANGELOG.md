# Changelog

All notable changes to this repository. Format based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); the repository follows
date-based releases (see `RELEASE_HISTORY.md`).

## [Unreleased]

### Process hardening (make quality model-independent, for lower-powered workers)

- `scripts/audit_genre.py` — new gate mechanising the "judgement ≠ fact" rule:
  every gap must carry Evidence basis / Confidence / So what; evidence sections
  must cite; each Confidence must be High/Medium/Low. Format-agnostic. Wired into
  CI (`qa.yml`) as `--strict`.
- `prompts/worker_contract.md` — new binding worker spec: write-file-first
  (crash-safety), canonical gap block, confidence rubric with a "no High on
  evidence-absence/vendor-marketing" floor, pre-seeded source bot-block list,
  a four-command self-check gate, and a machine-readable JSON return.
- `templates/document_template.md` — Assessed Design Gaps now shows the canonical
  `## Gap N` worked block inline (examples beat prose for weaker models).
- `check_links.py` allowlist pre-seeded with the known review-site/vendor
  bot-blocks; `build_graph.py` CSV pinned to LF + `.gitattributes` (CI parity).

## [0.6.0] — 2026-07-14

### Added (Cluster 5 — cross-cutting, final; auto-approved on green QA)

- `docs/05-cross-cutting/integration-platform-architecture.md` — the CRM↔ERP↔FSM seams; iPaaS cost; no shared master-data model; "the stack has no owner of its seams". Medium.
- `docs/05-cross-cutting/data-protection-residency.md` — DSAR/erasure propagation across systems; residency vs sovereignty (Schrems II / CLOUD Act); sub-processor sprawl; ISO 27001/27701/SOC 2. Medium.
- `docs/05-cross-cutting/ai-automation.md` — AI across the stack; value-vs-hype asymmetry; AI Act / Art. 22 governance under-built; **Low** (honest, given AI hype).

### Changed

- `scripts/check_links.py` — allowlist +make.com, +pipedrive.com (vendor bot-blocks); fixed a dead ISO 20022 citation (repointed to Bank of England).
- `MASTER_INDEX`, `GLOSSARY` (+7 terms), `SOURCE_REGISTRY` (+7 keys) merged; exports + site regenerated. **Full taxonomy complete — 20 documents across CRM, ERP, FSM, market and cross-cutting.**

## [0.5.0] — 2026-07-13

### Added (Cluster 4 — ERP depth; auto-approved on green QA)

- `docs/02-erp/erp-finance-close.md` — the close is the least-native layer; reconciliation/consolidation sold as separate EPM; MTD/ViDA/Peppol/SAF-T. Medium.
- `docs/02-erp/erp-inventory-supply-chain.md` — inventory accuracy, MRP rigidity, post-Brexit customs (EORI/Intrastat/CDS), GTIN traceability, bullwhip. Medium.
- `docs/02-erp/erp-hr-payroll.md` — HR and payroll as "two products wearing one badge"; RTI/auto-enrolment/SSP-SMP; native-vs-integration. Medium.
- `docs/02-erp/erp-implementation-tco.md` — the cost-of-realisation gap; documented public failures (Lidl €500m, Birmingham ~£216.5m, Surrey, Revlon, Hershey); statistics attributed as directional. Medium.

### Changed

- `scripts/check_links.py` — allowlist +unit4.com (vendor bot-block caught in independent verification).
- `MASTER_INDEX`, `GLOSSARY` (+28 terms), `SOURCE_REGISTRY` (+20 keys) merged; exports + site regenerated. **All three product categories (CRM, ERP, FSM) now fully deep.**

## [0.4.0] — 2026-07-12

### Added (Cluster 3 — CRM depth; auto-approved on green QA)

- `docs/01-crm/crm-sales-lead-management.md` — lead-scoring thresholds/opacity, forecast reliability, EAC reporting-silo, CPQ end-of-sale. Medium.
- `docs/01-crm/crm-marketing-automation-consent.md` — consent modelled as stored attribute not a first-class send gate; MS enforcement model as counter-example; EDPB deceptive-design + Nouwens. Medium.
- `docs/01-crm/crm-service-case-management.md` — omnichannel fragmentation, AI-deflection vs 64% customer preference (two Gartner surveys), KB staleness. Medium.
- `docs/01-crm/crm-data-integration.md` — data-model rigidity/governor limits, matching-vs-duplicate rules, CRM↔ERP sync, iPaaS cost. Medium.

### Changed

- `MASTER_INDEX`, `GLOSSARY` (+21 terms), `SOURCE_REGISTRY` (+19 glossary-referenced keys) merged; exports + site regenerated. CRM category now has full depth coverage.

## [0.3.0] — 2026-07-12

### Added (Cluster 2 — FSM depth/gap; auto-approved on green QA per standing mandate)

- `docs/03-fsm/fsm-scheduling-dispatch.md` — optimisation at mechanism level (filter-then-score, batch vs in-day, engine effort, dispatcher-override concurrency). Medium.
- `docs/03-fsm/fsm-mobile-offline.md` — offline conflicts resolve table-level not field-level; technician overwrites dispatcher by default (MS own docs). Medium.
- `docs/03-fsm/fsm-work-orders-parts.md` — van-stock accuracy, RMA friction, FSM↔ERP inventory-journal seam. Medium.
- `docs/03-fsm/fsm-assets-iot-predictive.md` — capability High but ROI/value **Low** (no independent large-sample field evidence); rated by weakest decision-critical layer. Low.
- `docs/03-fsm/fsm-contracts-slas-billing.md` — contract-to-cash seam, NTE/price-list, servitization-billing immaturity. Medium.

### Changed

- `MASTER_INDEX`, `GLOSSARY` (+21 terms), `SOURCE_REGISTRY` (glossary-referenced + shared FSM sources) merged; exports + site regenerated.
- Operating change: user granted a standing mandate to auto-approve clusters passing the full QA suite, pausing only for gate failures or unverifiable core claims.

## [0.2.0] — 2026-07-12

### Added (Cluster 1 foundations — approved at the human gate)

- `docs/01-crm/crm-foundations.md` — CRM foundations, capabilities & design gaps (Medium; 48 refs). Gap thesis: consent bolted-on not default; data-model rigidity/governor limits; GenAI value gap.
- `docs/02-erp/erp-foundations.md` — ERP foundations (Medium; 30 refs). Gap thesis: cost-of-realisation; customisation-vs-upgrade lock-in; thin UK/EU localisation (MTD/RTI/ViDA/EN 16931).
- `docs/03-fsm/fsm-foundations.md` — FSM foundations (Medium; 39 refs). Gap thesis: offline reliability (evidenced by vendors' own known-issue pages); optimisation real-world fit; IoT/predictive maturity (Low).
- `docs/04-market/market-uk-eu-landscape.md` — UK/EU market structure & vendor landscape (Medium; 34 refs). Gap thesis: SME/mid-market underserved; integration fragmentation; residency≠sovereignty.

### Changed

- `scripts/check_links.py` — allowlist extended (gartner.com, g2.com, capterra.com, trustradius.com, sap.com) for legitimate bot-blocks surfaced during independent verification.
- `MASTER_INDEX`, `GLOSSARY` (+25 terms), `SOURCE_REGISTRY` (shared/glossary-referenced sources) merged; exports + site regenerated.

## [0.1.0] — 2026-07-12

### Added

- Repository bootstrapped from the compliance-pipeline chassis.
- Generalised QA scripts: `validate.py` (now accepts positional files; new
  gap-analysis required sections + front matter), `check_links.py`,
  `build_graph.py` (capability/gap matrix, `market`/`category` fields),
  `build_rag.py`, `build_site.py` (rebranded).
- Gap-analysis document template with the evidence/judgement split.
- Governance scaffolding: `MASTER_INDEX`, `SOURCE_REGISTRY` (ranked authority
  list), `GLOSSARY`, `PROJECT_STATUS`, `PROJECT_HANDOVER`, `ROADMAP`,
  `RELEASE_HISTORY`, `AGENTS`, `CLAUDE.md`, prompts, CI workflows, markdownlint.
- Proposed 17-topic taxonomy (awaiting approval).
