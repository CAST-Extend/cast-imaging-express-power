---
inclusion: manual
---

# CAST Imaging — ID Strategy Guide

When to use `element_id`, `AipId`, or `Name` to identify and reference objects in the CAST Imaging graph.

> **MCP Resource equivalent:** `text2graph://ID/strategy`

---

## Three Identifier Types

| Identifier | Source | Stability | Format | Example |
|-----------|--------|-----------|--------|---------|
| `element_id` | Neo4j internal | **Unstable** — changes on reimport | Integer string | `"1241"` |
| `AipId` (or `aip_id`) | CAST analysis | **Stable** — survives reimports | Integer string | `"38291"` |
| `Name` / `FullName` | Source code | **Semantic** — changes if code is renamed | String | `"COSGN00C"`, `"com.shop.UserService"` |

---

## When to Use Each

### element_id (Neo4j Internal ID)

**Use for:** Within-session references, chaining function calls in a single conversation.

```json
// object_contexts returns element_id in results
// Use it immediately in follow-up calls
{"function_name": "object_contexts", "arguments": {"element_id": "1241"}}
```

**Do NOT use for:**
- Storing references across sessions (IDs change on reimport)
- External documentation or reports
- Cross-application references

**Where it appears:** Most function results include `element_id` or `id` fields.

---

### AipId (CAST External ID)

**Use for:** Stable references that survive database reimports, cross-session work, external storage.

```json
// Functions that accept aip_id
{"function_name": "transaction_composition", "arguments": {"transaction_aip_id": "12345", "application": "my_app"}}
{"function_name": "transaction_profile", "arguments": {"transaction_aip_id": "12345", "application": "my_app"}}
{"function_name": "data_graph_composition", "arguments": {"data_graph_aip_id": "67890", "application": "my_app"}}
```

**Best for:**
- Bookmarking objects for later analysis
- Linking to external systems (JIRA, documentation)
- Report generation with stable references
- Tags and documents attached to objects

**Where it appears:** Results include `aip_id` fields. Transaction and data graph nodes have `AipId` properties.

---

### Name / FullName (Human-Readable)

**Use for:** Initial discovery, user-facing output, search queries.

```json
// Search by name
{"function_name": "find_objects", "arguments": {"application": "my_app", "name_filter": "UserService"}}
{"function_name": "list_transactions", "arguments": {"application": "my_app", "name_filter": "login"}}
```

**Caveats:**
- Names may not be unique (multiple objects can share a name)
- Names change when code is refactored
- Use `FullName` for disambiguation when `Name` is ambiguous

**Best for:**
- First-pass discovery ("find me the login transaction")
- User-facing reports and summaries
- Matching against source code references

---

## Function Parameter Patterns

### Functions that accept element_id

Most object-level functions accept `element_id` for direct node lookup:

- `object_contexts(element_id=...)`
- `list_object_relations(element_id=...)`
- `list_object_properties(element_id=...)`
- `find_same_technology_callers(element_id=...)`
- `find_same_technology_callees(element_id=...)`
- `condition_block_context(element_id=...)`
- `data_model(table_element_id=...)`

### Functions that accept aip_id

Scope-level functions (transactions, data graphs) typically accept `aip_id`:

- `transaction_composition(transaction_aip_id=...)`
- `transaction_profile(transaction_aip_id=...)`
- `transaction_flows(transaction_aip_id=...)`
- `transaction_intersection_profile(transaction_aip_id=...)`
- `data_graph_composition(data_graph_aip_id=...)`
- `data_graph_profile(data_graph_aip_id=...)`
- `data_graph_flows(data_graph_aip_id=...)`
- `data_graph_intersection_profile(data_graph_aip_id=...)`
- `service_composition(service_aip_id=...)`
- `service_flows(service_aip_id=...)`
- `get_object_source(aip_id=...)`

### Functions that accept both

Some functions accept either identifier:

- `transaction_composition(transaction_element_id=... OR transaction_aip_id=...)`
- `data_graph_composition(data_graph_element_id=... OR data_graph_aip_id=...)`

When both are available, prefer `aip_id` for stability.

---

## Chaining Pattern

A typical multi-step analysis chains identifiers:

```
1. find_objects(name_filter="UserService") 
   → returns element_id="1241", aip_id="38291"

2. object_contexts(element_id="1241")
   → returns transaction memberships with transaction aip_ids

3. transaction_composition(transaction_aip_id="12345", application="my_app")
   → returns objects in the transaction with their element_ids

4. For each interesting object: object_contexts(element_id=...)
```

---

## Best Practices

- **Within a session:** Use `element_id` for speed — it's always available and requires no extra lookup
- **For persistence:** Use `AipId` — it survives reimports and is the canonical stable reference
- **For user communication:** Use `Name` or `FullName` — humans recognize code names, not numeric IDs
- **In reports:** Include both `Name` and `AipId` — name for readability, AipId for traceability
- **In Cypher queries:** Use `element_id()` function for Neo4j internal ID, or match on `o.AipId` for stable references
- **When ambiguous:** If `find_objects` returns multiple results for a name, use `type_filter` or `FullName` to disambiguate, then switch to `element_id` or `aip_id` for subsequent calls
