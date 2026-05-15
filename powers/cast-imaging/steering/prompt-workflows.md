---
inclusion: manual
---

# CAST Imaging — Prompt Workflows

Ready-to-use MCP prompt templates for common software engineering workflows. Each prompt is a guided, multi-step analysis that combines multiple function calls into a coherent investigation.

> **MCP Resource equivalent:** `text2graph://SWE/prompts`

---

## How Prompts Work

MCP prompts are first-class capabilities distinct from text2graph functions. They provide structured, multi-step workflows that an agent follows to produce comprehensive analysis. Each prompt defines:

- **Parameters** — inputs the user provides
- **Workflow steps** — the sequence of function calls and analysis
- **Deliverables** — what the output should contain

---

## Available Prompts

### 1. Code Impact Analysis

**Name:** `code_impact_analysis`

**Use case:** Pre-change impact scoping, regression testing planning, blast radius assessment

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `object_name` | str | ✅ | Name of the code object (function, class, method, etc.) |
| `application` | str | ✅ | Application name |
| `change_type` | str | ❌ | Type of change: `modification`, `deletion`, `refactor`, `migration` (default: `modification`) |

**Workflow:**
1. `find_objects` — locate the target object
2. `object_contexts` — get transactions, data graphs, callers, callees
3. `list_object_relations` — map all relationship types
4. `transaction_composition` — for each impacted transaction
5. `data_graph_composition` — for each impacted data graph

**Deliverable:** Dependency map, impacted transactions/data paths, change risk score, regression checklist

**Example invocation:**
> "Using the code_impact_analysis prompt, analyze the impact of modifying `COSGN00C` in `card_demo`."

---

### 2. Database Migration Assessment

**Name:** `database_migration_assessment`

**Use case:** Database refactoring, consolidation planning, platform migration assessment

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `table_name` | str | ✅ | Table or entity name being migrated |
| `application` | str | ✅ | Application name |
| `migration_type` | str | ❌ | Type: `schema_change`, `platform_migration`, `consolidation` (default: `schema_change`) |

**Workflow:**
1. `find_objects` — locate the table object
2. `object_contexts` — find all code that accesses the table
3. `data_graph_composition` — trace data flows through the table
4. `data_model` — get FK relationships and column schema
5. `list_object_relations` — map REFER and RELY_ON dependencies

**Deliverable:** Dependent code inventory, data flow impact, rollout strategy, testing requirements

**Example invocation:**
> "Using the database_migration_assessment prompt, assess migrating the `ACCOUNT` table in `card_demo` with migration_type `platform_migration`."

---

### 3. Quality Hotspot Investigation

**Name:** `quality_hotspot_investigation`

**Use case:** Quality improvement, remediation prioritization, compliance gatekeeping

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `component_path` | str | ✅ | Component path or module name |
| `application` | str | ✅ | Application name |
| `severity_threshold` | str | ❌ | Minimum severity: `critical`, `high`, `medium`, `low` (default: `high`) |

**Workflow:**
1. `list_insights` — get violations ordered by count
2. `insight_occurrences` — drill into top rules
3. `object_contexts` — for top violating objects
4. `object_profile(centrality)` — assess blast radius
5. `transaction_composition` — identify impacted transactions

**Deliverable:** Prioritized remediation backlog with blast radius, rule→object→transaction traceability

**Example invocation:**
> "Using the quality_hotspot_investigation prompt, investigate quality hotspots in `shopizer115` with severity_threshold `critical`."

---

### 4. Security Vulnerability Deep Dive

**Name:** `security_vulnerability_deep_dive`

**Use case:** Security incident response, vulnerability remediation, compliance verification

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `vulnerability_type` | str | ✅ | Type: `injection`, `authentication`, `cryptography`, `data_exposure` |
| `application` | str | ✅ | Application name |
| `data_classification` | str | ❌ | Level: `public`, `internal`, `sensitive`, `confidential` (default: `sensitive`) |

**Workflow:**
1. `list_insights` with security-related insight types
2. `insight_occurrences` — find violating objects
3. `object_contexts` — trace exposure paths
4. `data_graph_flows` — follow sensitive data movement
5. `transaction_flows` — identify attack surface

**Deliverable:** Vulnerability inventory, exposure paths, sensitive data flows, remediation priorities

**Example invocation:**
> "Using the security_vulnerability_deep_dive prompt, analyze `injection` vulnerabilities in `shopizer115`."

---

### 5. Architecture Compliance Check

**Name:** `architecture_compliance_check`

**Use case:** Architectural governance, anti-pattern detection, dependency constraint verification

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `component_name` | str | ✅ | Component or service name |
| `architecture_pattern` | str | ✅ | Expected pattern: `layered`, `microservices`, `event_driven` |
| `application` | str | ❌ | Application scope (optional) |

**Workflow:**
1. `get_architecture_model` — get the declared architecture
2. `list_services` / `list_projects` — identify components
3. `object_intersection_profile` — detect coupling violations
4. `transaction_flows` — verify layer boundaries
5. `list_object_relations` — check for forbidden dependencies

**Deliverable:** Compliance report, anti-pattern inventory, layering violations, remediation recommendations

**Example invocation:**
> "Using the architecture_compliance_check prompt, check `shopizer115` against the `layered` architecture pattern."

---

### 6. Large Scope Analysis

**Name:** `large_scope_analysis`

**Use case:** Navigating large-scope elements without edge explosion; call graph analysis on filtered subsets

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `scope_name` | str | ✅ | Name of the transaction, data graph, or service |
| `application` | str | ✅ | Application name |
| `scope_type` | str | ❌ | `transaction`, `data_graph`, or `service` (default: `transaction`) |
| `analysis_goal` | str | ❌ | `complexity`, `hubs`, `quality`, or `security` (default: `complexity`) |

**Workflow:**
1. Locate the scope element
2. `*_composition` — get object inventory
3. `*_profile(object_type)` — understand technology mix
4. `*_profile(coupling)` — find hub objects
5. `*_flows(mode="reduce")` — get manageable call graph
6. Drill into specific sub-paths based on analysis_goal

**Deliverable:** Scope overview, hub identification, filtered call graph, goal-specific findings

**Example invocation:**
> "Using the large_scope_analysis prompt, analyze the largest transaction in `shopizer115` with analysis_goal `hubs`."

---

### 7. Generate Transaction Portfolio Report

**Name:** `generate_transaction_portfolio_report`

**Use case:** Download_url-first portfolio reporting for complete, non-truncated transaction analytics

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `output_format` | str | ❌ | `html`, `csv`, or `markdown` (default: `html`) |
| `top_n_technologies` | int | ❌ | Number of top technology groups (default: 25) |
| `transaction_limit` | int | ❌ | Max transactions for detailed section (default: 500) |

**Workflow:**
1. `list_transactions` with high limit → use `download_url` for full dataset
2. Aggregate by technology, type, size
3. Generate formatted report from the complete dataset

**Deliverable:** Full transaction portfolio report with technology breakdown, size distribution, and individual transaction details

**Example invocation:**
> "Using the generate_transaction_portfolio_report prompt, create an HTML report for `shopizer115`."

---

### 8. Generate Generic Report via download_url

**Name:** `generate_download_url_report`

**Use case:** MCP-first, renderer-second reporting for arbitrary goals with function selection

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `reporting_goal` | str | ✅ | What the report should answer (e.g., "quality hotspots", "cloud readiness blockers") |
| `output_format` | str | ❌ | `html`, `csv`, or `markdown` (default: `markdown`) |
| `application` | str | ❌ | Application scope (empty = portfolio-wide) |
| `max_functions` | int | ❌ | Max MCP functions to select for data collection (default: 4) |

**Workflow:**
1. Select appropriate MCP functions based on reporting_goal
2. Execute each function with high limits
3. Retrieve full datasets via `download_url`
4. Aggregate and format into the requested output

**Deliverable:** Custom report answering the specified goal, built from complete MCP datasets

**Example invocation:**
> "Using the generate_download_url_report prompt, create a markdown report on cloud readiness blockers for `shopizer115`."
