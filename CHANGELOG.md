# Changelog

All notable changes to this repository. Format based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); the repository follows
date-based releases (see `RELEASE_HISTORY.md`).

## [Unreleased]

*Awaiting scope approval before document generation.*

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
