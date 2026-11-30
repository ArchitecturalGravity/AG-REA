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
path: "/src/ida/"
children: []
---

# /src/ida/AGENTS.md

## Node Orientation

### Overview
- IDA provider and MCP connection, admission and result projection.

### Frame
- Distinguish attached GUI database identity from read-only analysis requests.

### Inclusion
- Locate the provider, doctor and connection owner here.

### Notes
- Use `/docs/providers/ida-provider.md` for supported operations; resolve the read-only Python query producer in `/bridge/ida/hexrays_queries.py`.
