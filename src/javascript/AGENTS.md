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
node: branch
parent: "/src/AGENTS.md"
path: "/src/javascript/"
children: [
    "/src/javascript/analysis/AGENTS.md",
    "/src/javascript/sourceMaps/AGENTS.md",
  ]
---

# /src/javascript/AGENTS.md

## Node Orientation

### Overview
- JavaScript source analysis, recovery and source-map provider units.

### Frame
- Static source-derived facts, recovery outputs and source-map attribution are distinct.

### Inclusion
- Find analysis, Wakaru recovery and source-map decoding in their subdirectories.

### Notes
- Use `/src/application/javascript/AGENTS.md` for cross-layer orchestration.
