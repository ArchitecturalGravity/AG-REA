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
parent: "/website/AGENTS.md"
path: "/website/templates/"
children: []
---

# /website/templates/AGENTS.md

## Node Orientation

### Overview
- Shared HTML page, header, footer, sharing and theme templates.

### Frame
- Template sources own the marked rendered regions, not individual page-body content.

### Inclusion
- Locate shared templates here; synchronize consumers through the website tooling.

### Notes
- Verify generated markup using the parent website maintenance workflow.
