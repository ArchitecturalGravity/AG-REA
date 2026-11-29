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
path: "/src/resources/"
children: []
---

# /src/resources/AGENTS.md

## Node Orientation

### Overview
- Shared provider toolkit for stable reads, resource scopes and cleanup leases.

### Frame
- Own file admission and resource lifetime at the toolkit boundary; consumers use its exported API.

### Inclusion
- Resolve stable artifact input and failure projection here; the declared external entry is `index.ts`.

### Notes
- Check downstream lifetime and late-cancellation behavior when changing ownership.
