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
parent: "/src/application/AGENTS.md"
path: "/src/application/reverse/"
children: []
---

# /src/application/reverse/AGENTS.md

## Node Orientation

### Overview
- Reverse-engineering application operations.

### Frame
- Separate workflow-level intent and evidence from the selected engine's request protocol.

### Inclusion
- Resolve reverse-analysis workflow behavior here and construction in `/src/composition/reverseEngineering.ts`.

### Notes
- Check caller-visible operation contracts in `/src/contracts/AGENTS.md`.
