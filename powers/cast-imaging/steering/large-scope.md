---
inclusion: manual
---

# CAST Imaging — Large Scope Analysis Guide

How to analyze large transactions, data graphs, or services without edge explosion. Covers reduce-mode flows, targeted filtering, and progressive drill-down strategies.

> **MCP Resource equivalent:** `text2graph://SWE/large_scope`
> **Related prompt:** `large_scope_analysis`

---

## The Problem

Large transactions or data graphs can contain hundreds or thousands of objects with tens of thousands of edges. Requesting full flows (`transaction_flows` or `data_graph_flows` in raw mode) on these scopes produces:

- Massive response payloads
- Unreadable call graphs
- Context window overflow

---

## Solution: Reduce Mode + Targeted Filtering

### Reduce Mode

All `*_flows` functions support a `mode` parameter:

| Mode | Behavior |
|------|----------|
| `raw` | Returns all individual edges (default) — fine for small scopes |
| `reduce` | Collapses chains into a simplified call graph showing only branching/merging points |

**Always use `mode="reduce"` for scopes with > 50 objects.**

```json
{
  "function_name": "transaction_flows",
  "arguments": {
    "transaction_aip_id": "12345",
    "application": "my_app",
    "mode": "reduce"
  }
}
```

### Targeted Filtering

Combine reduce mode with filters to focus on specific sub-paths:

```json
{
  "function_name": "transaction_flows",
  "arguments": {
    "transaction_aip_id": "12345",
    "application": "my_app",
    "mode": "reduce",
    "type_filter": "Java Class",
    "name_filter": "Service"
  }
}
```

---

## Progressive Drill-Down Strategy

### Step 1: Profile the Scope

Get the statistical shape before diving into flows:

```json
{"function_name": "transaction_profile", "arguments": {"transaction_aip_id": "12345", "application": "my_app", "profile_type": "object_type"}}
```

This tells you:
- How many objects by type
- Technology mix
- Whether the scope is manageable or needs filtering

### Step 2: Identify Hubs

```json
{"function_name": "transaction_profile", "arguments": {"transaction_aip_id": "12345", "application": "my_app", "profile_type": "coupling", "modifier": "in"}}
```

Objects with high fan-in within the scope are hubs — they're where most paths converge.

### Step 3: Reduced Flow

```json
{"function_name": "transaction_flows", "arguments": {"transaction_aip_id": "12345", "application": "my_app", "mode": "reduce"}}
```

### Step 4: Drill Into Specific Paths

Once you've identified interesting nodes from the reduced flow, use:

- `find_same_technology_callers(element_id, application)` — trace upstream within same technology
- `find_same_technology_callees(element_id, application)` — trace downstream within same technology
- `object_contexts(element_id)` — get full context for a specific hub object

---

## Scope Size Guidelines

| Object Count | Recommended Approach |
|-------------|---------------------|
| < 30 | `raw` mode is fine |
| 30–100 | Use `reduce` mode |
| 100–500 | Use `reduce` + `type_filter` |
| 500+ | Profile first, then `reduce` + multiple targeted filters |

---

## Applying to Different Scope Types

### Transactions

```json
// Profile
{"function_name": "transaction_profile", "arguments": {"transaction_aip_id": "<id>", "application": "<app>", "profile_type": "object_type"}}

// Reduced flows
{"function_name": "transaction_flows", "arguments": {"transaction_aip_id": "<id>", "application": "<app>", "mode": "reduce"}}

// Intersection with data graphs
{"function_name": "transaction_intersection_profile", "arguments": {"transaction_aip_id": "<id>", "application": "<app>", "mode": "summary"}}
```

### Data Graphs

```json
// Profile
{"function_name": "data_graph_profile", "arguments": {"data_graph_aip_id": "<id>", "application": "<app>", "profile_type": "object_type"}}

// Reduced flows
{"function_name": "data_graph_flows", "arguments": {"data_graph_aip_id": "<id>", "application": "<app>", "mode": "reduce"}}

// Intersection with transactions
{"function_name": "data_graph_intersection_profile", "arguments": {"data_graph_aip_id": "<id>", "application": "<app>", "mode": "summary"}}
```

### Services

```json
// Composition
{"function_name": "service_composition", "arguments": {"service_aip_id": "<id>", "application": "<app>"}}

// Reduced flows
{"function_name": "service_flows", "arguments": {"service_aip_id": "<id>", "application": "<app>", "mode": "reduce"}}
```

---

## Analysis Goals

When using the `large_scope_analysis` prompt, the `analysis_goal` parameter guides what to focus on:

| Goal | Focus |
|------|-------|
| `complexity` | Object count, type distribution, depth of call chains |
| `hubs` | High fan-in/fan-out objects, coupling hotspots |
| `quality` | Insight violations within the scope, CWE mappings |
| `security` | Security-related insights, sensitive data paths |

---

## Best Practices

- Never request raw flows on scopes with > 100 objects without filtering
- Always profile first to understand scope size and composition
- Use `preview_limit` to keep inline responses manageable while getting full data via `download_url`
- Combine `mode="reduce"` with `type_filter` for the most focused analysis
- For very large scopes (500+ objects), work in layers: profile → identify hubs → trace specific paths from hubs
- Use intersection profiles to understand how a large scope connects to other scopes
