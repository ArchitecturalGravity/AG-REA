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
path: "/.agents/"
children: []
---

# /.agents/AGENTS.md

## Node Orientation

### Overview
- Authored agent skills and plugin marketplace metadata.

### Frame
- Separate developer workflow skills from the distributable analyst skill.

### Inclusion
- Find skill sources under `/.agents/skills/`.

### Notes
- Use `/scripts/generate-skill-metadata.mjs` and `/scripts/generate-cursor-plugin-skill.mjs` for their generated consumers; do not edit generated copies as primary sources.
