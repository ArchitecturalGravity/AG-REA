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
parent: "/AGENTS.md"
path: "/native/"
children: [
    "/native/windows/AGENTS.md",
  ]
---

# /native/AGENTS.md

## Node Orientation

### Overview
- Platform-native build sources; distinct from TypeScript native-binary analysis.

### Frame
- Locate the Windows addon implementation and its build contract under `windows/`.

### Inclusion
- Use the native loader and capability boundary in `/src/windows/AGENTS.md` for runtime integration.

### Notes
- Do not treat a generated artifact as source.
