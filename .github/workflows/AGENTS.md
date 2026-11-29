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
parent: "/.github/AGENTS.md"
path: "/.github/workflows/"
children: []
---

# /.github/workflows/AGENTS.md

## Node Orientation

### Overview
- CI, real-provider lanes, release and website publishing workflows.

### Frame
- Distinguish ordinary change checks, release qualification and publication; use the workflow's own job conditions.

### Inclusion
- Locate workflow triggers, permissions, reusable calls and artifact handoffs here.

### Notes
- Review the release guide before changing release state or recovery behavior.
