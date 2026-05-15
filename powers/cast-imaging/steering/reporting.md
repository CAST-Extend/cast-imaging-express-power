---
inclusion: manual
---

# CAST Imaging — Reporting & Data Export Guide

How to use `download_url` to build reports and export datasets from MCP function responses. Covers the download_url-first workflow, output formats, and report generation patterns.

> **MCP Resource equivalent:** `text2graph://SWE/reporting`

---

## Core Concept: download_url

Every successful `run_text2graph_function` call returns a `metadata` block containing:

```json
{
  "metadata": {
    "total_items": 500,
    "returned": 50,
    "download_url": "http://host:8288/files/<hash>.json",
    "has_more": true
  }
}
```

- **`download_url`** — HTTP URL to download the **complete** result file (all rows, not just the inline preview)
- **`total_items`** — total matching records
- **`returned`** — how many are in the inline `content` (may be auto-truncated)
- **`has_more`** — whether pagination has more pages

---

## When to Use download_url

| Scenario | Approach |
|----------|----------|
| Quick exploration (< 50 rows) | Read inline `content` directly |
| Medium datasets (50–500 rows) | Inline content is usually sufficient |
| Large datasets (> 500 rows) | Use `download_url` — inline content is auto-truncated |
| Report generation | Always use `download_url` for complete data |
| Data export / ETL | Always use `download_url` |

---

## preview_limit Parameter

Control how much appears inline vs. in the download file:

```json
{
  "function_name": "list_transactions",
  "arguments": {"application": "shopizer115", "limit": 1000},
  "preview_limit": 10
}
```

- `limit=1000` → the query fetches 1000 rows (available in `download_url`)
- `preview_limit=10` → only 10 rows appear inline in `content`

**Auto-truncation rules:**
- If `preview_limit` is omitted and `limit` > `PREVIEW_TRIGGER_THRESHOLD` (default: 500), inline content is auto-truncated to `PREVIEW_LIMIT` (default: 50 rows)
- `HARD_LIMIT` caps the maximum query limit server-side (default: 10,000)

---

## Report Generation Workflow

### Step 1: Collect Data with High Limits

```json
{"function_name": "list_transactions", "arguments": {"application": "my_app", "limit": 5000}, "preview_limit": 5}
```

Read the `download_url` from the response metadata.

### Step 2: Retrieve Full Dataset

Use the download URL to get the complete JSON file:

```python
import requests
import json

url = "http://host:8288/files/<hash>.json"
response = requests.get(url)
data = response.json()
```

### Step 3: Process and Format

Transform the data into your desired report format (HTML, CSV, Markdown).

---

## Output Format Patterns

### Markdown Report

```markdown
# Transaction Portfolio Report — {application}

## Summary
- Total transactions: {count}
- Technologies: {tech_list}
- Largest transaction: {name} ({object_count} objects)

## By Technology
| Technology | Count | Avg Size |
|-----------|-------|----------|
| Spring MVC | 45 | 23 objects |
| ...

## Top 10 by Size
| Transaction | Objects | Entry Points |
|------------|---------|--------------|
| ...
```

### CSV Export

```csv
name,technology,object_count,entry_points,exit_points
"UserLogin",Spring MVC,34,1,3
...
```

### HTML Report

Generate a self-contained HTML file with embedded CSS for styling tables and charts.

---

## Common Report Recipes

### Transaction Portfolio

```
1. list_transactions(application, limit=5000, order_by="count_desc") → download_url
2. Aggregate by technology, type, size buckets
3. Format as portfolio summary + detailed table
```

### Quality Dashboard

```
1. list_insights(application, limit=500, order_by="violation_count_desc") → download_url
2. insight_occurrences(application, top 10 rules) → download_urls
3. object_profile(application, profile_type="centrality") → download_url
4. Cross-reference: violations × centrality = prioritized backlog
```

### Modernization Assessment

```
1. list_insights(application, insight_type="CloudReady", limit=500) → download_url
2. list_insights(application, insight_type="Container", limit=500) → download_url
3. object_profile(application, profile_type="object_type") → download_url
4. Combine: blockers by category + technology distribution + remediation effort
```

### Data Flow Inventory

```
1. list_data_graphs(application, limit=2000) → download_url
2. For top N: data_graph_composition → download_urls
3. Aggregate: tables accessed, technologies involved, entry points
```

---

## File Cache

Downloaded files are cached on the MCP server. Use these tools to manage the cache:

| Tool | Purpose |
|------|---------|
| `get_file_cache_stats` | Check cache size, file count, age range |
| `trigger_file_cache_sweep` | Force cleanup of old cached files |

Default cache lifetime: 24 hours (configurable via `FILE_CACHE_MAX_AGE_HOURS` env var).

---

## Best Practices

- Always use `download_url` for reports — never rely on inline content for complete datasets
- Set `preview_limit` to a small number (5–10) when you only need a quick sanity check inline
- Use `limit` up to `HARD_LIMIT` (10,000) for comprehensive reports
- For datasets larger than `HARD_LIMIT`, paginate with `skip` and collect multiple download URLs
- Cache download URLs for the session — they remain valid for 24 hours
- Generate reports in the format most useful to the consumer (HTML for stakeholders, CSV for data teams, Markdown for documentation)
