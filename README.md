# mcp-sdk

MCP SDK for the Doki Stack platform. Provides TypeScript and Python libraries for building custom MCP servers, plus a validation CLI for testing connectivity and schema compliance.

## Purpose

The MCP SDK enables the community and enterprise customers to build their own MCP servers that integrate with the Doki Stack platform. It provides tool registration helpers, JSON Schema validation, health endpoint patterns, and starter templates.

## Technology Stack

| Component | Technology |
|-----------|-----------|
| TypeScript SDK | npm: `@doki-stack/mcp-sdk` |
| Python SDK | PyPI: `doki-mcp-sdk` |
| Validation CLI | `npx @doki-stack/mcp-validate` |
| Templates | Starter repos for TypeScript and Python |

## What's Included

- **TypeScript SDK** — Tool registration, JSON Schema validation, health endpoint, Fastify plugin
- **Python SDK** — Tool registration, Pydantic validation, health endpoint, FastAPI integration
- **Validation CLI** — `npx @doki-stack/mcp-validate --url http://my-mcp:3000` tests connectivity, tool discovery, and schema validity
- **Starter Templates** — Scaffolds for new MCP server projects in TypeScript and Python

## Implementation Phase

**Phase 2** — Built after MCP servers are stable, extracted from common patterns.

## License

Apache License 2.0 — see [LICENSE](LICENSE)
