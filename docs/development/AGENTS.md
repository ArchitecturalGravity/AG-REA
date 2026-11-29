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
path: "/docs/development/"
children: []
---

# /docs/development/AGENTS.md

## Node Orientation

### Overview
- Contributor workflows and verification guidance.

### Frame
- Consult the tool-design, testing, documentation, release or client-verification owner for the operation being changed.

### Inclusion
- Find normative development guidance here rather than duplicating it in implementation notes.

### Notes
- Use `/CONTRIBUTING.md` for contribution scope and review readiness.
