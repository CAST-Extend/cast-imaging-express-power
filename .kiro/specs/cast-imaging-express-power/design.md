# Design Document: CAST Imaging Express Kiro Power

## Overview

The CAST Imaging Express Kiro Power is a self-contained package that connects Kiro's AI-assisted development environment to the CAST Imaging Express software intelligence platform. It enables developers to query a structural code graph — containing objects, relationships, transactions, data flows, and quality insights — directly from within Kiro conversations.

The power follows Kiro's standard power architecture: an `mcp.json` configuration file that declares how to connect to the remote MCP server, a `POWER.md` documentation file that orients the AI agent, and a collection of steering files that provide domain-specific workflow guidance. The MCP server itself is hosted by CAST at `https://castimaging.io/imaging/mcp/` and communicates via streamable HTTP transport authenticated with API key and tenant ID headers.

The primary value proposition is reducing context-switching: developers can perform impact analysis, investigate quality hotspots, profile application structure, and plan modernization waves without leaving their IDE or manually navigating the CAST Imaging Express web UI.

**API Surface Versioning Note**: The current MCP server exposes direct, purpose-built tools (v1 surface). The server is expected to evolve toward a meta-tool pattern (v2 surface: `run_text2graph_function`, `get_text2graph_function_syntax`, function catalogs). The power must detect which surface is active and warn the user if incompatible.

## Architecture

The power operates as a bridge layer between Kiro's agent runtime and the remote CAST Imaging Express MCP server. No local compute is required beyond Kiro itself — all graph queries execute server-side.

```mermaid
graph TD
    subgraph Kiro IDE
        A[Kiro Agent Runtime] -->|reads| B[POWER.md]
        A -->|reads| C[Steering Files]
        A -->|invokes tools via| D[MCP Client]
    end

    subgraph Power Package
        B
        C
        E[mcp.json Configuration]
        F[Compatibility Check Logic]
    end

    D -->|streamable HTTP| G[CAST Imaging Express MCP Server]

    subgraph CAST Imaging Express Platform
        G -->|direct tool calls| H[Structural Code Graph]
        G -->|metadata| I[Application Registry]
        G -->|quality data| J[Quality & Security Findings]
    end

    E -->|configures| D
    F -->|validates tool surface| D

    style A fill:#e1f5fe
    style G fill:#fff3e0
    style H fill:#e8f5e9
    style F fill:#ffe0b2
```

### Communication Flow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Agent as Kiro Agent
    participant Power as Power Package
    participant MCP as CAST MCP Server
    participant Graph as Code Graph

    Dev->>Agent: "Show impact of changing OrderService"
    Agent->>Power: Read POWER.md & steering files
    Power-->>Agent: Tool catalog, workflow guidance
    Note over Agent,Power: Compatibility check: verify expected tools exist
    Agent->>MCP: objects(application="eShop", filters="name:contains:OrderService")
    Note over Agent,MCP: HTTP POST with x-api-key & x-tenant-id headers
    MCP->>Graph: Query structural graph
    Graph-->>MCP: Matching objects with IDs
    MCP-->>Agent: Structured JSON result
    Agent->>MCP: object_details(application="eShop", filters="id:eq:1234", focus="inward")
    MCP-->>Agent: Callers/dependents of OrderService
    Agent->>MCP: transactions_using_object(application="eShop", filters="id:eq:1234")
    MCP-->>Agent: Transactions flowing through OrderService
    Agent-->>Dev: Formatted impact report with callers + affected transactions
```

### API Surface Compatibility

```mermaid
graph LR
    subgraph "Power Startup"
        A[Power Activated] --> B{Check Available Tools}
        B -->|v1 tools found| C[Use Direct Tool Surface]
        B -->|v2 meta-tools found| D[Use Meta-Tool Surface]
        B -->|Neither / Partial| E[Warn: Incompatible Server Version]
    end

    subgraph "v1 Surface (Current)"
        C --> F[all_applications]
        C --> G[objects / object_details]
        C --> H[transactions / transaction_details]
        C --> I[quality_insights]
    end

    subgraph "v2 Surface (Future)"
        D --> J[run_text2graph_function]
        D --> K[get_text2graph_function_syntax]
    end
```

## Components and Interfaces

### Component 1: MCP Configuration (`mcp.json`)

**Purpose**: Declares the remote MCP server connection details, authentication mechanism, and transport protocol so Kiro's MCP client can establish a session.

**Onboarding Flow** (interactive, during power activation):

```mermaid
sequenceDiagram
    participant User
    participant Agent as Kiro Agent
    participant API as CAST API

    Agent->>User: Ask for API Key (or recommend trial at https://www.castsoftware.com/cast-imaging-trial)
    User-->>Agent: Provides API key
    Agent->>API: curl -H "X-API-KEY: <key>" https://castimaging.io/api/auth/user/tenancy
    API-->>Agent: List of tenant IDs
    alt Single tenant
        Agent->>Agent: Write mcp.json with x-api-key only
    else Multiple tenants
        Agent->>User: Ask which tenant to use
        User-->>Agent: Selects tenant ID
        Agent->>Agent: Write mcp.json with x-api-key + x-tenant-id
    end
    Agent->>User: Configuration complete, MCP server should connect
```

**Generated Configuration** (single tenant):
```json
{
  "mcpServers": {
    "CASTImaging": {
      "type": "http",
      "url": "https://castimaging.io/imaging/mcp/",
      "headers": {
        "x-api-key": "<user-provided-api-key>"
      }
    }
  }
}
```

**Generated Configuration** (multi-tenant):
```json
{
  "mcpServers": {
    "CASTImaging": {
      "type": "http",
      "url": "https://castimaging.io/imaging/mcp/",
      "headers": {
        "x-api-key": "<user-provided-api-key>",
        "x-tenant-id": "<user-selected-tenant-id>"
      }
    }
  }
}
```

**Responsibilities**:
- Define the remote server endpoint URL
- Specify transport type (streamable HTTP via `"type": "http"`)
- Hard-code credentials directly into `.kiro/settings/mcp.json` (the `${input:...}` prompt mechanism is unreliable)
- During activation, interactively guide the user through API key entry and tenant selection
- If the user doesn't have an API key, recommend the trial at https://www.castsoftware.com/cast-imaging-trial
- Query the tenancy endpoint to discover available tenants for the key
- Only include `x-tenant-id` header when the account has multiple tenants
- Enable Kiro to auto-discover and connect to the MCP server after configuration is written

---

### Component 2: Power Documentation (`POWER.md`)

**Purpose**: Provides the AI agent with contextual understanding of the power's capabilities, available tools, and workflow patterns. This is the first file Kiro reads when the power is activated.

**Interface**:
```
POWER.md
├── Overview & Purpose
├── Onboarding (interactive API key + tenant setup)
├── Compatibility Check (expected tool surface)
├── Available Tools by Category
│   ├── Application Discovery
│   ├── Architecture Analysis
│   ├── Transaction Analysis
│   ├── Data Graph Analysis
│   ├── Object Analysis & Search
│   ├── Path & Hierarchy Analysis
│   ├── Quality & Security
│   ├── Source File Analysis
│   ├── Database Exploration
│   ├── Tagging & Documentation
│   └── Views Management
├── Quick Start Workflows
└── Steering File Index
```

**Responsibilities**:
- Orient the agent on what the power does and when to use it
- Define the onboarding flow: ask for API key → validate → query tenants → select → write mcp.json
- Define the expected tool surface for compatibility checking
- Catalog all MCP tools by category with parameter summaries
- Include quick-start workflows demonstrating multi-tool sequences
- Index steering files with summaries so the agent knows when to load each

---

### Component 3: Steering Files (`steering/`)

**Purpose**: Provide deep domain-specific workflow guidance that the agent loads on-demand when handling complex queries. Each file covers a distinct concern or workflow pattern.

**Interface**:
```
steering/
├── compatibility.md          # API surface detection and version compatibility
├── impact-analysis.md        # Change impact & regression targeting workflows
├── application-profiling.md  # Profiling object types, technologies, complexity
├── transaction-workflows.md  # Transaction discovery, drill-down, profiling
├── quality-remediation.md    # Quality insights, ISO-5055, CVE investigation
├── architecture-analysis.md  # Architectural graph exploration patterns
├── object-navigation.md      # Object search, filtering, relationship traversal
├── large-results.md          # Pagination, large result handling strategies
└── tagging-views.md          # Tagging objects, managing saved views
```

**Responsibilities**:
- `compatibility.md`: Define expected tool fingerprints for v1 and v2 surfaces; guide agent on issuing warnings
- `impact-analysis.md`: Multi-step workflows combining object search → callers/callees → transaction cross-reference → test targeting
- `application-profiling.md`: How to use `stats`, `object_profiles`, `architectural_graph` to profile an app
- `transaction-workflows.md`: Transaction discovery, detail drill-down (type_graph, complexity, nodes/links), profiling
- `quality-remediation.md`: Quality insight discovery, violation drill-down, ISO-5055 exploration, CVE analysis
- `architecture-analysis.md`: Layer/component/sub-component graph exploration, focus areas
- `object-navigation.md`: Object search patterns (filters, tags), detail focuses (intra, inward, outward, code, testing)
- `large-results.md`: Pagination patterns, handling `has_next`, `full_data_file` metadata
- `tagging-views.md`: Tag management (individual + bulk), view creation/update/delete workflows

---

### Component 4: MCP Tools — v1 Direct Surface (Current)

**Purpose**: The actual tools exposed by the CAST Imaging Express MCP server that the agent invokes directly.

**Tool Catalog**:

| Category | Tool | Purpose |
|----------|------|---------|
| **Discovery** | `all_applications` | List all applications with Imaging server |
| **Discovery** | `my_applications` | List applications owned by current user |
| **Discovery** | `stats` | Basic stats for an application (LOC, elements, technologies) |
| **Architecture** | `architectural_graph` | Architectural graph at various levels (layer → element-type) |
| **Architecture** | `architectural_graph_focus` | Architectural graph focused on a specific area |
| **Transactions** | `transactions` | List transactions with optional filters |
| **Transactions** | `transaction_profiles` | Transaction profiles for an application |
| **Transactions** | `transaction_details` | Focused transaction info (complexity, insights, graph, callers, callees) |
| **Transactions** | `applications_transactions` | Cross-application transaction listing |
| **Data Graphs** | `data_graphs` | List data entity interaction networks |
| **Data Graphs** | `data_graph_profiles` | Data graph profiles for an application |
| **Data Graphs** | `data_graph_details` | Focused data graph info (complexity, insights, graph) |
| **Data Graphs** | `applications_data_graphs` | Cross-application data graph listing |
| **Objects** | `objects` | Search objects with filters (name, type, filepath, etc.) |
| **Objects** | `object_profiles` | Object type distribution and metrics |
| **Objects** | `object_details` | Object focus views (intra, inward, outward, testing, code, insights) |
| **Objects** | `objects_relationships` | Find relationships between multiple objects |
| **Paths** | `pathfinder_hierarchy_details` | Find execution paths or hierarchy between objects |
| **Quality** | `quality_insights` | Quality insights for an application (CVE, cloud, green, flaws, ISO) |
| **Quality** | `quality_insight_violations` | Insight violations with optional locations/code |
| **Quality** | `applications_quality_insights` | Cross-application quality overview |
| **Quality** | `application_iso_5055_explorer` | ISO 5055 characteristics and weaknesses |
| **Source** | `source_files` | Find source files by path |
| **Source** | `source_file_details` | Source file contents (inventory, intra, inward, outward, testing) |
| **Database** | `application_database_explorer` | Explore tables and columns |
| **Packages** | `packages` | List packages for an application |
| **Packages** | `package_interactions` | Package interaction details |
| **Cross-ref** | `transactions_using_object` | Transactions flowing through a specific object |
| **Cross-ref** | `data_graphs_involving_object` | Data graphs involving a specific object |
| **Dependencies** | `applications_dependencies` | Inter-application dependencies |
| **Tagging** | `manage_object_tags` | Add/delete tags on known object IDs |
| **Tagging** | `bulk_manage_object_tags` | Add/delete tags by rule (filters, transactions, data graphs) |
| **Views** | `views` | List saved views |
| **Views** | `view_details` | Get view structure (nodes, edges, positions) |
| **Views** | `manage_view` | Create/update/delete saved views |
| **Docs** | `add_object_document` | Attach document/post-it to an object |
| **Docs** | `add_view_document` | Attach document/post-it to a view (transaction/datagraph) |

**Common Parameters**:
- `application`: Application name (exact match from `all_applications`)
- `filters`: Query string format `"field:operator:value,field:operator:value"` — operators: `contains`, `equals`, `startswith`, `endswith`
- `page`: Pagination (default: 1)
- `focus`: Detail view type (varies by tool)

**Response Envelope**:
```json
{
  "content": "[...JSON array...]",
  "metadata": {
    "current_page": 1,
    "total_pages": 3,
    "items_per_page": 100,
    "total_items": 267,
    "has_next": true,
    "has_previous": false,
    "full_data_file": "/tmp/imaging_cache/<hash>.json"
  },
  "description": "Human-readable description"
}
```

---

### Component 5: API Surface Compatibility Checker

**Purpose**: Detect which MCP server API surface is connected and warn the user if the power's documentation doesn't match the server's capabilities.

**Detection Logic**:
```
v1 Surface Fingerprint (current):
  Required tools: all_applications, objects, object_details, transactions, 
                  transaction_details, quality_insights, stats
  Absent tools:   run_text2graph_function, get_text2graph_function_syntax

v2 Surface Fingerprint (future):
  Required tools: run_text2graph_function, get_text2graph_function_syntax
  Absent tools:   objects, object_details (replaced by meta-tool)
```

**Behavior**:
- On power activation, POWER.md instructs the agent to check which tools are available
- If expected v1 tools are present → proceed normally
- If v2 meta-tools are detected instead → warn user that the power's steering files target the v1 surface and may produce incorrect guidance
- If neither fingerprint matches → warn user of unknown/incompatible server version

**Warning Template**:
```
⚠️ Server API Incompatibility Detected

The CAST Imaging Express MCP server is exposing a different API surface than 
this power expects.

Expected: Direct tools (all_applications, objects, transactions, ...)
Found: Meta-tools (run_text2graph_function, get_text2graph_function_syntax)

The steering files and workflow guidance in this power target the direct-tool 
surface. Results may be unreliable. Please update the power to the latest 
version or contact support.
```

---

### Component 6: MCP Server Capabilities (Server-Side)

**Purpose**: Server-side capabilities beyond tools that inform the agent's behavior.

**Pagination Contract**:
- All list endpoints return paginated results (default 100 items/page)
- Response `metadata` always includes `has_next`, `total_pages`, `total_items`
- `full_data_file` provides a server-side cache path for the complete dataset

**Filter System**:
- String format: `"field:operator:value,field:operator:value"`
- Available fields vary by tool (commonly: `name`, `fullname`, `type`, `filepath`)
- Operators: `contains` (default), `equals`, `startswith`, `endswith`
- All filters in one query must use the same operator

**Follow-up Hints**:
- Some tool responses include `follow_up_tools` suggesting logical next steps
- Example: `stats` response suggests `["transaction_profiles", "data_graph_profiles", "object_profiles", "packages"]`

## Data Models

### Model 1: Application

```json
{
  "name": "string (unique identifier, use this for all tool calls)",
  "displayName": "string (human-friendly name)",
  "delivery": {
    "dateTime": "string (ISO 8601 or custom format)",
    "name": "string"
  },
  "demo": "boolean"
}
```

---

### Model 2: Application Stats

```json
{
  "name": "string",
  "nb_LOC": "integer (lines of code)",
  "nb_elements": "integer (total objects in graph)",
  "nb_interactions": "integer (total relationships)",
  "technologies": ["string array"],
  "element_types": ["string array (all object types found)"],
  "interaction_types": ["string array (all relationship types)"],
  "CRUD_interactions": "string (comma-separated: get, post, put, delete)",
  "custom_tags": ["string array"],
  "Data_Sentitivity_levels": ["string array"]
}
```

---

### Model 3: Object

```json
{
  "id": "string (numeric ID used for cross-referencing)",
  "name": "string",
  "fullname": "string (fully qualified name)",
  "type": "string (e.g., 'C# Method', 'Java Class', 'Cobol Program')",
  "filepath": "string (source file path)",
  "mangling": "string (optional, compiler-mangled name)",
  "annotation": "string (optional)"
}
```

**Object Detail Focuses**:
- `intra`: Basic properties and children objects
- `inward`: Incoming program flows (callers)
- `outward`: Outgoing program flows (callees)
- `testing`: Transaction and data graph participation stats
- `code`: Source code snippet (if available)
- `insights`: Quality insights attached to object
- `documents`: Attached post-it notes
- `endpoints`: Connected start/end points

---

### Model 4: Transaction

```json
{
  "id": "string (transaction ID)",
  "name": "string",
  "fullname": "string",
  "type": "string (e.g., 'HTTP GET', 'HTTP POST')",
  "reducedSize": "integer (reduced call graph object count)",
  "fullSize": "integer (full call graph object count)"
}
```

**Transaction Detail Focuses**:
- `complexity`: Most complex objects in the call graph
- `insights`: Objects with quality/performance issues
- `callers`: Incoming flows toward transaction start
- `callees`: Outgoing flows from transaction end
- `nodes`: All objects in the call graph
- `links`: All connections between objects
- `graph`: Combined nodes + links
- `type_graph`: Graph aggregated by object types
- `complexity_graph`: Reduced graph centered on N most complex objects
- `documents`: Attached post-its
- `summary`: AI-generated summary (if available)

---

### Model 5: Quality Insight

```json
{
  "nature": "cloud-detection-patterns | green-detection-patterns | cve | structural-flaws | iso-5055",
  "insights": [
    {
      "id": "string",
      "name": "string (rule/pattern name)",
      "description": "string",
      "count": "integer (number of violations)"
    }
  ]
}
```

---

### Model 6: Paginated Response Envelope

```json
{
  "content": "string (JSON-encoded array of results)",
  "metadata": {
    "current_page": "integer",
    "total_pages": "integer",
    "items_per_page": "integer",
    "total_items": "integer",
    "has_next": "boolean",
    "has_previous": "boolean",
    "full_data_file": "string (server cache path)"
  },
  "description": "string (human-readable context)",
  "follow_up_tools": ["string array (optional, suggested next tools)"]
}
```

---

### Model 7: Power Package Structure

```
powers/cast-imaging-express/
├── mcp.json           # Required: MCP server configuration with input prompts
├── POWER.md           # Required: Agent-facing documentation + compatibility spec
└── steering/          # Required: Workflow guidance files
    ├── compatibility.md
    ├── impact-analysis.md
    ├── application-profiling.md
    ├── transaction-workflows.md
    ├── quality-remediation.md
    ├── architecture-analysis.md
    ├── object-navigation.md
    ├── large-results.md
    └── tagging-views.md
```

## Correctness Properties

The following invariants and properties must hold for the CAST Imaging Express Kiro Power to function correctly:

### Property 1: Valid MCP Configuration

`.kiro/settings/mcp.json` must be valid JSON containing a `mcpServers.CASTImaging` entry with a non-empty HTTPS `url` and a hard-coded `x-api-key` header value. The configuration is generated by the onboarding flow after validating the key against the tenancy endpoint. The `x-tenant-id` header is only present when the account has multiple tenants.

**Validates: Requirements 2, 5**

### Property 2: API Surface Compatibility

On activation, the agent must verify that expected v1 tools (`all_applications`, `objects`, `object_details`, `transactions`, `transaction_details`, `quality_insights`, `stats`) are available. If `run_text2graph_function` or `get_text2graph_function_syntax` are found instead, the agent must warn the user of incompatibility.

**Validates: Requirements 3**

### Property 3: Authentication Precondition

No tool invocation may succeed unless the `x-api-key` header in `.kiro/settings/mcp.json` contains a valid API key accepted by the server (HTTP 2xx). The onboarding flow must validate the key against `https://castimaging.io/api/auth/user/tenancy` before writing the configuration.

**Validates: Requirements 2, 15**

### Property 4: Application Name Exactness

All tool calls requiring an `application` parameter must use the exact `name` field from `all_applications` results — not `displayName`, not partial matches. The agent must never guess application names.

**Validates: Requirements 4**

### Property 5: Pagination Completeness

For any paginated result where `has_next` is `true`, the agent must either paginate to retrieve more data or inform the user that additional results exist. The agent must never present partial results as complete without disclosure.

**Validates: Requirements 14**

### Property 6: Filter Operator Consistency

Within a single filter string, all field filters must use the same operator. Mixing `contains` and `equals` in one query is invalid and must be rejected client-side by the agent before submission.

**Validates: Requirements 5**

### Property 7: Idempotent Read Operations

All tool invocations except `manage_object_tags`, `bulk_manage_object_tags`, `manage_view`, `add_object_document`, and `add_view_document` are read-only. Invoking the same read tool with identical parameters must return equivalent results (given no external model changes).

**Validates: Requirements 5, 6, 7, 8, 9, 10, 11**

### Property 8: Write Operation Confirmation

Write operations (tagging, view management, document attachment) that affect multiple objects must require user confirmation before execution. `bulk_manage_object_tags` must always preview before executing.

**Validates: Requirements 12, 13, 15**

### Property 9: Steering File Availability

Every steering file referenced in `POWER.md` must exist in the `steering/` directory. Missing steering files must not cause agent failure — the agent degrades gracefully but warns the user.

**Validates: Requirements 1, 16**

### Property 10: Transport Security

All MCP communication must occur over HTTPS. The power must never transmit API keys or tenant IDs over unencrypted channels. API keys must never appear in POWER.md or steering files.

**Validates: Requirements 15**

## Error Handling

### Error Scenario 1: Missing or Invalid API Key

**Condition**: API key not provided or rejected by server
**Response**: MCP server returns HTTP 401 `{"statusCode":401,"message":"Invalid API Key"}`
**Recovery**: Agent detects the MCP server is not connected or returns 401. Triggers the onboarding flow: asks user for a new API key (or recommends a trial at https://www.castsoftware.com/cast-imaging-trial), validates it against the tenancy endpoint, and rewrites `.kiro/settings/mcp.json`.

### Error Scenario 2: Invalid Tenant ID

**Condition**: Tenant ID in config doesn't match any tenant for the API key
**Response**: MCP server returns HTTP 403
**Recovery**: Agent re-runs the tenancy query with the current API key, presents available tenants, asks user to select, and updates `.kiro/settings/mcp.json`.

### Error Scenario 3: Application Not Found

**Condition**: Tool called with non-existent application name
**Response**: Tool returns error or empty results
**Recovery**: Agent calls `all_applications` to retrieve the actual list and presents options to the user

### Error Scenario 4: Incompatible Server Version

**Condition**: Expected v1 tools not found; v2 meta-tools detected or unknown surface
**Response**: Agent issues compatibility warning (see Component 5)
**Recovery**: Advise user to update the power or check server version. Agent may attempt to proceed with available tools but caveats its guidance.

### Error Scenario 5: Large Result Set

**Condition**: Results span multiple pages (`has_next: true`)
**Response**: Agent receives first page with pagination metadata
**Recovery**: Agent either paginates for complete data or summarizes the first page and offers to continue. For very large datasets, references `full_data_file` path from metadata.

### Error Scenario 6: Network Connectivity Failure

**Condition**: Unable to reach `https://castimaging.io/imaging/mcp/`
**Response**: MCP client reports connection timeout or DNS resolution failure
**Recovery**: Agent informs user of connectivity issue and suggests checking network/proxy settings

### Error Scenario 7: Object ID Ambiguity

**Condition**: Multiple objects match a name search; agent needs specific IDs for detail/relationship queries
**Response**: Multiple objects returned from `objects` tool
**Recovery**: Agent presents disambiguation list (name, type, fullname, filepath) and asks user to select before proceeding

## Testing Strategy

### Unit Testing Approach

- Validate `mcp.json` schema compliance (inputs array, server config, valid URL, required headers)
- Validate `POWER.md` contains required sections and compatibility check instructions
- Validate each steering file is well-formed Markdown with expected heading structure
- Test compatibility detection logic against mock tool lists (v1 present, v2 present, mixed, empty)

### Integration Testing Approach

- Verify MCP connection establishment with valid credentials (HTTP 200 on `all_applications`)
- Verify tool invocation for each category (at least one tool per category tested)
- Verify error handling for invalid credentials (401 response)
- Verify pagination behavior (page 1, page 2, boundary conditions)
- Verify filter system (contains, equals, startswith, endswith, combined filters)
- Verify compatibility check correctly identifies v1 surface

### End-to-End Workflow Testing

- **Impact analysis**: user asks about object → agent searches → drills into callers → finds transactions
- **Application profiling**: user asks to profile → agent calls stats + object_profiles + architectural_graph
- **Quality investigation**: user asks about quality → agent calls quality_insights → drills into violations
- **Compatibility warning**: simulate v2 surface → verify agent produces warning message

## Security Considerations

- API keys are hard-coded into `.kiro/settings/mcp.json` at configuration time (the `${input:...}` mechanism is unreliable)
- `.kiro/settings/mcp.json` should be added to `.gitignore` to prevent accidental commit of secrets
- The onboarding flow validates the key against the tenancy endpoint before writing it to disk
- All communication with the CAST server uses HTTPS (TLS encrypted)
- Tenant isolation is enforced server-side via the `x-tenant-id` header
- The power package itself (`powers/cast-imaging-express/`) contains no secrets — only the workspace-level config does
- Write operations (tagging, views) require explicit user confirmation
- The agent must not expose full API keys in conversation output or error messages
- POWER.md and steering files must never contain actual API keys or tenant IDs

## Performance Considerations

- Graph queries execute server-side; local performance impact is minimal (network latency only)
- Paginated responses (100 items/page default) prevent overwhelming agent context
- Steering files are loaded on-demand (not all at once) to conserve agent context window
- For large transactions/data graphs, the agent should use `type_graph` focus before drilling to `nodes`/`links`
- `follow_up_tools` hints from responses guide efficient tool sequencing
- Server-side cache (`full_data_file`) avoids re-computation for repeated queries

## Dependencies

| Dependency | Type | Purpose |
|------------|------|---------|
| Kiro IDE | Runtime | Host environment providing MCP client, agent runtime, and power activation |
| MCP Protocol (streamable HTTP) | Protocol | Communication protocol between Kiro and the remote server |
| CAST Imaging Express Platform | External Service | Provides the structural code graph, quality data, and analysis capabilities |
| CAST Imaging Express API Key | Credential | Authentication for accessing tenant-specific data |
| HTTPS/TLS | Transport | Secure communication channel to the CAST server |
