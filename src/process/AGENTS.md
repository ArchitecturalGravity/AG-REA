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
path: "/src/process/"
children: [
    "/src/process/capture/AGENTS.md",
  ]
---

# /src/process/AGENTS.md

## Node Orientation

### Overview
- Process supervision, command lifetime and capture infrastructure.

### Frame
- Establish ownership with the supervised identity and lifecycle rather than a PID alone.

### Inclusion
- Locate shared child-process launch, cancellation, cleanup and capture primitives here.

### Notes
- For platform-native ownership controls consult `/src/windows/AGENTS.md`.
