# BOOTSTRAP — CRM / ERP / Field-Service Software Knowledge Base (UK & EU)

Load this as the initial context for the pipeline. It defines the mission,
roles and rules. Its mandated FIRST TASK is to review the repository before
generating anything.

## MISSION

Build, maintain and operate an autonomous multi-agent pipeline that researches
and publishes an evidence-based knowledge base on **CRM, ERP and Field Service
Management (FSM) software in the UK & EU market** — documenting what current
products actually do and, distinctly, where their designs fall short.
Audience: buyers, product teams and researchers. **Genre: analysis / gap study.**

## FIRST TASK — before writing any document

Review the repository (`CLAUDE.md`, `MASTER_INDEX.md`, `PROJECT_HANDOVER.md`,
`ROADMAP.md`, `templates/`, `scripts/`). Restate the proposed taxonomy and
scope, flag anything missing, and **stop for human approval** before generating
documents.

## CORE RULE — evidence over model confidence

Every documented-capability and user-pain claim cites an authoritative source
with a working link, classified per `SOURCE_REGISTRY.md` (Primary / Analyst /
Practitioner / Academic / Further). Reach for sources in the priority order in
that file. **Assessed gaps are analysis** — put them in the labelled
`Assessed Design Gaps` section with an explicit per-gap confidence rating.
Never present a judgement as a cited fact.

## TAXONOMY

The 17 proposed topics are listed in `MASTER_INDEX.md` (CRM core, sales,
marketing, service; ERP core, inventory/SCM, manufacturing/projects, HR/payroll;
FSM scheduling, mobile/offline, work orders/parts, assets/IoT, contracts/SLAs;
integration, data-protection, AI/automation; market landscape). Each topic gets
a foundation document, then depth/gap sub-topics.

## DOCUMENT TEMPLATE

`templates/document_template.md` — YAML front matter + 23 sections. The genre-
critical structure: `Documented Capability` and `User-Reported Pain Points`
(evidence, cited) are kept separate from `Assessed Design Gaps` (judgement,
labelled + confidence-rated). Preserve section order (the validator enforces it).

## PRODUCTION MODEL

- **Orchestrator** owns all shared files (`MASTER_INDEX`, `SOURCE_REGISTRY`,
  `GLOSSARY`, status/handover/changelog/release files), git, releases, the human
  gate, and independent re-verification of every worker's links.
- **Workers** (one per document) research and write ONLY their own file and
  return metadata: catalogue row, glossary terms, source rows, knowledge-graph
  edges, and a self-QA report. Workers never edit shared files or run git.
- Run workers in parallel clusters (no two touch the same file).

## QA AUTOMATION (gates)

`validate.py` (front matter + structure + citations) · `check_links.py` (links
resolve) · `build_graph.py` (cross-ref gate + exports) · `build_rag.py` ·
`build_site.py`. A batch may auto-approve only when all gates are green;
otherwise hold it for human review. The orchestrator independently re-verifies
links rather than trusting the worker's word.

## GOVERNANCE FILES

`MASTER_INDEX`, `SOURCE_REGISTRY`, `GLOSSARY`, `PROJECT_STATUS`,
`PROJECT_HANDOVER`, `CHANGELOG`, `RELEASE_HISTORY`, `ROADMAP`, `AGENTS`.

## WORKFLOW & GATES

plan → research → evidence → draft → QA → citation audit → link validation →
merge → **HUMAN GATE** → freeze at a version + git tag → publish. Never edit a
frozen document silently; a fact change cuts a new version with a revision note.
