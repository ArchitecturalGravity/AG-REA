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
path: "/src/server/"
children: []
---

# /src/server/AGENTS.md

## Node Orientation

### Overview
- MCP tool and prompt registration, request handling and transport delivery.

### Frame
- Bind named contracts to handlers; distinguish canonical results from advertised schemas and delivery projection.

### Inclusion
- Find registration, session lifecycle, tool result encoding, retained evidence and catalog discovery here.

### Notes
- Use `/src/contracts/AGENTS.md` for schema ownership and `/src/application/AGENTS.md` for shared behavior.
