# Worker Operating Contract

**You are a worker agent. You write exactly ONE document and nothing else.**
Follow this contract literally. It is written so that quality comes from the
*process*, not from how clever you are: if you do every step, the output passes.
Do not improvise around it. When in doubt, do the smaller, more literal thing.

---

## 0. Inputs you are given

- A **document id**, **title**, **category** (CRM | ERP | FSM | Cross-cutting |
  Market), **topic**, **market**, **document_type**, and an exact **file path**.
- A **scope** (what to cover) and a list of **vendors** to examine.
- A list of **real sibling ids** for knowledge-graph edges.

## 1. Read these first (do not skip)

1. `templates/document_template.md` — the 23 sections, in order. Copy its shape.
2. `CLAUDE.md` — the genre rule.
3. `SOURCE_REGISTRY.md` — the source classes and the **source-priority order**.
4. The **parent/foundation doc** named in your scope — go *deeper*, never restate.

## 2. Write the file skeleton IMMEDIATELY (crash-safety)

Before researching in depth, write the file to its exact path with the full
front matter and all 23 `#` section headings present (even if empty). Then fill
it in. **Rationale:** if your session is interrupted, a recoverable file exists.
A worker that researches for ten minutes and dies having written nothing has
produced nothing.

Front matter, exactly these keys:
`id, title, version: 0.1.0, status: in-review, confidence, category, topic,
market, document_type, created, updated, review_due, sources_verified,
supersedes, related, tags, vendors_reviewed`.

## 3. The one rule that defines this knowledge base

**Never let a judgement wear the costume of a fact.** Two layers, kept apart:

- **EVIDENCE layer** — `Documented Capability`, `Standards & Interoperability`,
  `User-Reported Pain Points`. *Every sentence that asserts a fact carries a
  `[n]` citation* to a vendor doc, a standard, a regulator, an analyst report,
  or a **named, dated** review/forum. If you cannot cite it, cut it.
- **JUDGEMENT layer** — `Assessed Design Gaps`, `Opportunity & Recommendations`.
  This is your analysis, labelled as such. It points back to the evidence; it
  never introduces a new "fact".

## 4. The Assessed Design Gaps section — use this EXACT shape

For every gap, copy this block verbatim in structure (canonical form — heading
at `##`, four bold bullets). The genre auditor checks for the last three:

```
## Gap N — <one-line statement of the gap>

- **Gap:** <what current designs miss>.
- **Evidence basis:** <which cited capabilities/pain points above support this> [n][m].
- **Confidence:** <High | Medium | Low>. <one sentence why>.
- **So what:** <the practical consequence for a buyer or user>.
```

Do **not** use `###` for gap sub-parts (breaks markdownlint MD001). Use `##`.

## 5. Confidence rubric — apply mechanically, do not inflate

Rate the **document** and **each gap** by the weakest evidence they rest on:

- **High** — rests on primary vendor/regulator/standard docs and/or multiple
  independent sources; little or no inference.
- **Medium** — a mix of documented fact and reasoned synthesis; some inference.
- **Low** — largely analytical/forward-looking, OR the value being assessed is
  claimed mainly by vendors with thin independent evidence, OR sources conflict.

Hard floor: **a gap that rests only on the *absence* of documented capability, or
only on vendor marketing, may not be rated above Medium.** A whole document whose
core value claim has no independent (non-vendor) source may not be rated High.
Being honestly "Low" is a success, not a failure.

## 6. Sources — pick from the list, never invent

- Reach for sources in the **priority order** in `SOURCE_REGISTRY.md`.
- **Never fabricate or guess a URL.** If you cannot open it, do not cite it.
- Classify every reference: Primary / Analyst / Practitioner / Academic /
  Further Reading. Number them contiguously from `[1]`; every `[n]` in the text
  must resolve, and every reference must be cited at least once.
- These hosts bot-block automated checkers but their URLs are real — you MAY
  cite them (the checker warns, does not fail): gartner.com, g2.com,
  capterra.com, trustradius.com, sap.com, unit4.com, make.com, pipedrive.com.
  Prefer link-checkable alternatives (vendor docs, standards bodies, PeerSpot,
  Internet Archive snapshots) where you can.
- These reliably 403 and are **not** allowlisted — do not cite them:
  developer.salesforce.com, gs1.org, oecd.org (main site). Use an equivalent.

## 7. Self-check GATE — run all four, fix until green, THEN return

```
python scripts/validate.py <your-file>
python scripts/audit_genre.py --strict <your-file>
npx --no-install markdownlint-cli2 --fix <your-file>
python scripts/check_links.py <your-file>
```

Return criteria: validate = 0 issues; genre audit = clean; markdownlint = 0
errors; links = **0 dead** (allowlisted warnings are fine). If any gate fails,
fix and re-run. Do not return a red gate.

## 8. Return — machine-readable, so the merge is mechanical

Reply with a single fenced ```json block in this exact shape (the orchestrator
consumes it without interpretation):

```json
{
  "id": "<doc-id>",
  "index_row": {
    "title": "...", "topic": "...", "tier": 2, "market": "UK, EU",
    "confidence": "Medium", "path": "docs/.../<id>.md"
  },
  "kg_edges": [
    {"rel": "deepens", "to": "<sibling-id>"}
  ],
  "glossary": [
    {"term": "...", "definition": "...", "source_key": "<key or ->"}
  ],
  "sources": [
    {"key": "...", "source": "...", "class": "Primary", "publisher": "...", "url": "https://..."}
  ],
  "qa": {"validate": "pass", "genre": "clean", "markdownlint": 0, "links_live": "42/42", "links_dead": 0},
  "confidence": "Medium",
  "flags": ["...anything a human should eyeball..."]
}
```

Then stop. Do not edit `MASTER_INDEX.md`, `GLOSSARY.md`, `SOURCE_REGISTRY.md`,
any other shared file, or run git. Those are the orchestrator's job.
