---
additional_context_file_types:
  atlas:
    file_name_pattern: "/docs/AGENTS_files/AGENTS.atlas.md"
    purpose: "Indexes available maps and routes"
    when_to_read: "Read when deciding which maps or routes are relevant to the task"
  map:
    file_name_pattern: "/docs/AGENTS_files/maps/AGENTS.map.<name>.md"
    purpose: "Points to context for one area, workflow, or concern"
    when_to_read: "Read when task matches the map name, area, workflow, or concern"
  route:
    file_name_pattern: "/docs/AGENTS_files/routes/AGENTS.route.<name>.md"
    purpose: "Defines an ordered traversal for context replay to rehydrate the agent's context to a prior state"
    when_to_read: "Read when task setup depends on reviewing context in a specific sequence"
node: leaf
parent: "/tests/boundary/AGENTS.md"
path: "/tests/boundary/mcp/"
children: []
---

# /tests/boundary/mcp/AGENTS.md

## Node Orientation

### Overview
- MCP boundary tests for negotiated SDK sessions, advertised schemas, operation results, and retained Evidence.

### Frame
- Distinguish canonical contract validation from what a connected client actually receives; exercise the selected delivery budget when that is the behavior under test.

### Inclusion
- Use `/tests/support/mcp/mcpFixture.ts` for in-memory SDK sessions and schema validation, or the appropriate transport fixture for transport-specific behavior.

### Notes
- The `mcp-boundary` project shares an immutable server graph; each test owns its session and teardown.
