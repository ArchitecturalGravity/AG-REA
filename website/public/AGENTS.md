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
path: "/website/public/"
children: []
---

# /website/public/AGENTS.md

## Node Orientation

### Overview
- Authored website pages, shared assets and public examples.

### Frame
- Page content, shared template regions and runnable example fixtures have distinct owners.

### Inclusion
- Find product pages, guides, blog and showcase HTML, example apps and assets here.

### Notes
- Use `/website/templates/AGENTS.md` for shared regions and `/website/evidence/AGENTS.md` for case-study claims.
