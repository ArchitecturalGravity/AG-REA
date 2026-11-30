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
node: branch
parent: "/tests/AGENTS.md"
path: "/tests/boundary/"
children: [
    "/tests/boundary/cli/AGENTS.md",
    "/tests/boundary/filesystem/AGENTS.md",
    "/tests/boundary/mcp/AGENTS.md",
    "/tests/boundary/process/AGENTS.md",
    "/tests/boundary/providers/AGENTS.md",
  ]
---

# /tests/boundary/AGENTS.md

## Node Orientation

### Overview
- Production boundary regressions and adapter-specific tests.

### Frame
- Preserve failure, ownership, cancellation and structured outcome coverage at the relevant boundary.

### Inclusion
- CLI, MCP and process have dedicated test projects; filesystem and provider scopes organize tests within the common `boundary` project.

### Notes
- Process-global tests have a separate scope under `/tests/process-global/AGENTS.md`.
