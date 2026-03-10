# mcp-sdk — High-Level Design

## Overview

The MCP SDK makes it easy for developers to build custom MCP servers that integrate with the Doki Stack platform. It handles the boilerplate of tool registration, schema validation, and health checks.

## Architecture

```
mcp-sdk/
├── typescript/
│   ├── src/
│   │   ├── index.ts           # Re-exports
│   │   ├── tool.ts            # Tool registration helpers
│   │   ├── schema.ts          # JSON Schema validation
│   │   ├── health.ts          # Health endpoint factory
│   │   └── types.ts           # MCP protocol types
│   ├── package.json
│   └── tsconfig.json
├── python/
│   ├── src/
│   │   └── doki_mcp_sdk/
│   │       ├── __init__.py
│   │       ├── tool.py
│   │       ├── schema.py
│   │       ├── health.py
│   │       └── types.py
│   └── pyproject.toml
├── cli/
│   ├── src/
│   │   └── validate.ts        # Validation CLI
│   └── package.json
├── templates/
│   ├── typescript-starter/
│   └── python-starter/
└── README.md
```

## MCP Protocol Contract

Every MCP server must implement:
- `GET /health` — Returns 200 if healthy
- `POST /mcp/v1/tools/list` — Returns list of available tools with JSON Schema
- `POST /mcp/v1/tools/:toolName` — Invoke a tool with validated input

## Consumers

Anyone building a custom MCP server for integration with the platform.
