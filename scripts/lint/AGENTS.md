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
parent: "/scripts/AGENTS.md"
path: "/scripts/lint/"
children: []
---

# /scripts/lint/AGENTS.md

## Node Orientation

### Overview
- Custom lint rules and their supporting bindings.

### Frame
- Rules encode mechanically checkable source constraints; do not use them to replace semantic tests.

### Inclusion
- Locate rule implementations in `rules/` and their registration in this unit.

### Notes
- Use the lint commands in `/package.json` and related rule tests.
