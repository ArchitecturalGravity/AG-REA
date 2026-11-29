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
parent: "/native/AGENTS.md"
path: "/native/windows/"
children: []
---

# /native/windows/AGENTS.md

## Node Orientation

### Overview
- Windows x64 Node-API addon source and artifact contract.

### Frame
- The loader admits only an artifact with verified manifest and compatible identity.

### Inclusion
- Use `/native/windows/README.md` for build, restore, filesystem and process boundaries; implementation is in `src/`.

### Notes
- Verify the addon and manifest together when native operations change.
