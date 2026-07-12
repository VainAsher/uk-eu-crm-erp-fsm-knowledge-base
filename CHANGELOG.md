# Changelog

All notable changes to this repository. Format based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); the repository follows
date-based releases (see `RELEASE_HISTORY.md`).

## [Unreleased]

*Cluster 1 frozen. Next: FSM depth/gap sub-topics.*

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
