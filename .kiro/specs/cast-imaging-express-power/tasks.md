# Implementation Plan: CAST Imaging Express Kiro Power

## Overview

This plan implements the CAST Imaging Express Kiro Power from scratch, replacing the existing files that describe an outdated API surface (text2graph/meta-tool pattern) with documentation and steering targeting the actual v1 direct-tool surface. The implementation is primarily authoring markdown content (POWER.md, steering files) and a small mcp.json config.

## Tasks

- [x] 1. Create MCP configuration
  - [x] 1.1 Create `powers/cast-imaging-express/mcp.json` with CASTImaging server entry
    - Define `type: http`, url: `https://castimaging.io/imaging/mcp/`, placeholder `x-api-key` and `x-tenant-id` headers
    - Validate it is well-formed JSON conforming to Kiro power MCP schema
    - _Requirements: 1, 15_

- [x] 2. Write POWER.md documentation
  - [x] 2.1 Write Overview and Onboarding sections
    - Overview explains purpose and value proposition of the power
    - Onboarding documents interactive flow: ask for API key (recommend trial at https://www.castsoftware.com/cast-imaging-trial), validate via tenancy endpoint, discover tenants, write `.kiro/settings/mcp.json` with hard-coded values
    - Include single vs multi-tenant logic and .gitignore guidance
    - _Requirements: 1, 2, 15_

  - [x] 2.2 Write Compatibility Check section
    - Define v1 fingerprint tools (`all_applications`, `objects`, `object_details`, `transactions`, `transaction_details`, `quality_insights`, `stats`)
    - Define v2 fingerprint (`run_text2graph_function`, `get_text2graph_function_syntax`)
    - Include warning templates for incompatibility
    - _Requirements: 3_

  - [x] 2.3 Write Available Tools by Category section
    - Document all 30+ tools organized by category (Discovery, Architecture, Transactions, Data Graphs, Objects, Paths, Quality, Source/Database, Packages, Cross-ref, Dependencies, Tagging, Views, Docs)
    - Include brief purpose, key parameters, and notable behaviors for each tool
    - _Requirements: 1, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13_

  - [x] 2.4 Write Quick Start Workflows and Steering File Index sections
    - Quick Start includes example workflows (app discovery, impact analysis, quality investigation, profiling)
    - Steering File Index lists each file with one-line summary
    - _Requirements: 1, 16_

- [x] 3. Checkpoint - Ensure POWER.md and mcp.json are complete
  - Ensure all sections are present and internally consistent, ask the user if questions arise.

- [x] 4. Create steering files — Core workflows
  - [x] 4.1 Create `steering/compatibility.md`
    - Document v1/v2 fingerprint logic, warning templates, graceful degradation guidance
    - _Requirements: 3, 16_

  - [x] 4.2 Create `steering/impact-analysis.md`
    - Multi-step workflow: search object → callers (inward) → callees (outward) → transactions_using_object → regression test targets
    - Include example sequences and disambiguation handling
    - _Requirements: 5, 6, 16_

  - [x] 4.3 Create `steering/application-profiling.md`
    - How to profile using `stats`, `object_profiles`, `architectural_graph`
    - Interpret stats, use follow_up_tools hints
    - _Requirements: 4, 9, 16_

  - [x] 4.4 Create `steering/transaction-workflows.md`
    - Transaction discovery, filtering, progressive drill-down (type_graph before nodes/links)
    - Detail focuses, cross-referencing with objects
    - _Requirements: 6, 14, 16_

  - [x] 4.5 Create `steering/quality-remediation.md`
    - Quality insight discovery by nature, violation drill-down with locations/code
    - ISO 5055 exploration, remediation prioritization
    - _Requirements: 10, 16_

- [x] 5. Create steering files — Navigation and analysis
  - [x] 5.1 Create `steering/architecture-analysis.md`
    - Level progression (layer → element-type), nodes vs links mode, area focus, layout options
    - _Requirements: 9, 16_

  - [x] 5.2 Create `steering/object-navigation.md`
    - Filter syntax and constraints, available fields/operators, detail focus types
    - Disambiguation workflow, relationships, pathfinder/hierarchy with ID resolution
    - _Requirements: 5, 8, 16_

  - [x] 5.3 Create `steering/large-results.md`
    - Pagination metadata, disclosure strategy, progressive loading
    - type_graph-first approach, full_data_file usage
    - _Requirements: 14, 16_

  - [x] 5.4 Create `steering/tagging-views.md`
    - Individual tag management, bulk tagging with preview-before-execute
    - View CRUD with ID resolution, document attachment, user confirmation requirements
    - _Requirements: 12, 13, 15, 16_

- [x] 6. Checkpoint - Ensure all steering files are complete
  - Ensure all 9 steering files exist and are internally consistent, ask the user if questions arise.

- [x] 7. Cleanup and verification
  - [x] 7.1 Remove old steering files and verify package completeness
    - Remove obsolete files (`coupling-topology.md`, `functions-reference.md`, `id-strategy.md`, `large-scope.md`, `prompt-workflows.md`, `reporting.md`, `schema-reference.md`, `swe-playbook.md`)
    - Verify all 9 new steering files exist, POWER.md references match, and package is complete
    - _Requirements: 1, 16_

## Notes

- Tasks 2.1–2.4 build up `POWER.md` incrementally — each adds a section
- Tasks 4.1–4.5 and 5.1–5.4 (steering files) are independent and can be parallelized
- Task 7.1 is the final cleanup/verification step
- The existing old steering files are left in place until task 7.1 to avoid breaking anything mid-implementation
- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1"] },
    { "id": 1, "tasks": ["2.1", "4.1", "4.2", "4.3", "4.4", "4.5", "5.1", "5.2", "5.3", "5.4"] },
    { "id": 2, "tasks": ["2.2", "2.3"] },
    { "id": 3, "tasks": ["2.4"] },
    { "id": 4, "tasks": ["7.1"] }
  ]
}
```
