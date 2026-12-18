---
name: bigquery-gold
description: BigQuery query and pipeline work on Gold Layer analytics tables (Bronze→Silver→Gold medallion architecture) — GA4 BigQuery Export schema (event_params UNNEST), common field-name gotchas, backfill rules, dry-run cost discipline. Use when writing or debugging any BigQuery query against a GA4 export or medallion pipeline.
---

# BigQuery Gold Skill

## Purpose
Ensures every BigQuery query against a GA4-fed medallion pipeline (Bronze → Silver → Gold) is correct against GA4's actual export schema and your own project's previously-discovered field-name/scheduling gotchas, not written from assumption.

---

## Activation Protocol (run before any BigQuery work)
1. Read your project's own build plan/blueprint for what the target query or table actually needs to answer (e.g. segmentation requirements, comparison baselines)
2. Read your project's own troubleshooting log in full — real incidents (scheduling bugs, field-name gotchas) already found once can silently repeat on a fresh query if skipped
3. Confirm which layer (Bronze/Silver/Gold) actually has the data needed — don't assume Gold has a field that only exists in Bronze/Silver

---

## Decision Tree — which layer to query
```
├─ Raw per-event debugging, checking what a specific GA4 event actually sent →
│   Bronze (`<ga4_property_id>.events_*`) — requires UNNEST(event_params)
├─ Cleaned, deduplicated, flattened event-level data →
│   Silver (`<your_silver_dataset>.events_flat`)
├─ Session-level aggregates, dashboard/reporting queries, baseline comparisons →
│   Gold (`<your_gold_table>`) — whatever table your dashboard/report is built on
└─ Unsure which layer has a field → check Bronze first (rawest), then confirm
    it survived the Silver/Gold transforms rather than assuming
```

---

## BigQuery Gate — run before any query is executed or trusted

| # | Check | Requirement | Status |
|---|---|---|---|
| 1 | Dry run first | Every query dry-run'd, estimated bytes scanned reported, before actual execution — per Google's own cost-control guidance | — |
| 2 | Field names verified against live schema | Never assume a field name from memory or a similar project — GA4's export schema has real gotchas (e.g. `browser`, not `browser_type`, is the actual field in some export versions); confirm against the live table's schema before writing the query | — |
| 3 | `event_params` extraction | Uses `UNNEST(event_params)`, checks the correct value field (`string_value`/`int_value`/`double_value`/`float_value`) — Google's own docs warn the schema doesn't enforce which is populated | — |
| 4 | `dml_statistics.*` fields | Nested inside the struct (e.g. `dml_statistics.inserted_row_count`), never assumed as a top-level field — verify the exact nesting against BigQuery's own INFORMATION_SCHEMA docs before use | — |
| 5 | Backfill `@run_time` rule | Set to `X+1 00:00:00 UTC` to load date X; range end is exclusive; never a future timestamp — use a hardcoded `DECLARE` + direct MERGE instead if it would be | — |
| 6 | Bot/traffic-quality filtering carried forward consistently | If your project has an established bot-filter or traffic-quality field, apply it identically across every new table/dashboard built on the same source — contamination logic doesn't become architecture-specific just because the pipeline changed | — |
| 7 | Segmentation by the right flag, not date range alone | If comparing two versions/experiments/builds of the same thing, segment by an explicit flag field (e.g. a build-variant column) rather than relying on a date cutoff — versions can coexist in the same table | — |
| 8 | Schedule timing awareness | Any new scheduled query checked against the source export's actual completion time before setting a run time — a query that "succeeds" while reading before the day's data finished writing will silently return zero/partial rows | — |

Cannot trust a query's result with blank rows — each is "checked" or "not applicable, because <reason>".

---

## What NOT to do (per Google's own BigQuery/GA4 documentation)
- Do not assume a scheduled query "succeeded" means it loaded real rows — check row counts, not just job status
- Do not query `event_params` without `UNNEST()` — it's a repeated RECORD, not a flat column
- Do not assume all four `event_params.value` sub-fields are equivalent — check which one is actually populated for a given parameter
- Do not run an un-dry-run'd query against a large table "just to check something quickly" — dry run first, every time, no exceptions
- Do not carry a field name over from a different project or from memory without confirming it against the live schema

---

## Method Reference

| Technique | Serves | Source |
|---|---|---|
| Dry run before execution, report estimated bytes | Cost control, catches an accidentally-unfiltered full-table scan before it runs | Google BigQuery cost-control documentation |
| `UNNEST(event_params)` + check all value fields | Correctly extracts GA4 custom parameters from the repeated RECORD structure | GA4 BigQuery Export schema documentation |
| Partition-aware queries (`event_date` filters) | Reduces bytes scanned on a date-partitioned table | Google BigQuery partitioning documentation |
| Segment by an explicit build/experiment flag, not date range | Lets multiple versions coexist in the same table without a manual date cutoff | General data-warehousing practice |
| Schedule Silver/Gold queries after the source export completes | Prevents silent zero-row failures from reading before the day's data finished writing | General data-pipeline practice |

Sources:
- [GA4 BigQuery Export schema documentation](https://support.google.com/analytics/answer/7029846)
- [BigQuery cost-control best practices](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)
- [BigQuery partitioned tables documentation](https://docs.cloud.google.com/bigquery/docs/partitioned-tables)

---

## Note
Genericized from a project-specific build (an SPA-to-MPA site migration tracked via GA4/BigQuery). Project-specific table names, container IDs, and file references were replaced with placeholders — fill in your own project's specifics via the Activation Protocol above rather than assuming this skill already knows them.
