# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this repository is

A **starter kit** for an agentic *research* workflow that produces an
evidence-based knowledge base on **CRM, ERP and Field Service Management (FSM)
software in the UK & EU market** — its documented capabilities and its design
gaps. The deliverables are Markdown documents. There is no application runtime.

It was scaffolded from a proven pipeline (originally built for an EU/UK
compliance knowledge base). The orchestration model, QA toolchain and
governance files are reused; the taxonomy, source authority list, document
template and confidence posture are specific to this subject.

## Genre: analysis / gap study — the cardinal rule

This is **not** a pure reference. A "gap" is a *judgement*, not a citable fact.
Every document keeps two layers structurally separate:

- **Evidence layer** — `Documented Capability` and `User-Reported Pain Points`.
  Every claim is cited to a vendor doc, a standard, an analyst report, or a
  named, dated review/forum source, with a working link.
- **Judgement layer** — `Assessed Design Gaps` and `Opportunity &
  Recommendations`. Clearly labelled analysis; each gap carries its own
  confidence rating and points back to the evidence supporting it.

**Never let a judgement wear the costume of a fact.** This is the discipline
that makes a gap analysis credible.

## Core operating rules (binding)

- **Evidence over model confidence.** Documented claims need a citable source
  with a resolving link — not the model's prior knowledge.
- **One document per work order.** Do not draft multiple documents in one pass.
- **Read `PROJECT_HANDOVER.md` first.**
- **One writer per file.** A worker agent writes only its own document and
  returns metadata (index row, glossary terms, source rows, graph edges, QA
  report); only the orchestrator edits shared files or runs git.
- **Update the indexes** after completing a document.
- **Stop for human approval** before finalising — a hard gate, not optional.
- **Freeze, version, release.** Approved docs freeze at a semver version and a
  git tag; a fact change cuts a new version with a revision note.

## Document structure

All documents follow `templates/document_template.md`. Preserve the exact
section order and the YAML front matter (`id`, `title`, `version`, `status`,
`confidence`, `category`, `topic`, `market`, `document_type`, dates). The
required sections and front-matter fields are enforced by `scripts/validate.py`.

Front-matter note: `category` is one of `CRM | ERP | FSM | Cross-cutting |
Market`; `market` is the geography (`UK | EU | UK, EU | Global`).

## Quality automation

The reusable QA toolchain (run before approving any document; also runs in CI):

- `scripts/validate.py [FILE ...]` — front matter + 23-section structure +
  citation integrity. Accepts specific files or defaults to all of `docs/`.
- `scripts/audit_genre.py [--strict] [FILE ...]` — mechanises the genre rule:
  every gap carries Evidence basis / Confidence / So what, evidence sections
  cite, and each Confidence is High/Medium/Low. `--strict` gates CI.
- `scripts/check_links.py FILE ...` — every URL resolves (GET; bot-block allowlist).
- `scripts/build_graph.py` — knowledge graph + capability/gap matrix + coverage;
  fails if a cross-reference points at a non-existent, non-planned document.
- `scripts/build_rag.py` — section-level RAG export.
- `scripts/build_site.py` — generates `mkdocs.yml` + `docs/index.md`.

CI (`.github/workflows/qa.yml`) runs the validator, graph, RAG and site
staleness checks plus markdownlint on push; link checking runs on schedule.
`.github/workflows/pages.yml` builds and deploys the MkDocs site.

## Workflow

1. `prompts/bootstrap.md` seeds the pipeline (roles, rules, FIRST TASK = review).
2. `prompts/work_order.md` scopes a single document.
3. `prompts/worker_contract.md` is the **binding, checklist-driven spec every
   worker follows** — write-file-first, the evidence/judgement rule, the canonical
   gap block, the confidence rubric, the source rules, the self-check gate, and a
   machine-readable JSON return. It is written so quality comes from the process,
   not model cleverness; give it to every worker verbatim.
4. plan → research → evidence → draft → QA → citation audit → link validation →
   merge → **human gate** → freeze + tag → publish.
