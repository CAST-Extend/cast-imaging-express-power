# CAST Imaging Express — Kiro Power

A Kiro Power that connects developers to [CAST Imaging Express](https://castimaging.io) software intelligence via its MCP server. Enables structural code analysis, impact assessment, quality investigation, and architecture governance directly within Kiro.

## What It Does

This power gives Kiro access to the CAST Imaging Express graph — a structural model of your scanned applications including code objects, relationships, transactions, data flows, and quality insights. Use it to:

- Understand dependencies before making changes
- Assess impact and target regression tests
- Profile application structure and coupling
- Investigate quality hotspots and security findings
- Plan modernization and refactoring waves

## Installation

Install the power from the Kiro Powers panel. On first connection, you'll be prompted for your CAST Imaging Express API key.

## Structure

```
powers/cast-imaging-express/
├── mcp.json              # MCP server configuration (API key auth)
├── POWER.md              # Power documentation and tool reference
└── steering/
    ├── swe-playbook.md       # SWE workflows (impact, modernization, quality)
    ├── functions-reference.md # Full function catalog
    ├── schema-reference.md   # Graph schema (nodes, relationships, Cypher)
    ├── prompt-workflows.md   # MCP prompt templates
    ├── reporting.md          # download_url and preview_limit usage
    ├── large-scope.md        # Large transaction/data graph strategies
    ├── coupling-topology.md  # Coupling analysis and refactoring waves
    └── id-strategy.md        # element_id vs AipId vs Name patterns
```

## Prerequisites

- A CAST Imaging Express account with scanned applications
- An API key from your account settings

## Quick Start

After installation, ask Kiro:

> "Using CAST Imaging Express, list my applications"

Then explore with workflows like:

> "Show me the impact of changing the OrderService class in my-app"

> "What are the critical quality issues in my-app?"

> "Profile the transaction structure of my-app"

## Author

CAST Research Labs
