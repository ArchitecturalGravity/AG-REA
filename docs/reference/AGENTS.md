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
parent: "/docs/AGENTS.md"
path: "/docs/reference/"
children: []
---

# /docs/reference/AGENTS.md

## Node Orientation

### Overview
- Shared public contracts, limits, target failures and evidence semantics.

### Frame
- Reference pages own shared semantics; guides should link to them.

### Inclusion
- Resolve MCP contracts, identity, settings/recovery and reconstruction ledgers here.

### Notes
- Check the owning implementation before changing a contract claim.
