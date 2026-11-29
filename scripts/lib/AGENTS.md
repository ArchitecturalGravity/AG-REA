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
path: "/scripts/lib/"
children: []
---

# /scripts/lib/AGENTS.md

## Node Orientation

### Overview
- Shared build, verifier, packaging and maintenance helpers.

### Frame
- Use the existing command and result owners rather than duplicate process or artifact logic.

### Inclusion
- Module boundary declarations are in `/scripts/lib/module-layers.mjs`; associated enforcement entry point is `/scripts/verify-module-boundaries.mjs`.

### Notes
- Check JavaScript verification imports and JSDoc types against `/tsconfig.scripts.json`.
