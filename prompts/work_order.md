# WORK ORDER

Supply this after `bootstrap.md` to scope a single document.

## Rules (binding)

- **One document per work order.** Do not draft more than one document.
- **Read `PROJECT_HANDOVER.md` first.**
- **Follow `templates/document_template.md` exactly** — section order and front
  matter are enforced by `scripts/validate.py`.
- **Evidence over confidence.** Cite documented capability and user pain; label
  and confidence-rate assessed gaps.
- **Self-run the QA gates** before returning:
  - `python scripts/validate.py <your-file>`
  - `npx --no-install markdownlint-cli2 --fix <your-file>`
  - `python scripts/check_links.py <your-file>`
- **Update the indexes** (orchestrator only) after approval.
- **Stop for human approval** before finalising.

## This work order

- **Document id:** `___`
- **Title:** `___`
- **Category / Topic / Market:** `___`
- **document_type:** foundation | capability-deep-dive | gap-analysis | comparison | market-context
- **Vendors to examine:** `___`
- **Key questions this document must answer:** `___`
- **Known sources to start from:** `___`

## Return (worker → orchestrator)

1. `MASTER_INDEX` catalogue row.
2. Knowledge-graph edges.
3. New `GLOSSARY` terms (term | definition | source-key).
4. New `SOURCE_REGISTRY` rows (key | source | class | publisher | url).
5. QA results + confidence rating + any unverifiable-claim flags.
