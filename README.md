# UK & EU CRM / ERP / Field-Service Software Knowledge Base

An evidence-based knowledge base analysing **CRM, ERP and Field Service
Management (FSM) software in the UK & EU market** — what current products
documentably do, and where their designs fall short.

Produced by an autonomous multi-agent research pipeline. It is **independent
analysis, not vendor or purchasing advice**: documented capabilities are cited
to authoritative sources; assessed design gaps are labelled analysis with a
confidence rating, not fact.

## How it works

An **orchestrator** coordinates **worker agents**, one per document. Every
document follows `templates/document_template.md` and passes an automated QA
suite (structure, citation integrity, link liveness, cross-reference
resolution) before it is frozen and published.

- Method &amp; rules: `CLAUDE.md`
- Where the project stands: `PROJECT_STATUS.md`, `PROJECT_HANDOVER.md`
- The plan: `ROADMAP.md`
- Sources &amp; how they're ranked: `SOURCE_REGISTRY.md`
- Seed the pipeline: `prompts/bootstrap.md` then `prompts/work_order.md`

## Genre discipline

This is a **gap study**. Each document keeps a cited *evidence* layer
(`Documented Capability`, `User-Reported Pain Points`) structurally separate
from a labelled *judgement* layer (`Assessed Design Gaps`). A judgement never
wears the costume of a fact.

## Local QA

```bash
python scripts/validate.py                 # structure + front matter + citations
python scripts/check_links.py docs/**/*.md # link liveness
python scripts/build_graph.py              # graph + capability/gap matrix + cross-ref gate
python scripts/build_site.py               # generate MkDocs site
```

## Status

**Complete and published** — 20 documents across CRM, ERP, FSM, market and
cross-cutting (releases 0.2.0–0.6.0). Live site:
<https://vainasher.github.io/uk-eu-crm-erp-fsm-knowledge-base/>. Now in
maintenance / review-cycle mode. See `PROJECT_STATUS.md`.
