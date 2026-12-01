# ADR-004: One public, read-only MCP endpoint served by the same app

- **Status:** Accepted
- **Date:** 2026-12-01
- **Related Issue / Requirement:** MCP-01 – MCP-05

## Context

Students already ask AI assistants where to live. Turing Careers and DTU Compass expose public MCP tools; students should be able to add Turing Housing the same way, in one step and without login.

## Decision

`https://housing.turingcouncil.com/mcp`, Streamable HTTP, stateless, no auth, read-only tools that call the same `src/lib` functions as the pages and return `sources`, `verified_on` and `data_as_of`. No AI model calls on our side. Conventions match Careers' public tools (caps, cursors where needed, data_as_of, untrusted-input handling). The SDK version and protocol versions are pinned in the ADR-006 spike.

## Alternatives Considered

- **No MCP, only a JSON export:** simpler, but students' assistants wouldn't find or use it.
- **Separate MCP service:** a second deploy for no gain.

## Consequences

Every page feature should have a matching tool; tool descriptions are part of the product copy.

## Revisit Trigger

A V2 feature needs personal tools (then OAuth through the council Keycloak, as in Careers ADR-007).
