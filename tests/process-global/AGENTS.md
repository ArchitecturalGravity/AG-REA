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
parent: "/tests/AGENTS.md"
path: "/tests/process-global/"
children: []
---

# /tests/process-global/AGENTS.md

## Node Orientation

### Overview
- Tests requiring process-wide state or isolated lifecycle execution.

### Frame
- Keep global mutation, lifecycle and cleanup regressions isolated from ordinary concurrent tests.

### Inclusion
- Find process-global suites for cancellation, native resource ownership, runtime and configuration here.

### Notes
- Use the process-global project in `/vitest.config.ts`.
