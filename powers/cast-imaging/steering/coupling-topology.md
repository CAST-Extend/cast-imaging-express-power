---
inclusion: manual
---

# CAST Imaging — Coupling Topology Analysis

Patterns for mapping how objects are shared across transactions and data graphs. Covers dead code detection, tier separation, coupling surface analysis, and the intersection profile functions.

> **MCP Resource equivalent:** `text2graph://SWE/coupling_topology`

---

## What is Coupling Topology?

Coupling topology answers: **"How are objects shared across different execution scopes?"**

An object that belongs to 1 transaction and 0 data graphs is isolated — safe to refactor alone. An object that belongs to 15 transactions and 8 data graphs is a high-coupling hub — changing it has massive blast radius.

The intersection profile functions map this sharing distribution across your entire application.

---

## The Three Intersection Functions

| Function | Starting Point | What It Shows |
|----------|---------------|---------------|
| `object_intersection_profile` | Application-wide | 2D grid: (transaction count × data graph count) for every object |
| `transaction_intersection_profile` | Single transaction | How this transaction's objects are shared with data graphs |
| `data_graph_intersection_profile` | Single data graph | How this data graph's objects are shared with transactions |

---

## object_intersection_profile

**Purpose:** Application-wide coupling map — the "big picture" of how objects distribute across transactions and data graphs.

```json
{
  "function_name": "object_intersection_profile",
  "arguments": {
    "application": "my_app",
    "type_filter": "Java Class",
    "exclude_isolated": false
  }
}
```

### Reading the Results

The output is a 2D distribution where each bucket is `(transaction_count, data_graph_count)`:

| Bucket | Meaning | Signal |
|--------|---------|--------|
| `(0, 0)` | Object in no transaction, no data graph | **Dead code candidate** |
| `(1, 0)` | In exactly 1 transaction, no data graph | Singly-owned, safe to refactor in isolation |
| `(1, 1)` | In 1 transaction and 1 data graph | Low coupling, well-encapsulated |
| `(N, 0)` high N | In many transactions, no data graph | Cross-cutting infrastructure (logging, auth, utils) |
| `(1, N)` | In 1 transaction, many data graphs | Transaction entry point touching multiple data paths |
| `(N, M)` high both | In many transactions AND many data graphs | **Maximum blast radius hub** |

### Key Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `type_filter` | None | Filter to specific object type (e.g., "Java Class") |
| `include_subobjects` | false | Include SubObject nodes (methods, fields) |
| `exclude_isolated` | true | Exclude (0,0) bucket — set to false to find dead code |
| `bucket_size` | 1 | Bucket width for grouping counts |

---

## transaction_intersection_profile

**Purpose:** For a specific transaction, show how its objects are shared with data graphs.

```json
{
  "function_name": "transaction_intersection_profile",
  "arguments": {
    "transaction_aip_id": "12345",
    "application": "my_app",
    "mode": "summary"
  }
}
```

### Modes

| Mode | Output |
|------|--------|
| `summary` | Aggregated sharing matrix — how many objects are shared with each data graph |
| `detail` | Per-object breakdown showing exactly which data graphs each object belongs to |

### What It Reveals

- Which data graphs this transaction touches
- How tightly coupled the transaction is to specific data paths
- Objects that are "bridges" between this transaction and multiple data graphs
- Exclusive objects (only in this transaction) vs. shared objects

---

## data_graph_intersection_profile

**Purpose:** For a specific data graph, show how its objects are shared with transactions.

```json
{
  "function_name": "data_graph_intersection_profile",
  "arguments": {
    "data_graph_aip_id": "67890",
    "application": "my_app",
    "mode": "summary"
  }
}
```

### What It Reveals

- Which transactions reach this data graph
- How many code paths lead to the same data
- Objects that are "gatekeepers" — shared across many transactions accessing this data
- Isolation opportunities — data graphs touched by only one transaction

---

## Decision Table: Which Function to Use

| Starting Question | Function |
|-------------------|----------|
| "Where is the dead code in this app?" | `object_intersection_profile(exclude_isolated=false)` → look at (0,0) bucket |
| "What's the blast radius of changing class X?" | `object_contexts(element_id)` → then check transaction/data graph counts |
| "How coupled is this transaction to data?" | `transaction_intersection_profile(mode="summary")` |
| "Which transactions access this data path?" | `data_graph_intersection_profile(mode="summary")` |
| "What are the highest-coupling hubs in the app?" | `object_intersection_profile` → look at high (N, M) buckets |
| "Can I refactor this module in isolation?" | `object_intersection_profile(type_filter=...)` → check if objects are in (1,1) or (1,0) |

---

## Workflow: Coupling-Aware Refactoring

### Step 1: Map the Coupling Landscape

```json
{"function_name": "object_intersection_profile", "arguments": {"application": "my_app"}}
```

### Step 2: Identify Safe Refactoring Targets

Objects in `(1, 0)` or `(1, 1)` buckets — low coupling, minimal blast radius.

### Step 3: Identify High-Risk Hubs

Objects in high `(N, M)` buckets — these need careful impact analysis before any change.

### Step 4: For Each Hub, Understand the Coupling

```json
{"function_name": "object_contexts", "arguments": {"element_id": "<hub_element_id>"}}
```

### Step 5: Plan Refactoring Waves

1. **Wave 1:** Low-coupling objects (safe, quick wins)
2. **Wave 2:** Medium-coupling objects (need targeted regression tests)
3. **Wave 3:** High-coupling hubs (need comprehensive impact analysis + full regression)

---

## Interpreting Coupling Signals

### Dead Code Detection

```json
{"function_name": "object_intersection_profile", "arguments": {"application": "my_app", "exclude_isolated": false}}
```

Objects in the `(0, 0)` bucket are not part of any transaction or data graph. They may be:
- Truly dead code (unreachable)
- Utility code only reached via CALL (not transaction-scoped)
- Test code or configuration objects

**Validation:** Check `object_contexts` for any callers before declaring dead code.

### Cross-Cutting Concerns

Objects with high transaction count but zero data graph membership are typically:
- Logging frameworks
- Authentication/authorization layers
- Error handling utilities
- Configuration managers

These are infrastructure — changes affect many transactions but no data paths.

### Data Access Hotspots

Objects with high data graph count are data access layers:
- DAO/Repository classes
- ORM entities
- Stored procedure wrappers

Changes to these affect data integrity across multiple flows.

---

## Best Practices

- Start with `object_intersection_profile` for the big picture before drilling into specific transactions or data graphs
- Use `type_filter` to focus on the object types you're actually planning to change
- Set `exclude_isolated=false` periodically to check for dead code accumulation
- Combine coupling topology with `object_profile(centrality)` for a complete risk picture
- Use intersection profiles to define regression test boundaries — if objects are shared across N transactions, all N need testing
- Document coupling hotspots in architecture decision records (ADRs) for team awareness
