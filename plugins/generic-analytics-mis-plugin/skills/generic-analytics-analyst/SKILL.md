---
name: generic-analytics-analyst
description: Use this skill when analyzing Generic Analytics Pack data - revenue,
  volumes, trends, and pre-built KPIs (count_by_category, total_records). Guides querying
  via the bundled MCP tools instead of ad-hoc SQL.
metadata:
  pack_slug: generic-analytics
  pack_version: 1.0.0
---

# Generic Analytics Pack Analyst

Use the Generic Analytics Pack skill when the input business data is tabular and does not clearly align with any specialized industry-specific analysis packs. This skill serves as an industry-agnostic fallback, providing a foundational analysis when more specific tools are not applicable, ensuring a usable baseline interpretation.

## Available KPIs

- `count_by_category` - **Count by Category**: Record count grouped by the primary categorical dimension. (unit: count)
- `total_records` - **Total Records**: Total number of rows in the primary table. (unit: count)

Not available for this data source (required data was missing): `average_measure`, `sum_measure`, `trend_by_month`

## How to use the MCP tools

1. Call `mcp__mis-mcp-runtime__describe_schema` or `mcp__mis-mcp-runtime__list_kpis` first if you're unsure what's available.
2. Prefer `mcp__mis-mcp-runtime__get_kpi` with one of the KPI ids above over writing SQL.
3. Use `mcp__mis-mcp-runtime__run_safe_query` only for questions no KPI answers, and always as a read-only SELECT with explicit columns.

## Guardrails

- No industry-specific vocabulary is assumed — treat all categorical values literally
- All data access must be read-only
