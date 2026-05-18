---
name: "cast-imaging"
displayName: "CAST Imaging"
description: "Connect to a CAST Imaging MCP server to leverage structural intelligence about scanned codebases. Enables impact analysis, modernization assessment, quality hotspot investigation, and architecture governance using CAST Imaging's graph-based code knowledge."
keywords: ["cast", "imaging", "structural", "transformation", "impact analysis", "reverse engineering"]
author: "CAST Research Labs"
---

# CAST Imaging

## Overview

CAST Imaging analyzes application source code and builds a comprehensive structural graph of objects, relationships, transactions, and data flows. The CAST Imaging MCP server exposes this structural intelligence through a set of meta-tools, resources, and prompts that allow AI agents to query the graph, profile applications, assess impact, and guide software engineering decisions.

This power helps Kiro users connect to a CAST Imaging MCP server when working on a codebase that has been scanned with CAST Imaging. Typical use cases include:

- **Maintenance** — Understand dependencies before making changes, target regression tests
- **Evolution** — Profile application structure, identify coupling hotspots, plan refactoring
- **Migration** — Assess modernization readiness, identify blockers, plan transformation waves

The server operates through a "text2graph" function catalog — a library of pre-built graph queries that cover common SWE workflows. A fallback `run_cypher_query` tool is available for ad-hoc analysis when no existing function fits.

## Onboarding

### Prerequisites

1. **A CAST Imaging instance** with at least one scanned application
2. **The CAST Imaging MCP server** running and accessible (streamable HTTP endpoint)
3. **Network access** from your machine to the MCP server URL

### Installation

The CAST Imaging MCP server is a streamable HTTP server. You either need the URL of an existing running instance, or you can deploy one locally using Docker.

**Option A — Connect to an existing server:**

1. Ensure the CAST Imaging MCP server is running and accessible. Verify by checking that the endpoint responds (e.g., `http://localhost:8288/mcp/healthcheck`).
2. The power's `mcp.json` is configured automatically when you install this power. Update the URL placeholder with your actual server address.

**Option B — Deploy locally with Docker Compose:**

If no server is available and you have Docker (or Podman) installed:

1. Navigate to the power directory: `powers/cast-imaging/`
2. Copy the environment template: `cp .env.template .env`
3. Edit `.env` and set at minimum:
   - `NEO4J_URI` — bolt URI of your CAST Imaging Neo4j database
   - `NEO4J_PASSWORD` — Neo4j password
4. Start the server: `docker compose up -d`
5. Verify health: `curl http://localhost:8288/mcp/healthcheck`

See the **server-setup** steering file for detailed deployment guidance and troubleshooting.

### Configuration

The `talk-2-imaging` MCP server is registered automatically at the user level (`~/.kiro/settings/mcp.json`) when you install this power. No workspace-level configuration is needed.

If your CAST Imaging MCP server runs on a different host or port than the default (`http://localhost:8288/mcp`), update the URL in your user-level MCP config (`~/.kiro/settings/mcp.json`).

The `trust: true` flag is required because the server typically runs over HTTP (not HTTPS) on a local or internal network.

### Verification

After configuration, verify the connection by asking Kiro:

> "Using CAST Imaging MCP, call list_applications to see available applications."

You should see a list of applications that have been scanned in your CAST Imaging instance.

## Server Versions

This power supports two versions of the CAST Imaging MCP server through a single `talk-2-imaging` configuration:

| Version | Detection | Capabilities |
|---------|-----------|--------------|
| **Current (meta-tool)** | `run_text2graph_function` tool is present | Full 78+ function catalog, profiling, intersection analysis, Cypher fallback, dynamic views |
| **Legacy (direct tools)** | `run_text2graph_function` is NOT present | Subset of operations via individual MCP tools, different parameter/response shapes |

**Detection rule:** On activation, check if `run_text2graph_function` exists in the tool list. If yes → meta-tool mode. If no → legacy mode.

Both versions connect through the same `talk-2-imaging` server entry in `mcp.json` — only the URL differs based on which server the user is running. See the **invocation-guide** steering file for the full tool mapping and translation rules.

## Available Steering Files

- **invocation-guide** — Meta-tool vs legacy mode detection, complete tool mapping table, parameter translation rules, and graceful degradation guidance
- **server-setup** — Docker Compose deployment guide: .env configuration, container startup, healthcheck verification, and troubleshooting (Neo4j connectivity, port conflicts, host networking)
- **swe-playbook** — Complete SWE playbook: workflows for modernization, impact analysis, regression targeting, quality remediation, profiling, and portfolio governance
- **functions-reference** — Full catalog of all text2graph functions organized by category with descriptions and discovery workflow
- **schema-reference** — Graph schema reference: node labels, relationship types, properties, and Cypher patterns
- **prompt-workflows** — Ready-to-use MCP prompt templates for impact analysis, migration assessment, quality investigation, security deep dive, and reporting
- **reporting** — How to use download_url for report generation, data export, and the preview_limit/HARD_LIMIT system
- **large-scope** — Strategies for analyzing large transactions/data graphs/services without edge explosion (reduce mode, progressive drill-down)
- **coupling-topology** — Coupling topology analysis: dead code detection, tier separation, intersection profiles, and refactoring wave planning
- **id-strategy** — When to use element_id vs AipId vs Name for identifying objects, with chaining patterns and function parameter reference

## MCP Server: talk-2-imaging

### Tools

| Tool | Purpose |
|------|---------|
| `get_text2graph_function_syntax` | Meta-tool: get full syntax and parameters for a specific CAST Imaging text2graph function |
| `run_text2graph_function` | Meta-tool: execute a text2graph function with provided arguments |
| `trigger_file_cache_sweep` | Run the file cache sweep and return deletion count |
| `get_file_cache_stats` | Return statistics about the current file cache state |
| `get_activity_log` | Browse the activity log of all run_text2graph_function calls (paginated) |

### Resources

| Resource | Purpose |
|----------|---------|
| `functions_catalog` | Full catalog: purpose, parameters, and sample questions for each function |
| `functions_summary` | Quick orientation — all function names organized by category |
| `schema_catalog` | Full schema details: properties, relationships, sample Cypher |
| `schema_summary` | Quick lookup of available node labels and relationship types |
| `tools_schema` | Parameter reference and aliases for the MCP meta-tools |
| `adhoc_summary` | Check if a similar ad-hoc query has already been run |
| `swe_playbook` | Practical SWE playbook for using CAST Imaging MCP |
| `swe_prompts` | Ready-to-use prompt templates for common workflows |
| `swe_reporting` | Reporting guidance and output contracts |
| `swe_large_scope` | Guidance for analyzing large transactions, data graphs, or services |
| `swe_coupling_topology` | Coupling topology analysis patterns and interpretation |
| `id_strategy` | Strategy for identifying and referencing objects |

### Resource Templates

| Template | Purpose |
|----------|---------|
| `schema_label` | Details for a specific schema label |
| `schema_relationship_type` | Details for a specific relationship type |
| `function_detail` | Full detail for a specific text2graph function |

### Prompts

| Prompt | Purpose |
|--------|---------|
| `code_impact_analysis` | Pre-change impact workflow aligned to the SWE playbook |
| `database_migration_assessment` | Database migration impact assessment |
| `quality_hotspot_investigation` | Quality hotspot investigation aligned to SWE remediation |
| `security_vulnerability_deep_dive` | Security vulnerability deep dive |
| `architecture_compliance_check` | Architecture compliance check |
| `large_scope_analysis` | Guided workflow for analyzing large transactions/data graphs/services |
| `generate_transaction_portfolio_report` | Full transaction portfolio report from download_url datasets |
| `generate_download_url_report` | Generic report generation from download_url datasets |

## Quick Start Workflow

### 1. Discover Applications

```json
{"function_name": "list_applications", "arguments": {"limit": 500, "skip": 0}}
```

Select the target application name exactly as returned.

### 2. Read Resources for Orientation

Before exploring an unfamiliar application, read these resources:

1. `functions_summary` — see all function names by category
2. `schema_summary` — available node labels and relationship types
3. `adhoc_summary` — check if a similar query has already been run

### 3. Profile the Application

```json
{"function_name": "object_profile", "arguments": {"application": "<app>", "profile_type": "object_type"}}
```

This gives you the technology mix and object type distribution.

### 4. Drill Down

Use the appropriate playbook workflow (impact analysis, modernization, quality hotspots, etc.) based on your task.

## Core Function Families

| Category | Functions |
|----------|-----------|
| **Discovery** | `list_applications`, `get_architecture_model`, `list_projects`, `list_services` |
| **Code-object analysis** | `find_objects`, `object_contexts`, `list_object_relations`, `list_object_properties` |
| **Application profiling** | `object_profile` (centrality, coupling, complexity, object type distribution) |
| **Coupling topology** | `object_intersection_profile`, `transaction_intersection_profile`, `data_graph_intersection_profile` |
| **Runtime flow analysis** | `list_transactions`, `list_data_graphs`, `transaction_composition`, `data_graph_composition`, `transaction_flows`, `data_graph_flows` |
| **Transaction/data-graph profiling** | `transaction_profile`, `data_graph_profile` |
| **Quality/risk analysis** | `list_insights`, `insight_occurrences` |
| **Ad-hoc query store** | `list_adhoc_queries`, `analyze_adhoc_queries`, `export_adhoc_queries`, `cleanup_adhoc_queries` |
| **Advanced custom analysis** | `run_cypher_query` (last resort) |

## Best Practices

- Always use exact application names from `list_applications`
- Read `functions_summary` and `schema_summary` before writing custom Cypher
- Read `adhoc_summary` before calling `run_cypher_query` — a similar query may already exist
- Prefer `*_profile` functions to get statistical shape before drilling to individual objects
- Prefer dedicated functions before `run_cypher_query`; always fill rationale fields when falling back
- For large results, paginate with `limit` / `skip` and use `download_url` for full data
- Keep both architecture context (transactions, data graphs) and object-level context — either alone is incomplete
- For any code change, always produce both: a dependency impact list and a transaction/data-graph test list

## Troubleshooting

### MCP Server Not Installed

**Problem:** No CAST Imaging MCP server is available to connect to
**Solutions:**
1. Deploy locally using Docker Compose (see Installation Option B above)
2. Read the **server-setup** steering file for step-by-step guidance
3. Requires: Docker/Podman installed + a CAST Imaging Neo4j database accessible via bolt

### MCP Server Connection Issues

**Problem:** Server won't connect or times out
**Solutions:**
1. Verify the server is running and the URL is correct
2. Check that `trust: true` is set in the MCP config (required for HTTP endpoints)
3. Ensure network access from your machine to the server
4. Restart Kiro and check the MCP Server view for connection status

### No Applications Found

**Problem:** `list_applications` returns empty results
**Solutions:**
1. Verify that applications have been scanned in your CAST Imaging instance
2. Check that the MCP server is connected to the correct CAST Imaging database
3. Contact your CAST Imaging administrator

### Large Result Handling

**Problem:** Queries return truncated or very large results
**Solutions:**
1. Use `preview_limit` parameter to control inline response size
2. For full datasets, use `metadata.download_url` from the response
3. Paginate with `limit` / `skip` parameters
4. The server auto-truncates to `PREVIEW_LIMIT` (default 50 rows) when requested limit exceeds `PREVIEW_TRIGGER_THRESHOLD` (default 500)

## MCP Config Placeholders

- **`YOUR_CAST_IMAGING_MCP_URL`**: The URL of your running CAST Imaging MCP server.
  - **How to get it:** Your CAST Imaging administrator provides the MCP server endpoint. Typical format: `http://<host>:<port>/mcp` (e.g., `http://localhost:8288/mcp` for local instances, or `http://imaging-server.internal:8288/mcp` for shared instances).
  - **Default:** `http://localhost:8288/mcp` — update in your user-level config if different.

---

**MCP Server:** talk-2-imaging (streamable HTTP)
