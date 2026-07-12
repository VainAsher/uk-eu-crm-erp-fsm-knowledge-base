# Agents

Roles in the multi-agent pipeline.

## Orchestrator (the main session)

Owns everything shared and everything irreversible:

- All shared files: `MASTER_INDEX`, `SOURCE_REGISTRY`, `GLOSSARY`, and the
  status / handover / changelog / release / roadmap files.
- git: commits, tags, releases.
- The **human gate**: presents each batch for approval; never finalises without it.
- **Independent verification**: re-runs link checks itself and spot-checks
  primary sources rather than trusting a worker's report.
- Merges worker metadata; runs the full QA suite; freezes and publishes.

## Worker (one per document)

- Researches and writes **only its own document file**.
- **Never** edits shared files or runs git.
- Self-runs the QA gates (`validate.py`, markdownlint, `check_links.py`) before
  returning.
- Returns metadata to the orchestrator: catalogue row, knowledge-graph edges,
  new glossary terms, new source-registry rows, and a QA + confidence report.

## Conflict-avoidance rule

Because no two agents ever write the same file, workers run in **parallel
clusters** with zero merge conflict. This one constraint is what makes the
pipeline fast and safe.

## Reliability note

If a background worker stalls (API error) before saving, resume it from its
transcript rather than restarting cold — its research context is preserved.
