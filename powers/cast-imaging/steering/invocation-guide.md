# Invocation Guide — Meta-Tool vs Legacy Mode

This steering file helps the agent determine which invocation pattern to use based on the connected CAST Imaging MCP server version, and provides the mapping between both modes.

## Detection Rule

**On power activation, inspect the available tools on the `talk-2-imaging` server:**

- If `run_text2graph_function` is present → **Meta-tool mode** (current server)
- If `run_text2graph_function` is NOT present → **Legacy mode** (older server)

This detection happens once per session. Do not re-check mid-conversation.

---

## Meta-Tool Mode (Current Server)

All operations go through two meta-tools:

| Tool | Purpose |
|------|---------|
| `run_text2graph_function` | Execute any function from the catalog |
| `get_text2graph_function_syntax` | Get parameter details for a function |

**Invocation pattern:**
```json
{
  "function_name": "list_applications",
  "arguments": {"limit": 500, "skip": 0}
}
```

**Discovery:** Call `run_text2graph_function` with `function_name="list_functions"` to see all 78+ available functions.

**Response shape:** Flat JSON array with `metadata` block containing `total_items`, `returned`, `skip`, `limit`, `has_more`, and `download_url`.

---

## Legacy Mode (Older Server)

Operations use individual MCP tools exposed directly. The tool names follow a `mcp_talk_2_imaging_*` naming pattern in Kiro's tool registry.

**Invocation pattern:** Call the tool directly with its parameters.

**Response shape:** JSON with pagination via `current_page`, `total_pages`, `items_per_page`, `total_items`, `has_next`, `has_previous`. Field names and structures differ from meta-tool responses.

---

## Tool Mapping

The legacy server exposes a subset of what the meta-tool server provides. Not all meta-tool functions have a legacy equivalent, and the legacy tools may have different parameter names and response shapes.

### Application Discovery

| Meta-tool function | Legacy tool | Notes |
|-------------------|-------------|-------|
| `list_applications` | `all_applications` | Legacy returns `delivery.dateTime` instead of `imported_at`; no `technology_stack` |
| — | `my_applications` | Legacy-only: personal ownership scope (no meta-tool equivalent) |

### Transactions

| Meta-tool function | Legacy tool | Notes |
|-------------------|-------------|-------|
| `list_transactions` | `transactions` | Legacy requires `application` param; uses `name:contains:` filter syntax |
| — | `applications_transactions` | Legacy-only: cross-application transaction search |
| — | `transaction_profiles` | Legacy-only: profile listing |
| `transaction_composition` | `transaction_details` (focus=nodes) | Different structure; legacy uses `id` not `element_id` |
| `transaction_flows` | `transaction_details` (focus=links/graph) | Legacy combines composition and flows in one tool |
| — | `transactions_using_object` | Legacy-only: reverse lookup by object |

### Data Graphs

| Meta-tool function | Legacy tool | Notes |
|-------------------|-------------|-------|
| `list_data_graphs` | `data_graphs` | Legacy requires `application` param |
| — | `applications_data_graphs` | Legacy-only: cross-application data graph search |
| — | `data_graph_profiles` | Legacy-only: profile listing |
| `data_graph_composition` | `data_graph_details` (focus=nodes) | Different structure |
| `data_graph_flows` | `data_graph_details` (focus=links/graph) | Legacy combines in one tool |
| — | `data_graphs_involving_object` | Legacy-only: reverse lookup by object |

### Code Objects

| Meta-tool function | Legacy tool | Notes |
|-------------------|-------------|-------|
| `find_objects` | `objects` | Legacy uses `filters` string format: `"name:contains:X,type:contains:Y"` |
| `object_contexts` | `object_details` (focus=intra/inward/outward) | Legacy splits by focus parameter |
| `list_object_relations` | `object_details` (focus=intra) | Partial overlap |
| — | `object_profiles` | Legacy-only: object profile listing |
| — | `objects_relationships` | Legacy-only: multi-object relationship graph |

### Quality & Insights

| Meta-tool function | Legacy tool | Notes |
|-------------------|-------------|-------|
| `list_insights` | `quality_insights` | Legacy uses `nature` param (cloud-detection-patterns, cve, structural-flaws, iso-5055, green-detection-patterns) |
| `insight_occurrences` | `quality_insight_violations` | Legacy uses `id` + `include_locations` for drill-down |
| — | `applications_quality_insights` | Legacy-only: cross-application quality overview |
| — | `application_iso_5055_explorer` | Legacy-only: ISO 5055 characteristic/weakness explorer |

### Architecture

| Meta-tool function | Legacy tool | Notes |
|-------------------|-------------|-------|
| `get_architecture_model` | `architectural_graph` | Legacy uses `level` param (layer/component/sub-component/technology-category/element-type) |
| — | `architectural_graph_focus` | Legacy-only: area-focused architecture view |

### Navigation & Paths

| Meta-tool function | Legacy tool | Notes |
|-------------------|-------------|-------|
| `find_shortest_path` | `pathfinder_hierarchy_details` (focus=pathfinder) | Legacy uses `source`/`target` IDs with `hops` and `call_type` |
| — | `pathfinder_hierarchy_details` (focus=hierarchy) | Legacy-only: hierarchical expansion from one object |

### Source Files

| Meta-tool function | Legacy tool | Notes |
|-------------------|-------------|-------|
| `get_object_source` | `source_file_details` (nature=inventory) | Different approach: meta-tool uses Bookmarks; legacy uses file path |
| — | `source_files` | Legacy-only: find files by path |
| — | `source_file_details` | Legacy-only: file-centric dependency analysis |

### Packages

| Meta-tool function | Legacy tool | Notes |
|-------------------|-------------|-------|
| `list_packages` | `packages` | Similar but different response shape |
| `package_interactions` | `package_interactions` | Similar |

### Views

| Meta-tool function | Legacy tool | Notes |
|-------------------|-------------|-------|
| `list_static_views` | `views` | Legacy returns different metadata fields |
| `static_view_details` | `view_details` | Different structure |
| `manage_static_view` | `manage_view` | Legacy uses `operation` + `object_ids` |
| `list_dynamic_views` | — | Meta-tool only |
| `dynamic_view_details` | — | Meta-tool only |
| `manage_dynamic_view` | — | Meta-tool only |

### Stats & Misc

| Meta-tool function | Legacy tool | Notes |
|-------------------|-------------|-------|
| — | `stats` | Legacy-only: basic application stats |
| — | `applications_dependencies` | Legacy-only: inter-application dependencies |
| — | `application_database_explorer` | Legacy-only: table/column exploration |

### Documents & Tags

| Meta-tool function | Legacy tool | Notes |
|-------------------|-------------|-------|
| `set_document` | `add_object_document` / `add_view_document` | Legacy splits by target type |
| `list_tags` | — | Meta-tool only (legacy has no tag listing) |
| `tag_using_cypher_query` | `manage_object_tags` / `bulk_manage_object_tags` | Very different approach: meta-tool uses Cypher selection; legacy uses explicit IDs or server-side selectors |

---

## Meta-Tool Only Functions (No Legacy Equivalent)

These capabilities are only available on the current server:

- **Profiling:** `object_profile`, `transaction_profile`, `data_graph_profile`
- **Coupling topology:** `object_intersection_profile`, `transaction_intersection_profile`, `data_graph_intersection_profile`
- **Graph flows:** `find_same_technology_callers`, `find_same_technology_callees`, `service_flows`, `project_flows`
- **Custom querying:** `run_cypher_query`, `list_adhoc_queries`, `analyze_adhoc_queries`, `export_adhoc_queries`
- **Schema exploration:** `schema_overview`, `describe_label`, `describe_relationship_type`, `schema_catalog`, `schema_catalog_lookup`
- **Dynamic views:** `list_dynamic_views`, `dynamic_view_details`, `manage_dynamic_view`
- **Taxonomy:** `list_concepts`, `list_languages`, `list_technologies`
- **Conditional flows:** `list_condition_blocks`, `condition_block_context`, `decision_structure`, `conditional_flow`
- **Advisors:** `list_advisors`, `advisor_rules`, `advisor_occurrences`
- **Data model:** `data_model`
- **Summaries:** `list_summaries`, `list_documents`, `delete_document`
- **Services/Projects:** `list_services`, `service_composition`, `list_projects`, `project_composition`

When in legacy mode and a workflow requires one of these functions, inform the user that the capability is not available on their server version and suggest upgrading.

---

## Legacy-Only Tools (No Meta-Tool Equivalent)

These are available only on the older server:

- `my_applications` — personal ownership scope
- `applications_transactions` / `applications_data_graphs` — cross-application search
- `applications_dependencies` — inter-application dependency map
- `applications_quality_insights` — cross-application quality overview
- `application_database_explorer` — table/column exploration
- `application_iso_5055_explorer` — ISO 5055 drill-down
- `stats` — basic application statistics
- `pathfinder_hierarchy_details` (hierarchy mode) — hierarchical expansion
- `architectural_graph_focus` — area-focused architecture
- `source_files` / `source_file_details` — file-centric analysis
- `objects_relationships` — multi-object relationship graph
- `transaction_profiles` / `data_graph_profiles` / `object_profiles` — profile listings

---

## Parameter Translation Notes

### Filter syntax differences

**Meta-tool:** Named parameters with typed values
```json
{"application": "shopizer", "name_filter": "Order", "type_filter": "Java Method"}
```

**Legacy:** Query string format in a `filters` parameter
```
"name:contains:Order,type:contains:method"
```

### ID references

**Meta-tool:** Uses `element_id` (Neo4j internal ID) or `aip_id` (CAST AIP ID)
**Legacy:** Uses numeric `id` (AIP ID as string)

### Pagination

**Meta-tool:** `limit` + `skip` (offset-based), `has_more` boolean
**Legacy:** `page` (page-based), `total_pages` + `has_next`/`has_previous`

---

## Agent Behavior Rules

1. **Detect once:** Check for `run_text2graph_function` on activation. Cache the mode for the session.
2. **Never mix:** Do not attempt meta-tool invocation in legacy mode or vice versa.
3. **Degrade gracefully:** If a workflow requires a meta-tool-only function in legacy mode, explain the limitation and offer the closest available alternative.
4. **Translate IDs:** When chaining calls in legacy mode, remember that object IDs are AIP IDs (numeric strings), not Neo4j element IDs.
5. **Paginate correctly:** Use `page=N` in legacy mode, `skip=N*limit` in meta-tool mode.
