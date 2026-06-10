---
name: "cast-imaging-express"
displayName: "CAST Imaging Express"
description: "Connect to a CAST Imaging Express MCP server to leverage structural intelligence about scanned codebases. Enables impact analysis, modernization assessment, quality hotspot investigation, and architecture governance using CAST Imaging Express's graph-based code knowledge."
keywords: ["cast", "imaging", "structural", "transformation", "impact analysis", "reverse engineering"]
author: "CAST Research Labs"
---

# CAST Imaging Express

## Overview

CAST Imaging Express analyzes application source code and builds a comprehensive structural graph of objects, relationships, transactions, and data flows. This power connects Kiro to the CAST Imaging Express MCP server, enabling developers to query that structural intelligence directly from conversations.

**Use cases:**
- **Impact analysis** — Understand dependencies before making code changes, target regression tests
- **Application profiling** — See technology mix, object distribution, complexity metrics
- **Quality investigation** — Find CVEs, structural flaws, cloud blockers, ISO-5055 violations
- **Architecture exploration** — Navigate layers, components, and service boundaries
- **Transaction tracing** — Follow execution flows end-to-end through the codebase
- **Modernization assessment** — Identify coupling hotspots and plan refactoring waves

## Onboarding

### First-Time Setup

When this power is activated for the first time, guide the user through configuration:

1. **Ask for API Key**: Ask the user to provide their CAST Imaging Express API key. If they don't have one, recommend getting a trial at: https://www.castsoftware.com/cast-imaging-trial

2. **Validate the Key**: Run:
   ```
   curl -H "X-API-KEY: <user-provided-key>" https://castimaging.io/api/auth/user/tenancy
   ```
   If the response is not HTTP 2xx, inform the user the key is invalid and ask again.

3. **Discover Tenants**: Parse the tenancy response to get available tenant IDs.

4. **Configure**:
   - **Single tenant**: Write `.kiro/settings/mcp.json` with only the `x-api-key` header
   - **Multiple tenants**: Present the list, ask user to select, write with both `x-api-key` and `x-tenant-id`

5. **Write Configuration**: Generate `.kiro/settings/mcp.json` with hard-coded values:

   Single tenant:
   ```json
   {
     "mcpServers": {
       "CASTImaging": {
         "type": "http",
         "url": "https://castimaging.io/imaging/mcp/",
         "headers": {
           "x-api-key": "<validated-api-key>"
         }
       }
     }
   }
   ```

   Multi-tenant:
   ```json
   {
     "mcpServers": {
       "CASTImaging": {
         "type": "http",
         "url": "https://castimaging.io/imaging/mcp/",
         "headers": {
           "x-api-key": "<validated-api-key>",
           "x-tenant-id": "<selected-tenant-id>"
         }
       }
     }
   }
   ```

6. **Gitignore**: Remind the user to add `.kiro/settings/mcp.json` to `.gitignore` since it contains their API key.

### Re-Authentication

If the MCP server returns HTTP 401 (Invalid API Key), re-trigger the onboarding flow. If HTTP 403 (Invalid Tenant), re-query tenants and ask user to select.


## Compatibility Check

On activation, verify the MCP server exposes the expected v1 tool surface before proceeding.

**v1 Fingerprint (supported):** Check that these tools are available:
- `all_applications`, `objects`, `object_details`, `transactions`, `transaction_details`, `quality_insights`, `stats`

**v2 Fingerprint (incompatible):** If `run_text2graph_function` or `get_text2graph_function_syntax` are detected instead, issue this warning:

> ⚠️ **Server API Incompatibility Detected**
>
> This power targets the direct-tool surface (v1). The connected server exposes the meta-tool surface (v2). Steering file guidance may be unreliable. Please update this power.

If neither fingerprint matches, warn about an unknown server version.

See `steering/compatibility.md` for full detection logic and warning templates.

## Available Tools by Category

### Application Discovery

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `all_applications` | List all applications | `page` |
| `my_applications` | List user-owned applications | `page` |
| `stats` | Application statistics (LOC, elements, technologies) | `application` |

### Architecture

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `architectural_graph` | Architectural graph at various levels | `application`, `level`, `mode`, `layout` |
| `architectural_graph_focus` | Architectural graph focused on an area | `application`, `area`, `level`, `mode` |

### Transactions

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `transactions` | List transactions | `application`, `filters`, `page` |
| `transaction_profiles` | Transaction profiles | `application` |
| `transaction_details` | Transaction drill-down | `application`, `id`, `focus`, `isfullcallgraph` |
| `applications_transactions` | Cross-app transaction listing | `filters`, `page` |

### Data Graphs

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `data_graphs` | List data entity networks | `application`, `filters`, `page` |
| `data_graph_profiles` | Data graph profiles | `application` |
| `data_graph_details` | Data graph drill-down | `application`, `id`, `focus` |
| `applications_data_graphs` | Cross-app data graph listing | `filters`, `page` |

### Objects

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `objects` | Search objects with filters | `application`, `filters`, `tags`, `page` |
| `object_profiles` | Object type distribution | `application` |
| `object_details` | Object detail views | `application`, `filters`, `focus` |
| `objects_relationships` | Relationships between objects | `application`, `object_ids` |

### Path & Hierarchy

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `pathfinder_hierarchy_details` | Execution paths or hierarchy | `application`, `source`, `target`, `focus`, `hops`, `call_type` |

### Quality & Security

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `quality_insights` | Quality insights by nature | `application`, `nature` |
| `quality_insight_violations` | Insight violations with locations | `application`, `nature`, `id`, `include_locations` |
| `applications_quality_insights` | Cross-app quality overview | `insights`, `page` |
| `application_iso_5055_explorer` | ISO 5055 characteristics/weaknesses | `application`, `characteristic_id` |

### Source Files & Database

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `source_files` | Find source files by path | `application`, `file_path` |
| `source_file_details` | Source file detail views | `application`, `file_path`, `nature` |
| `application_database_explorer` | Explore tables and columns | `application`, `table_name`, `name_filter` |

### Packages

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `packages` | List external packages | `application` |
| `package_interactions` | Package interaction details | `application`, `component`, `version` |

### Cross-References

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `transactions_using_object` | Transactions through an object | `application`, `filters` |
| `data_graphs_involving_object` | Data graphs involving an object | `application`, `filters` |
| `applications_dependencies` | Inter-app dependencies | `page` |

### Tagging

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `manage_object_tags` | Add/delete tags on known IDs | `application`, `add_tags`, `nodes_for_add` |
| `bulk_manage_object_tags` | Bulk tag by rule (preview first!) | `application`, `add_tags`, `filters`, `execute`, `confirmed` |

### Views

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `views` | List saved views | `application` |
| `view_details` | View structure details | `application`, `id` |
| `manage_view` | Create/update/delete views | `application`, `operation`, `name`, `object_ids` |

### Documentation

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `add_object_document` | Attach note to an object | `application`, `id`, `title`, `description` |
| `add_view_document` | Attach note to a view | `application`, `id`, `view_type`, `title`, `description` |

### Common Patterns

- **`application`**: Always use the exact `name` field from `all_applications` — never guess
- **`filters`**: Format `"field:operator:value,field:operator:value"` — all filters must use the same operator
- **`page`**: Default 1, paginated responses include `has_next` in metadata
- **`focus`**: Varies by tool — see steering files for guidance on which to use when


## Quick Start Workflows

### 1. Discover and Profile an Application

```
1. all_applications() → pick application by name
2. stats(application="<app>") → size, technologies, element types
3. object_profiles(application="<app>") → object type distribution
4. architectural_graph(application="<app>", level="component", mode="nodes") → structural overview
```

### 2. Impact Analysis Before a Code Change

```
1. objects(application="<app>", filters="name:contains:<target>") → find object, get ID
2. object_details(application="<app>", filters="id:eq:<id>", focus="inward") → who calls it
3. object_details(application="<app>", filters="id:eq:<id>", focus="outward") → what it calls
4. transactions_using_object(application="<app>", filters="id:eq:<id>") → affected transactions
```

### 3. Investigate Quality Issues

```
1. quality_insights(application="<app>", nature="structural-flaws") → overview of issues
2. quality_insight_violations(application="<app>", nature="structural-flaws", id="<insight_id>") → impacted objects
3. quality_insight_violations(..., include_locations=True) → file/line details
```

### 4. Explore a Transaction

```
1. transactions(application="<app>", filters="name:contains:order") → find transaction
2. transaction_details(application="<app>", id="<txn_id>", focus="type_graph") → structural overview
3. transaction_details(application="<app>", id="<txn_id>", focus="complexity") → complex hotspots
```

## Steering File Index

| File | Load When |
|------|-----------|
| `steering/compatibility.md` | On activation — to check API surface version |
| `steering/impact-analysis.md` | User asks about change impact, dependencies, or regression testing |
| `steering/application-profiling.md` | User asks to profile, summarize, or understand an application |
| `steering/transaction-workflows.md` | User asks about transactions, API endpoints, or execution flows |
| `steering/quality-remediation.md` | User asks about quality, CVEs, security, ISO compliance |
| `steering/architecture-analysis.md` | User asks about architecture, layers, components, or structure |
| `steering/object-navigation.md` | User asks to find, search, or explore specific code objects |
| `steering/large-results.md` | Results are paginated or very large — need handling strategy |
| `steering/tagging-views.md` | User asks to tag objects, create views, or attach notes |

## License and support

- [License](https://github.com/CAST-Extend/cast-imaging-express-power/blob/main/LICENSE)
- [Support](https://help.castsoftware.com/hc/en-us)