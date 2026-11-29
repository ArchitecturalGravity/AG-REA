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
parent: "/AGENTS.md"
path: "/third_party/"
children: []
---

# /third_party/AGENTS.md

## Node Orientation

### Overview
- Pinned upstream engine sources, gitlinks and license/provenance records.

### Frame
- An upstream identity is not interchangeable with a caller-supplied executable reporting the same version.

### Inclusion
- Use `/third_party/README.md` and `/.gitmodules` to locate source identities and REA integration owners.

### Notes
- Gitlinks are repository boundaries; upstream contents are not in this target tree.
