# Requirements Document

## Introduction

This document defines the requirements for the CAST Imaging Express Kiro Power — a self-contained package that connects Kiro's AI-assisted development environment to the CAST Imaging Express software intelligence platform via its MCP server. The power enables developers to query a structural code graph (objects, relationships, transactions, data flows, quality insights) directly from Kiro conversations. These requirements are derived from the high-level design document.

## Glossary

- **MCP**: Model Context Protocol — the communication protocol between Kiro and external tool servers
- **v1 Surface**: The current MCP server API exposing direct, purpose-built tools (e.g., `all_applications`, `objects`, `transactions`)
- **v2 Surface**: The future MCP server API using meta-tools (`run_text2graph_function`, `get_text2graph_function_syntax`)
- **Onboarding Flow**: The interactive setup process that collects API key, validates it, discovers tenants, and writes MCP configuration
- **Steering File**: A markdown document providing workflow guidance that the agent loads on-demand
- **Object**: A code element in the structural graph (class, method, field, table, etc.)
- **Transaction**: An API/UI endpoint representing an end-to-end execution flow
- **Data Graph**: A data entity interaction network showing how data flows between objects

## Requirements

### Requirement 1: Power Package Structure
**User Story:** As a Kiro developer, I want the power to follow a standard package structure so that Kiro can discover and activate it correctly.

#### Acceptance Criteria
1. The power is packaged as `powers/cast-imaging-express/` containing `mcp.json`, `POWER.md`, and `steering/` directory
2. `POWER.md` contains sections: Overview, Onboarding, Compatibility Check, Available Tools by Category, Quick Start Workflows, Steering File Index
3. All steering files referenced in POWER.md exist in the `steering/` directory and are valid Markdown

### Requirement 2: Interactive Onboarding Flow
**User Story:** As a new user, I want the power to guide me through setup so that I can connect to my CAST Imaging Express account without manual configuration.

#### Acceptance Criteria
1. On first activation (no `.kiro/settings/mcp.json` with `CASTImaging` entry), the agent asks the user for their API key
2. If the user doesn't have an API key, the agent recommends getting a trial one from https://www.castsoftware.com/cast-imaging-trial
3. The agent validates the key by calling `https://castimaging.io/api/auth/user/tenancy`
4. On successful validation, the agent discovers available tenants from the response
5. If a single tenant is returned, the agent SHALL immediately persist the config with only `x-api-key` without deferring to a later step
6. If multiple tenants are returned, the agent presents the list and asks user to select before writing config
7. The generated config hard-codes values directly (no `${input:...}` or `${ENV_VAR}` patterns)
8. If validation fails (HTTP 401 or non-2xx), the agent informs user and re-prompts

### Requirement 3: API Surface Compatibility Check
**User Story:** As a developer, I want the power to detect incompatible server versions so that I'm warned before receiving incorrect guidance.

#### Acceptance Criteria
1. On activation, the agent checks for v1 fingerprint tools: `all_applications`, `objects`, `object_details`, `transactions`, `transaction_details`, `quality_insights`, `stats`
2. If v1 tools are present AND the agent has been activated, the power proceeds normally; if v1 tools are present but the agent has not been activated, the system SHALL wait for activation before proceeding
3. If `run_text2graph_function` or `get_text2graph_function_syntax` are detected (v2 surface), a warning is issued stating expected vs found surface and that guidance may be unreliable
4. If neither fingerprint matches, a warning about unknown server version SHALL be issued regardless of agent activation status
5. The detection logic is documented in `steering/compatibility.md`

### Requirement 4: Application Discovery
**User Story:** As a developer, I want to browse available applications so that I can select the right one to analyze.

#### Acceptance Criteria
1. The power lists all applications via `all_applications`
2. The power lists user-owned applications via `my_applications` when asked
3. The power retrieves application statistics (LOC, elements, technologies) via `stats`
4. All subsequent tool calls use the exact `name` field from listings, never `displayName` or guesses

### Requirement 5: Object Search and Navigation
**User Story:** As a developer, I want to search for code objects by name, type, or path so that I can investigate specific components.

#### Acceptance Criteria
1. Objects can be searched using filters on `name`, `fullname`, `type`, `filepath`, `mangling`, `annotation`
2. Filter operators supported: `contains`, `equals`, `startswith`, `endswith`
3. When multiple objects match, a disambiguation list (id, name, type, fullname, filepath) SHALL be presented to the user; the requirement is satisfied when the list is displayed
4. Object details support focuses: `intra`, `inward`, `outward`, `testing`, `code`, `insights`, `documents`, `endpoints`
5. Object relationships between multiple IDs can be retrieved
6. Object type profiling shows technology mix and complexity distribution

### Requirement 6: Transaction Analysis
**User Story:** As a developer, I want to explore transactions so that I understand end-to-end execution flows and their dependencies.

#### Acceptance Criteria
1. Transactions can be listed with optional name/type filters
2. Transaction details support focuses: `complexity`, `insights`, `callers`, `callees`, `nodes`, `links`, `graph`, `type_graph`, `complexity_graph`, `documents`, `summary`
3. Transactions flowing through a specific object can be identified via `transactions_using_object`
4. Transaction profiling is available via `transaction_profiles`

### Requirement 7: Data Graph Analysis
**User Story:** As a developer, I want to explore data entity interaction networks so that I understand how data flows through the system.

#### Acceptance Criteria
1. Data graphs can be listed with optional filters
2. Data graph details support focuses: `complexity`, `insights`, `nodes`, `links`, `graph`, `type_graph`, `complexity_graph`, `documents`, `summary`
3. Data graphs involving a specific object can be identified via `data_graphs_involving_object`
4. Data graph profiling is available via `data_graph_profiles`

### Requirement 8: Path and Hierarchy Analysis
**User Story:** As a developer, I want to find execution paths between objects so that I can trace call chains and understand component relationships.

#### Acceptance Criteria
1. Pathfinder mode finds execution paths between two objects (requires source and target IDs)
2. Hierarchy mode explores structure around a single object (requires source ID only)
3. Object names are resolved to IDs before calling pathfinder/hierarchy tools
4. Parameters `call_type`, `hops`, `external`, `main_objects_only` are supported

### Requirement 9: Architecture Graph Exploration
**User Story:** As a developer, I want to explore the application architecture at various abstraction levels so that I can understand the structural organization.

#### Acceptance Criteria
1. Architectural graphs are available at levels: `layer`, `component`, `sub-component`, `technology-category`, `element-type`
2. Both `nodes` and `links` modes are supported
3. Focused views filtered by a specific area name are supported
4. Layout options are available: `spring`, `kamada_kawai`, `spectral`, `shell`, `none`

### Requirement 10: Quality and Security Analysis
**User Story:** As a developer, I want to investigate quality issues and security vulnerabilities so that I can prioritize remediation work.

#### Acceptance Criteria
1. Quality insights can be retrieved by nature: `cloud-detection-patterns`, `green-detection-patterns`, `cve`, `structural-flaws`, `iso-5055`
2. Violations can be drilled into with optional detailed file/line locations and code snippets
3. ISO 5055 characteristics and weaknesses can be explored
4. Cross-application quality overview is available

### Requirement 11: Source File and Database Analysis
**User Story:** As a developer, I want to explore source files and database structures so that I can understand code organization and data schemas.

#### Acceptance Criteria
1. Source files can be found by path substring match
2. Source file details support natures: `inventory`, `intra`, `inward`, `outward`, `testing`
3. Database tables can be listed and filtered by name
4. Table columns can be retrieved for a specific table

### Requirement 12: Tagging and Documentation
**User Story:** As a developer, I want to tag objects and attach notes so that I can organize findings and share context with my team.

#### Acceptance Criteria
1. Tags can be added/deleted on specific known object IDs
2. Bulk tagging by rule (filters, transaction membership, data graph membership) is supported
3. Bulk operations always preview first and require explicit user confirmation before execution
4. Documents (post-it notes) can be attached to objects and views

### Requirement 13: Views Management
**User Story:** As a developer, I want to create and manage saved views so that I can preserve useful object groupings for future reference.

#### Acceptance Criteria
1. Saved views can be listed, created, updated, and deleted
2. Ambiguous object names SHALL be disambiguated during any view operation (creation, update, or deletion), not only during view creation
3. View creation/deletion informs the user of what will change before proceeding

### Requirement 14: Pagination and Large Results
**User Story:** As a developer, I want the power to handle large result sets gracefully so that I never miss important data or get overwhelmed.

#### Acceptance Criteria
1. When `has_next` is true, the agent either paginates or discloses that more data exists
2. Partial results SHALL never be presented as complete without informing the user; explicit partial data disclosure is required even when the system is actively paginating through results
3. For very large datasets, the `full_data_file` metadata path is referenced

### Requirement 15: Security and Error Handling
**User Story:** As a developer, I want secure credential handling and clear error recovery so that my API keys are protected and issues are resolved quickly.

#### Acceptance Criteria
1. All MCP communication uses HTTPS exclusively
2. API keys SHALL never appear in POWER.md, steering files, conversation output, or any other power-generated artifacts
3. `.kiro/settings/mcp.json` is documented as needing `.gitignore` exclusion
4. On HTTP 401, the onboarding flow is re-triggered
5. On HTTP 403, tenants are re-queried and user selects a valid one
6. On network failure, user is informed with actionable suggestions
7. Write operations affecting multiple objects require explicit confirmation

### Requirement 16: Steering Files
**User Story:** As a Kiro agent, I need workflow guidance documents so that I can orchestrate multi-step analysis correctly for each domain.

#### Acceptance Criteria
1. `steering/compatibility.md` documents v1/v2 fingerprint logic and warning templates
2. `steering/impact-analysis.md` documents object search → callers → transactions → test targeting
3. `steering/application-profiling.md` documents profiling via stats, object_profiles, architectural_graph
4. `steering/transaction-workflows.md` documents transaction discovery, drill-down, profiling
5. `steering/quality-remediation.md` documents quality insights, violations, ISO-5055 workflows
6. `steering/architecture-analysis.md` documents architectural graph exploration patterns
7. `steering/object-navigation.md` documents object search, filters, relationship traversal
8. `steering/large-results.md` documents pagination handling and large dataset strategies
9. `steering/tagging-views.md` documents tag management and view CRUD workflows
