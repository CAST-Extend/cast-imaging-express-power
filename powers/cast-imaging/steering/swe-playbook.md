# SWE Playbook for CAST Imaging MCP

A practical guide for using the CAST Imaging MCP server in software engineering workflows.

**Optimized for:**
- Modernization planning
- Impact analysis before changes
- Regression test targeting after changes
- Quality and risk prioritization
- Portfolio governance

---

## 1. Quick Start

### 1.1 Always Start Here

```json
{"function_name": "list_applications", "arguments": {"limit": 500, "skip": 0}}
```

Select the target application name exactly as returned (e.g. `shopizer_back_end`).

### 1.2 Discover Available Functions and Schema Before You Start

Read these MCP resources before exploring an unfamiliar application:

| Resource URI | When to read |
|---|---|
| `text2graph://functions/summary` | First orientation — see all function names by category |
| `text2graph://functions/catalog` | When you need purpose, parameters, sample questions for a function |
| `text2graph://schema/summary` | Quick lookup of available node labels and relationship types |
| `text2graph://schema/catalog` | Full schema details: properties, relationships, sample Cypher |
| `text2graph://adhoc/summary` | Check if a similar ad-hoc query has already been run before reaching for `run_cypher_query` |
| `text2graph://tools/schema` | Parameter reference and aliases for the 3 MCP meta-tools |

### 1.3 Core Function Families

**Discovery**
`list_applications`, `get_architecture_model`, `list_projects`, `list_services`

**Code-object analysis**
`find_objects`, `object_contexts`, `list_object_relations`, `list_object_properties`

**Application profiling** _(see §2.5)_
`object_profile` — application-scoped statistical profiles (centrality, coupling, complexity, object type distribution)

**Coupling topology** _(see §2.7)_
`object_intersection_profile`, `transaction_intersection_profile`, `data_graph_intersection_profile` — 2D sharing distribution, dead code detection, and transaction ↔ data graph coupling surface

**Runtime flow analysis**
`list_transactions`, `list_data_graphs`, `transaction_composition`, `data_graph_composition`, `transaction_flows`, `data_graph_flows`

**Transaction / data-graph profiling** _(see §2.5)_
`transaction_profile`, `data_graph_profile` — statistical breakdown for a single transaction or data graph

**Quality / risk analysis**
`list_insights`, `insight_occurrences`

**Ad-hoc query store**
`list_adhoc_queries`, `analyze_adhoc_queries`, `export_adhoc_queries`, `cleanup_adhoc_queries`

**Advanced custom analysis**
`run_cypher_query` — always a last resort; see §1.4

### 1.4 run_cypher_query Protocol

Only reach for `run_cypher_query` after:
1. Reading `text2graph://adhoc/summary` — a similar query may already exist
2. Reading `text2graph://schema/summary` (or `/catalog`) — confirm label and property names
3. Checking whether an existing function already covers the need

When you do call it, **always fill the rationale fields**:

```json
{
  "function_name": "run_cypher_query",
  "arguments": {
    "query": "...",
    "application": "<app>",
    "functions_considered": "<comma-separated functions you checked>",
    "gap": "<why no existing function covered this>",
    "query_intent": "<one-line description of what this achieves>"
  }
}
```

The record is saved to the ad-hoc store and appears immediately in `text2graph://adhoc/summary`. Use `analyze_adhoc_queries` periodically to surface recurring gaps worth promoting to dedicated functions.

### 1.5 Operating Pattern

1. Discover scope (application, transactions, data graphs, services)
2. Profile the scope statistically (`*_profile`)
3. Drill down to individual objects or transactions
4. Quantify risk / dependency
5. Produce explicit test/impact checklist

### 1.6 Large Result Controls (run_text2graph_function)

- `HARD_LIMIT` sets the maximum query limit server-side (default: `10000`).
- If `preview_limit` is omitted and requested `limit` is above `PREVIEW_TRIGGER_THRESHOLD` (default: `500`), inline `content` is auto-truncated to `PREVIEW_LIMIT` (default: `50`).
- Use top-level `preview_limit` on `run_text2graph_function` (not inside inner `arguments`) when you need a specific inline preview size.
- Always read full datasets from `metadata.download_url` for reporting or downstream processing.

---

## 2. Playbooks

### 2.1 Modernization Assessment

_Use when planning migrations: cloud/container readiness, framework upgrades, tech debt._

**Sequence**
1. `list_applications`
2. `get_architecture_model` with `application=<app>`
3. `list_services`, `list_projects` with `application=<app>`
4. `object_profile` with `profile_type="object_type"` → understand technology mix
5. `list_insights` with `insight_type="CloudReady"` / `"Container"` / `"Vulnerability"`
6. `insight_occurrences` for top 5–10 rules
7. `find_objects` / `object_contexts` for top offending objects

**Deliverable**
- Modernization blockers by category
- Technology / object type distribution (from `object_profile object_type`)
- Impacted services and projects
- Top objects to remediate first
- Wave plan: quick wins vs. deep refactors

---

### 2.2 Pre-Change Impact Analysis

_Use before editing a class, method, or module._

**Sequence — object-first**
1. `find_objects` (application, `name_filter`, optional `type_filter`)
2. `object_contexts` for each selected object
3. `list_object_relations` to inspect caller/callee relationship types
4. `transaction_composition` for transactions that include the object(s)
5. `data_graph_composition` for data graphs that include the object(s)

**Sequence — transaction-first**
1. `list_transactions` with `name_filter`
2. `transaction_composition`
3. `transaction_flows` (optional reduce mode)
4. Intersect with `list_data_graphs` / `data_graph_composition`

**Deliverable**
- Direct dependency map (callers / callees)
- Impacted transactions and data paths / tables
- Change risk score (low / medium / high)

---

### 2.3 Post-Change Regression Targeting

_Use after edits or PR creation._

**Sequence**
1. Re-run the pre-change impacted object / transaction set
2. `transaction_composition` on affected transactions
3. `data_graph_composition` on affected data graphs
4. `transaction_flows` on highest-risk transactions
5. `list_insights` / `insight_occurrences` on changed hotspots (optional quality gate)

**Deliverable — prioritized regression suite**

| Tier | Scope |
|---|---|
| Tier 1 | Entry/exit-touched transactions |
| Tier 2 | Neighboring transactions sharing high-centrality objects |
| Tier 3 | Non-functional checks (security / perf / cloud-readiness rules) |

---

### 2.4 Quality Hotspot Remediation

_Use to reduce structural and security risk._

**Sequence**
1. `list_insights` ordered by `violation_count_desc`
2. `insight_occurrences` for the top rule
3. For each top object: `object_contexts`, `list_object_properties`
4. `transaction_composition` / `data_graph_composition` on those objects
5. `object_profile` with `profile_type="centrality"` (transaction membership — objects shared across the most transactions have the highest blast radius) and `profile_type="coupling"` with `modifier="in"` (CALL fan-in — most-called objects) to quantify blast radius across the application
6. Re-rank by impact + centrality + number of impacted transactions

**Deliverable**
- Top 20 remediation backlog with blast radius
- Rule → object → transaction traceability

---

### 2.5 Application / Transaction / Data-Graph Profiling

_Use to get statistical structure of a scope before drilling down._

The `*_profile` family returns distribution profiles for a scope — use them to form hypotheses before spending time on individual-object queries.

> **Note on object counts:** `object_profile` counts `:Object` nodes in the Neo4j graph. This is typically much smaller than the `num_objects` figure in `list_applications`, which includes SubObjects, API-typed objects, and all other artifact types in CAST's analysis model. Both numbers are correct — they measure different things.

#### profile_type options (common to all three functions)

| profile_type | What it returns |
|---|---|
| `object_type` | Breakdown by object type: count, % of total, sample elements — start here |
| `overview` | All ObjectProperty names with min/max/sample values found in scope |
| `centrality` | Cross-scope sharing count (IS_IN_TRANSACTION / IS_IN_DATA_GRAPH) — objects shared across the most peer scopes have the highest blast radius when changed |
| `coupling` | CALL fan-in (`modifier="in"`), fan-out (`modifier="out"`), or both — **all counts are scoped to the objects within the targeted transaction / data graph / application** |
| `property` | Value distribution for a specific ObjectProperty (e.g. `WMC`, `LOC`) |

#### Scope-to-function mapping

| Scope | Function | Required argument |
|---|---|---|
| Whole application | `object_profile` | `application` |
| Single transaction | `transaction_profile` | `transaction_aip_id` + `application` |
| Single data graph | `data_graph_profile` | `data_graph_aip_id` + `application` |

#### Recommended profiling sequence

```
1. object_profile(application, profile_type="object_type")
   → understand technology mix, spot unexpected types

2. object_profile(application, profile_type="overview")
   → discover which ObjectProperties are populated (before querying by property)

3. object_profile(application, profile_type="centrality", type_filter="Java Class")
   → find classes shared across the most transactions (high blast-radius hotspots)
   Note: modifier is ignored for centrality

4. object_profile(application, profile_type="coupling", modifier="in", type_filter="Java Class")
   → CALL fan-in distribution for Java Classes (application-wide callers)

5. object_profile(application, profile_type="property", modifier="WMC", type_filter="Java Class")
   → complexity distribution for Java Classes
```

> **centrality vs coupling:** Use `centrality` to find objects that appear in many transactions/data graphs (cross-scope blast radius). Use `coupling modifier="in"` for CALL fan-in within the scope. When used on `object_profile` (application scope), coupling fan-in is application-wide. When used on `transaction_profile` or `data_graph_profile`, all coupling counts (fan-in, fan-out, both) are limited to CALL links between objects within that transaction/data graph.

> **Note on property names:** Cyclomatic Complexity exists at the Java **Method** level. At the Java **Class** level the equivalent metric is **WMC** (Weighted Method per Class). Always call `object_profile(profile_type="overview")` to confirm which properties are populated for a given object type before filtering by property.

---

### 2.6 Portfolio Governance

_Use for cross-application planning and architecture governance._

**Sequence**
1. `list_applications`
2. For each app: `get_architecture_model`, `list_insights`, `list_services`, `list_projects`
3. `object_profile` with `profile_type="object_type"` per app → technology fingerprint
4. `object_profile` with `profile_type="centrality"` per app → identify objects shared across the most transactions (highest change blast radius)
5. `analyze_adhoc_queries` → surface cross-app patterns that might warrant new functions

**Deliverable**
- Comparative heatmap by app (size, quality, modernization blockers, technology mix)
- Candidate app order for modernization waves

---

### 2.7 Coupling Topology Analysis

_Use to map how objects are shared across transactions and data graphs — dead code, tier separation, and coupling surface._

Read `text2graph://SWE/coupling_topology` for the full decision table, workflow, and interpretation patterns.

**Quick entry points:**

| Starting from | Call |
|---|---|
| No specific scope — want an application-wide map | `object_intersection_profile(application=<app>)` |
| Known transaction — want to see its data graph coupling | `transaction_intersection_profile(transaction_aip_id=<id>, application=<app>, mode="summary")` |
| Known data graph — want to see which transactions reach it | `data_graph_intersection_profile(data_graph_aip_id=<id>, application=<app>, mode="summary")` |

**Key signals from `object_intersection_profile`:**
- `(0, 0)` bucket (`exclude_isolated=False`) → dead code candidates
- `(t=1, dg=N)` → transaction entry points (e.g. Spring MVC operations) touching N data graphs
- `(t=N, dg=0)` high tail → cross-cutting infrastructure classes
- Objects at `(t=1, dg=1)` → singly owned, safe to refactor in isolation

---

## 3. Prompt Pack (Copy / Paste)

### 3.1 Modernization

> "Using CAST Imaging MCP, assess modernization readiness for `<app>`. Return: technology/object type distribution, top CloudReady/Container blockers, top violating objects, impacted services/projects, and a 3-wave remediation plan."

### 3.2 Pre-Change Impact

> "Using CAST Imaging MCP, analyze impact for changing `<object_or_method>` in `<app>`. Return callers/callees, impacted transactions, impacted data graphs/tables, and a regression checklist."

### 3.3 Transaction Deep Dive

> "Using CAST Imaging MCP, deep-dive transaction `<transaction_name>` in `<app>`. Return entry/exit points, object-type composition (transaction_profile object_type), top intersecting data graphs, neighboring transactions by shared objects, and major CWE-linked hotspots."

### 3.4 Quality-Driven Refactor

> "Using CAST Imaging MCP, identify the top 10 high-impact quality hotspots in `<app>` by violation count and dependency centrality. Propose remediation order and expected risk reduction."

### 3.5 Application Profiling

> "Using CAST Imaging MCP, profile application `<app>` with object_profile. Return object_type breakdown, centrality hotspots (Java Class, fan-in), and WMC complexity distribution. Identify the top 5 objects that combine high centrality and high complexity."

---

## 4. Call Templates

**List applications**
```json
{"function_name": "list_applications", "arguments": {"limit": 500, "skip": 0}}
```

**Application object-type breakdown**
```json
{"function_name": "object_profile", "arguments": {"application": "<app>", "profile_type": "object_type"}}
```

**Application centrality profile (transaction membership, Java Class)**
```json
{"function_name": "object_profile", "arguments": {"application": "<app>", "profile_type": "centrality", "type_filter": "Java Class", "bucket_size": 5}}
```

**Application CALL fan-in profile (most-called Java Classes)**
```json
{"function_name": "object_profile", "arguments": {"application": "<app>", "profile_type": "coupling", "modifier": "in", "type_filter": "Java Class", "bucket_size": 5}}
```

**Transaction object-type profile**
```json
{"function_name": "transaction_profile", "arguments": {"transaction_aip_id": "<id>", "application": "<app>", "profile_type": "object_type"}}
```

**List transactions**
```json
{"function_name": "list_transactions", "arguments": {"application": "<app>", "name_filter": "<filter>", "order_by": "count_desc", "limit": 20, "skip": 0}}
```

**Transaction composition**
```json
{"function_name": "transaction_composition", "arguments": {"transaction_aip_id": "<id>", "application": "<app>", "limit": 50, "skip": 0}}
```

**List insights (quality hotspots)**
```json
{"function_name": "list_insights", "arguments": {"application": "<app>", "order_by": "violation_count_desc", "limit": 25, "skip": 0}}
```

**Ad-hoc query with rationale (last resort)**
```json
{
  "function_name": "run_cypher_query",
  "arguments": {
    "query": "MATCH (o:Object:`<app>`) WHERE o.Type = 'Java Class' WITH o ORDER BY o.WMC DESC LIMIT 20 RETURN o.Name AS name, o.WMC AS wmc",
    "application": "<app>",
    "functions_considered": "object_profile, find_objects",
    "gap": "object_profile returns distribution buckets but not individually ranked objects with multiple property values",
    "query_intent": "rank Java Classes by WMC with companion metrics"
  }
}
```

---

## 5. Guardrails and Good Practices

- Always use exact application names from `list_applications`.
- Read `text2graph://functions/summary` (or `/catalog`) to discover available functions before writing custom Cypher.
- Read `text2graph://schema/summary` (or `/catalog`) to confirm label and property names before writing Cypher.
- Read `text2graph://adhoc/summary` before calling `run_cypher_query` — a similar query may already have been recorded.
- Prefer `*_profile` functions to get the statistical shape of a scope before drilling to individual objects.
- When using `object_profile(profile_type="property")`, always call `object_profile(profile_type="overview")` first to confirm which properties are populated for the target object type.
- Prefer dedicated functions before `run_cypher_query`; always fill rationale fields when you do fall back.
- For large results, paginate with `limit` / `skip`.
- For very large results, request up to `HARD_LIMIT` when needed and rely on `download_url` for full data retrieval.
- Use top-level `preview_limit` to control inline response size; if omitted, expect auto-preview on large limits.
- Keep both architecture context (transactions, data graphs) and object-level context; either one alone is incomplete.
- For any code change, always produce both: a **dependency impact list** and a **transaction / data-graph test list**.

---

## 6. Output Contract for SWE Tasks

For consistent engineering outputs, always return:

| Field | Content |
|---|---|
| **Scope** | App / object / transaction analyzed |
| **Profile** | Object-type distribution, key size and coupling metrics |
| **Evidence** | Key metrics and top entities |
| **Impact** | What can break and where |
| **Test plan** | Exact transaction / data-graph checks |
| **Next actions** | Prioritized implementation steps |
