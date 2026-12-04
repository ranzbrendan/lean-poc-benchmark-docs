---
name: lean-poc-benchmark-docs
description: >-
  Use this skill when documenting technical POCs, platform migrations (such as
  SAS to Databricks, Snowflake, or cloud warehouses), pipeline architecture
  comparisons, or compute speed and cost benchmarks for technical analytics or
  engineering teams. Produces clean, chart-and-table-first documentation with
  strict anti-bloat and anti-blue-highlight formatting rules.
---

# Lean Analytics & POC Benchmark Documentation

Produce high-signal, scannable technical POC reports where **tables, charts, and decision trees carry 80% of the information**, and prose carries only the decision rationale and non-obvious caveats.

## Non-Negotiable Formatting Rules (Anti-Bloat & Anti-Blue-Highlight)

Follow these five rules strictly to avoid walls of text and visual clutter:

1. **Zero Link-Spam in Prose:** Do NOT put clickable file links or URLs inside narrative paragraphs. Collect all source notebooks, scripts, queries, and config paths **once** in the final `Appendix` table.
2. **Maximum 1 Callout Box per Document:** Use at most **one** GitHub alert (`> [!WARNING]` or `> [!TIP]`) in the entire document—reserved strictly for a real cost trap or breaking caveat. Never use `> [!NOTE]` callout boxes as section fillers.
3. **Restrained Inline Code Spans:** In body sentences, write concepts in plain text (e.g., "Materialized Views on Serverless SQL" instead of wrapping every term in backticks). Reserve backticks strictly for literal SQL keywords, CLI commands, exact config parameters, or code blocks.
4. **Never Narrate a Table Twice:** If numbers appear in a table or chart, do NOT repeat them in prose. Place at most **3 one-line takeaway bullets** below any table or chart explaining *why* an outlier happened or *when* to pick an option.
5. **Hard Prose Ceiling:** Zero filler introductions ("In this document, we evaluate..."). Keep every paragraph to **2–3 lines maximum**. Lead with the verdict (BLUF — Bottom Line Up Front).

## Mandatory 5-Block Document Structure

Use the full structural blueprint in [poc-template.md](./references/poc-template.md) and adapt columns to the specific POC:

1. **Executive Verdict (BLUF):** 3–5 concise bullets stating the recommended default stack, headline speed/cost delta vs. the legacy baseline, and the #1 cost or operational trap to avoid.
2. **Workload Decision Tree:** A `flowchart LR` or `flowchart TD` Mermaid diagram mapping workload type (e.g., batch ETL, incremental ingestion, BI reporting, ad-hoc exploration) to the exact **Object Type** and **Compute Tier**.
3. **Speed & Cost Benchmark Matrix + Visual Charts:**
   - One normalized Markdown comparison table (`Approach | Object | Compute | Runtime | Compute Units | Est. Cost | Cold Start | Ops Effort`).
   - Clean Mermaid `xychart-beta` bar charts for **Runtime** and **Estimated Cost** so readers spot winners in 3 seconds.
   - Maximum 3 takeaway bullets underneath (anomalies, scaling cliffs, idle/spin-up cost effects).
4. **Object Mechanics & Legacy Translation Table:**
   - Compact matrix comparing object behavior (freshness, storage footprint, concurrency, maintenance).
   - If migrating from a legacy system (e.g., SAS → Databricks), include a concise `Legacy Pattern | Target Equivalent | Key Behavioral Gotcha` table.
5. **Appendix: Test Harness & References:**
   - Dataset row counts/sizes, pricing assumptions (e.g., list DBU rate vs. contracted rate, clearly labeled if illustrative), cluster specs, and the **single** table of notebook/script links.

## Self-Audit Before Finishing

Before presenting any POC document, verify every item below:

- [ ] **Verdict first:** Can a busy analytics lead read the top 5 bullets and know the recommendation?
- [ ] **Callout count ≤ 1:** Are there zero `> [!NOTE]` boxes and at most one high-value warning?
- [ ] **Zero prose link spam:** Are file/notebook links confined to the Appendix table?
- [ ] **No redundant prose:** Did you delete any paragraph that merely repeats numbers already in a table?
- [ ] **Mermaid hygiene:** Are all node labels with parentheses, slashes, or brackets wrapped in double quotes (e.g., `A["Jobs Compute (Photon)"]`)?
- [ ] **Dollar signs escaped:** Is every literal dollar sign in prose escaped as `\$` (e.g., `\$1.45/run`) so Markdown/KaTeX never misparses two `$` signs as math?
