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
parent: "/src/AGENTS.md"
path: "/src/main/"
children: []
---

# /src/main/AGENTS.md

## Node Orientation

### Overview
- Runtime startup and owned server lifecycle.

### Frame
- Separate eager and deferred startup from transport-specific operation behavior.

### Inclusion
- Locate owned MCP servers and startup input/runtime assembly here, plus the repository entry `/src/main.ts`.

### Notes
- Trace startup admission and cleanup through `/src/server/AGENTS.md` and `/src/composition/AGENTS.md`.
