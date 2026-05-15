---
inclusion: manual
---

# CAST Imaging — Schema Reference

Graph schema reference for the CAST Imaging Neo4j database. Use this to understand node labels, relationship types, and properties before writing custom Cypher queries.

> **MCP Resource equivalents:** `text2graph://schema/summary`, `text2graph://schema/catalog`
> **Live lookup tool:** `schema_catalog_lookup` function (pass node_labels or relationship_types for documented details)

---

## When to Use This Guide

- Before writing any `run_cypher_query` call — confirm label and property names
- When interpreting results that reference graph structure
- When you need to understand how nodes connect to each other

---

## Node Labels

### Core Application Nodes

| Label | Description |
|-------|-------------|
| `Application` | Top-level scanned application. Properties: Name, Status, Technology, NumberOfObjects, NumberOfLinks |
| `Object` | Primary code artifact (class, program, table, file, etc.). Properties: Name, Type, AipId, FullName, InternalType |
| `SubObject` | Child artifact (method, property, field). Properties: Name, Type, AipId, FullName |
| `TableInfo` | Database table or view. Properties: Name, Type, AipId |

### Structural Groupings

| Label | Description |
|-------|-------------|
| `Transaction` | End-to-end execution flow (e.g., Spring MVC operation, CICS transaction) |
| `DataGraph` | Data access path from entry point to database table |
| `Projects` | Source code compilation unit (Maven project, VS solution) |
| `Services` | Runtime service / deployable module |
| `Module` | Logical grouping of objects |

### Architecture Model

| Label | Description |
|-------|-------------|
| `Level1` through `Level5` | Architecture hierarchy levels (Level1 = coarsest domain, Level5 = finest) |

### Quality & Insights

| Label | Description |
|-------|-------------|
| `Insight` | Quality rule or detection pattern (violation rule) |
| `Weakness` | CWE weakness linked to insights |
| `Advisor` | Grouped set of quality/security rules |

### Taxonomy

| Label | Description |
|-------|-------------|
| `Concept` | Cross-language semantic archetype (~55 types like "Class", "Method", "Table") |
| `Language` | Programming language (~60 detected languages) |
| `Technology` | Framework or library (~250 technologies) |

### Composition & Metadata

| Label | Description |
|-------|-------------|
| `Tag` | User-defined label applied to objects |
| `Package` | Third-party library or open-source component |
| `Document` | Post-it note attached to a graph node |
| `Summary` | LLM-generated summary for a graph element |
| `Raw` | Raw/unprocessed node (internal) |

### Views

| Label | Description |
|-------|-------------|
| `DynamicView` | Query-driven custom aggregation view |
| `DynamicViewNode` | Named group within a dynamic view |
| `StaticView` | Manually-composed saved view |

---

## Relationship Types

### Structural Relationships

| Type | Direction | Description |
|------|-----------|-------------|
| `CALL` | `(a)-[:CALL]->(b)` | Static call dependency between objects |
| `CALL_IN_TRAN` | `(a)-[:CALL_IN_TRAN]->(b)` | Call link scoped within a transaction |
| `RELY_ON` | `(a)-[:RELY_ON]->(b)` | Non-call dependency (inheritance, implementation, use) |
| `REFER` | `(a)-[:REFER]->(b)` | Foreign key or reference between tables |
| `CONTAIN` | `(parent)-[:CONTAIN]->(child)` | Parent-child containment (class→method, package→class) |

### Membership Relationships

| Type | Direction | Description |
|------|-----------|-------------|
| `IS_IN_TRANSACTION` | `(obj)-[:IS_IN_TRANSACTION]->(txn)` | Object participates in transaction |
| `IS_IN_DATAGRAPH` | `(obj)-[:IS_IN_DATAGRAPH]->(dg)` | Object participates in data graph |
| `IS_IN_PROJECT` | `(obj)-[:IS_IN_PROJECT]->(proj)` | Object belongs to project |
| `IS_IN_SERVICE` | `(obj)-[:IS_IN_SERVICE]->(svc)` | Object belongs to service |
| `IS_IN_MODULE` | `(obj)-[:IS_IN_MODULE]->(mod)` | Object belongs to module |

### Entry/Exit Points

| Type | Direction | Description |
|------|-----------|-------------|
| `STARTS_WITH_TRANSACTION` | `(txn)-[:STARTS_WITH_TRANSACTION]->(obj)` | Transaction entry point |
| `ENDS_WITH_TRANSACTION` | `(txn)-[:ENDS_WITH_TRANSACTION]->(obj)` | Transaction exit point |
| `STARTS_WITH_DATAGRAPH` | `(dg)-[:STARTS_WITH_DATAGRAPH]->(obj)` | Data graph entry point |
| `ENDS_WITH_DATAGRAPH` | `(dg)-[:ENDS_WITH_DATAGRAPH]->(obj)` | Data graph exit point |

### Quality Relationships

| Type | Direction | Description |
|------|-----------|-------------|
| `MANIFESTS` | `(obj)-[:MANIFESTS]->(insight)` | Object violates a quality rule |
| `MAPS_TO` | `(insight)-[:MAPS_TO]->(weakness)` | Insight maps to CWE weakness |

### Architecture Relationships

| Type | Direction | Description |
|------|-----------|-------------|
| `BELONGS_TO` | `(obj)-[:BELONGS_TO]->(level)` | Object belongs to architecture level |
| `CONTAINS_LEVEL` | `(parent_level)-[:CONTAINS_LEVEL]->(child_level)` | Architecture hierarchy |

### Taxonomy Relationships

| Type | Direction | Description |
|------|-----------|-------------|
| `IS_OF_CONCEPT` | `(obj)-[:IS_OF_CONCEPT]->(concept)` | Object is of semantic concept type |
| `IS_OF_LANGUAGE` | `(obj)-[:IS_OF_LANGUAGE]->(language)` | Object is written in language |
| `IS_OF_TECHNOLOGY` | `(obj)-[:IS_OF_TECHNOLOGY]->(technology)` | Object uses technology/framework |

### Composition Relationships

| Type | Direction | Description |
|------|-----------|-------------|
| `HAS_TAG` | `(obj)-[:HAS_TAG]->(tag)` | Object has user-defined tag |
| `USES_PACKAGE` | `(obj)-[:USES_PACKAGE]->(pkg)` | Object uses third-party package |
| `ContainsDocument` | `(obj)-[:ContainsDocument]->(doc)` | Object has attached document |
| `HAS_SUMMARY` | `(node)-[:HAS_SUMMARY]->(summary)` | Node has LLM-generated summary |

---

## Key Object Properties

### Common to Object / SubObject

| Property | Type | Description |
|----------|------|-------------|
| `Name` | string | Short name of the object |
| `FullName` | string | Fully qualified name |
| `Type` | string | Object type (e.g., "Java Class", "Cobol Program") |
| `AipId` | string | CAST external identifier (stable across reimports) |
| `InternalType` | string | Internal CAST type code |

### ObjectProperty (Metrics)

Metrics are stored as separate `ObjectProperty` nodes linked to objects. Common metrics:

| Metric | Applies To | Description |
|--------|-----------|-------------|
| `LOC` | Most objects | Lines of code |
| `WMC` | Classes | Weighted Method per Class (complexity) |
| `Cyclomatic Complexity` | Methods | McCabe cyclomatic complexity |
| `Fan-In` | Objects | Number of incoming calls |
| `Fan-Out` | Objects | Number of outgoing calls |
| `Coupling Between Objects` | Classes | CBO metric |

> **Tip:** Call `object_profile(application, profile_type="overview")` to discover which properties are actually populated for a given application and object type.

---

## Application-Scoped Queries

All `:Object` and `:SubObject` nodes carry the application name as a Neo4j label. This means you can scope queries to a specific application:

```cypher
MATCH (o:Object:`my_application`)
WHERE o.Type = 'Java Class'
RETURN o.Name, o.FullName
```

The backtick-quoted application name acts as a label filter, making queries efficient.

---

## Live Schema Lookup

For the most current schema details (including properties, constraints, and sample Cypher), use:

```json
{"function_name": "schema_catalog_lookup", "arguments": {"node_labels": ["Object", "Transaction"], "relationship_types": ["CALL", "IS_IN_TRANSACTION"]}}
```

This returns documented details from the server's schema catalog, which may be more current than this static reference.
