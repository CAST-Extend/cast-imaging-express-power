---
inclusion: manual
---

# CAST Imaging — Functions Reference

Complete catalog of all text2graph functions organized by category. Use this to discover what's available before writing custom Cypher.

> **MCP Resource equivalents:** `text2graph://functions/summary`, `text2graph://functions/catalog`

---

## How to Use Functions

1. Find the function you need in the catalog below
2. Call `get_text2graph_function_syntax` with the function name to get full parameter details
3. Call `run_text2graph_function` with `function_name` and `arguments` to execute

---

## Function Catalog by Category

### Meta (Discovery)

| Function | Purpose |
|----------|---------|
| `list_functions` | List all available text2graph functions with descriptions and categories |
| `list_prompts` | List all available MCP prompts with parameters and use cases |
| `list_resources` | List all available MCP resources with URIs and descriptions |

---

### Application Portfolio

| Function | Purpose |
|----------|---------|
| `list_applications` | List applications with status, technology stack, object/link counts. Start here. |

---

### Architecture

| Function | Purpose |
|----------|---------|
| `get_architecture_model` | Return the 5-level architecture hierarchy (Level1→Level5) for an application |

---

### Projects & Services

| Function | Purpose |
|----------|---------|
| `list_projects` | List source code projects (Maven, Visual Studio, etc.) with optional filters |
| `list_services` | List runtime services (microservices, deployable modules) with optional filters |
| `list_modules` | List modules with optional filters |
| `project_composition` | List code objects belonging to a specific project |
| `service_composition` | List code objects belonging to a specific service |
| `module_composition` | List code objects belonging to a specific module |

---

### Code Objects

| Function | Purpose |
|----------|---------|
| `find_objects` | Search Object, SubObject, and TableInfo nodes with name/type/property filters |
| `object_contexts` | Return membership contexts (transactions, data graphs), callers, callees, and table usage for an object |
| `list_object_relations` | List relationship types for a specific object or across an application |
| `list_object_properties` | List metric/property values for an object, or catalogue all metrics in an application |
| `list_concepts` | List semantic concept archetypes (~55 cross-language types) with per-app object counts |
| `list_languages` | List programming languages (~60) with per-app object counts |
| `list_technologies` | List technologies and frameworks (~250) with per-app object counts |

---

### Transactions

| Function | Purpose |
|----------|---------|
| `list_transactions` | List transactions with filters by application, name, type, technology, tags |
| `transaction_composition` | List code objects in a transaction with entry/exit point flags |

---

### Data Flows

| Function | Purpose |
|----------|---------|
| `list_data_graphs` | List data graphs with filters by application, name, type, technology, tags |
| `data_graph_composition` | List code objects in a data graph with entry/exit point flags |
| `data_model` | Return FK graph and optional column schema for a SQL table |

---

### Graph Flows

| Function | Purpose |
|----------|---------|
| `transaction_flows` | Return directed links or call graph between objects in a transaction scope |
| `data_graph_flows` | Return directed links or call graph between objects in a data graph scope |
| `service_flows` | Return directed links or call graph between objects in a service scope |
| `project_flows` | Return directed links or call graph between objects in a project scope |
| `module_flows` | Return directed links or call graph between objects in a module scope |
| `find_same_technology_callers` | Find upstream callers sharing the same technology (nested call tree) |
| `find_same_technology_callees` | Find downstream callees sharing the same technology (nested call tree) |

---

### Power Analysis (Profiling & Coupling Topology)

| Function | Purpose |
|----------|---------|
| `object_profile` | Distribution profile of all objects in an application by centrality, coupling, property, or object type |
| `transaction_profile` | Distribution profile of objects within a single transaction |
| `data_graph_profile` | Distribution profile of objects within a single data graph |
| `object_intersection_profile` | 2D distribution of objects by transaction × data graph membership count |
| `transaction_intersection_profile` | Data-graph intersection sharing matrix for a transaction |
| `data_graph_intersection_profile` | Transaction intersection sharing matrix for a data graph |

---

### Structural Quality

| Function | Purpose |
|----------|---------|
| `list_insights` | List insight rules with violation counts and CWE mappings, scoped to an application |
| `insight_occurrences` | List code objects violating specific insight rules with per-violation details |

---

### Quality & Security (Advisors)

| Function | Purpose |
|----------|---------|
| `list_advisors` | List advisors active for one or more applications |
| `advisor_rules` | List rules under a specific advisor that have violations |
| `advisor_occurrences` | List code objects violating rules under a specific advisor |

---

### Software Composition

| Function | Purpose |
|----------|---------|
| `list_tags` | List user-defined tags with per-object-type breakdowns |
| `tag_using_cypher_query` | Apply tags to objects selected by a Cypher query |
| `untag_using_cypher_query` | Remove tags from objects selected by a Cypher query |
| `list_packages` | List third-party packages/libraries with per-object-type breakdowns |
| `package_interactions` | List code elements interacting with a targeted package |
| `list_documents` | List Document post-its attached to objects and graph nodes |
| `list_summaries` | List LLM-generated Summary nodes for graph elements |
| `set_document` | Create or update a Document post-it for an object or graph node |
| `delete_document` | Delete a Document post-it by its ID |

---

### Code Navigation

| Function | Purpose |
|----------|---------|
| `get_object_source` | Fetch source code snippets for an object via the CAST Imaging files API |

---

### Conditional Flows (COBOL)

| Function | Purpose |
|----------|---------|
| `list_condition_blocks` | List synthetic COBOL condition blocks with scope and type filters |
| `condition_block_context` | Return structural and control-flow context of one condition block |
| `decision_structure` | Reconstruct a normalized COBOL decision structure |
| `conditional_flow` | Return branch-aware reduced control flow between real code objects and condition blocks |

---

### Custom Querying

| Function | Purpose |
|----------|---------|
| `schema_catalog_lookup` | Look up documented node labels and relationship types by exact name |
| `run_cypher_query` | Execute a read-only ad-hoc Cypher query (LAST RESORT — check existing functions first) |
| `list_adhoc_queries` | List saved ad-hoc Cypher queries with optional filters |
| `export_adhoc_queries` | Export saved ad-hoc queries to JSON |
| `analyze_adhoc_queries` | Group saved queries by recurring gap to surface function catalog candidates |
| `cleanup_adhoc_queries` | Delete ad-hoc query records by filter |
| `get_adhoc_summary` | Return a live summary of the ad-hoc query store |

---

### Views

| Function | Purpose |
|----------|---------|
| `list_dynamic_views` | List dynamic (custom aggregation) views for an application |
| `dynamic_view_details` | Get the graph of a dynamic view or list objects inside a node |
| `manage_dynamic_view` | Create, delete, rename, publish/unpublish dynamic views and manage nodes |
| `list_static_views` | List static saved views for an application |
| `static_view_details` | Get detailed information about a specific static saved view |
| `manage_static_view` | Create or delete a static saved view, optionally selecting objects via Cypher |

---

## Quick Discovery Workflow

```
1. Call run_text2graph_function("list_functions", {"verbose": true, "show_sample_questions": true})
   → Full catalog with sample questions per function

2. Call get_text2graph_function_syntax(["function_name_1", "function_name_2"])
   → Full parameter details for specific functions

3. Call run_text2graph_function("function_name", {"param": "value"})
   → Execute the function
```

---

## Sample Questions → Function Mapping

| Question | Function |
|----------|----------|
| "What applications are available?" | `list_applications` |
| "What objects exist in this app?" | `find_objects` |
| "Who calls this class?" | `object_contexts` |
| "What transactions exist?" | `list_transactions` |
| "What's in this transaction?" | `transaction_composition` |
| "What quality issues exist?" | `list_insights` |
| "Show me the architecture" | `get_architecture_model` |
| "What data flows exist?" | `list_data_graphs` |
| "Profile this application" | `object_profile` |
| "What technologies are used?" | `list_technologies` |
