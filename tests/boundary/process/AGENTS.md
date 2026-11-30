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
parent: "/tests/boundary/AGENTS.md"
path: "/tests/boundary/process/"
children: []
---

# /tests/boundary/process/AGENTS.md

## Node Orientation

### Overview
- Built process-boundary regressions for child execution, cancellation, cleanup, and verifier lifetimes.

### Frame
- Separate observed process termination from successful cleanup and resource retirement.

### Inclusion
- Use `/tests/support/process/processFixture.ts` for test-owned child processes; trace production supervision in `/src/process/AGENTS.md` and verifier ownership in `/scripts/verify/AGENTS.md`.

### Notes
- The `process-boundary` project runs files serially because process-tree observations share host sampling resources.
