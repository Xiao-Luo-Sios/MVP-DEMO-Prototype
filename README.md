# SIOS Demo — design prototype

A four-tab application shell for the Strategic Inputs Observation System, built as a
stakeholder-review prototype. It is **not** production code: it is a design artifact
intended to be rebuilt in React or Streamlit as a Databricks App.

Every figure in it is a real query result from the `sios_data_dev` catalog, pulled once
through the Databricks Genie connector and baked into the page as embedded JSON. The
prototype therefore runs fully standalone — no warehouse, no credentials, no network.

## Running it

The prototype is static HTML. Any static file server works; it must be served over HTTP
rather than opened as a `file://` path, because the pages load sibling scripts and the
design-system bundle.

**Python** (no install needed):

```bash
python3 -m http.server 8000
```

**Node**:

```bash
npx serve -l 8000
```

Then open <http://localhost:8000/SIOS%20Demo.dc.html>.

Note the `%20` — the filenames contain spaces. If that is awkward in your environment,
rename the two `.dc.html` files and update nothing else; they have no cross-references.

## What's in here

| Path | What it is |
| --- | --- |
| `SIOS Demo.dc.html` | The prototype. Four tabs: MVP Demo, Methodology, Insights, Knowledge Graph. |
| `SIOS Demo-print.dc.html` | Print/PDF copy of the same content as a flowing document. |
| `support.js` | Runtime for the `.dc.html` component format. Do not edit. |
| `doc-page.js` | Paged-document shell used by the print copy. |
| `_ds/broadsheet-…/` | The Broadsheet design system — tokens, stylesheet, component bundle. |

## The four tabs

1. **MVP Demo** — placeholder. Four cards standing in for the existing app, to be ported
   as a route in the shell.
2. **Methodology** — data foundation counts, and the provenance chain from a `claim_id`
   through `provenanced_claim` to the source workbook, sheet and row.
3. **Insights** — the main tab. Scenario resilience heatmap (12 companies × 5 scenarios),
   due-diligence composite bars, risk-flag table, and a placeholder for market data.
4. **Knowledge Graph** — entry-point viewer. Pick a company, mineral or jurisdiction; the
   graph renders that node and its direct neighbours and expands on click.

## Data

| Section | Source | Run |
| --- | --- | --- |
| Scenario resilience | `silver_kg.company_scenario_score` | `silver_kg_scores_20260529_042951` |
| DD composite | `silver_kg.company_dd_composite` | `silver_tier_e_20260525_224711` |
| Risk flags | `silver_kg.company_kill_switch_status`, `company_fraud_flag` | `silver_kg_scores_20260529_042951` |
| Provenance counts | `silver_provenance.provenanced_claim`, `claim_evidence_link`, `evidence` | — |
| Knowledge graph | `neo4j_export.node_*`, `edge_*` | — |

194 rows across seven queries. Note the two run identifiers differ — the DD composite's
latest run predates the scenario scores.

### Known data caveats

These are real properties of the current data, surfaced honestly in the UI rather than
hidden:

- **Risk flags do not discriminate.** All twelve companies show 11 non-PASS kill switches
  and 7 fraud flags. No kill switch has reached PASS; the non-PASS entries are
  `HITL_REVIEW` or `PENDING`.
- **Two companies have no stage.** Arafura and Perpetua carry
  `stage_class_canonical = 'HITL_REVIEW'` and display as "Under review".
- **`scenario.scenario_name` is NULL** for all scenarios. Columns are labelled with
  `v72_short_code` and its meaning instead.
- **`raw_score` is unbounded** and not comparable across scenarios, so heatmap colour is
  min-max normalised within each scenario column; the printed figure is the raw score.
- **Two graph integrity gaps.** Edge `AS-011 → MIN-COBALT` points at a mineral with no
  node row, and Neo Performance Materials has no `OPERATES_IN` edge. Only 6 of the 31
  jurisdictions are touched by any edge.

## Rebuilding as a Databricks App

The prototype used Genie because the task was discovery — Genie is a text-to-SQL layer,
and every question costs an LLM call plus a serverless SQL execution. The production app
should not route through it. The queries are now known, so hold the SQL directly and hit
the warehouse, skipping the LLM entirely.

Ask for `queries.sql` if the seven final statements Genie generated would be useful as a
starting point.
