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
path: "/tests/fixtures/"
children: []
---

# /tests/fixtures/AGENTS.md

## Node Orientation

### Overview
- Fixture source, test data and reusable fixture constructors.

### Frame
- Keep input facts and provenance distinct from expected behavior asserted by consuming tests.

### Inclusion
- Locate target-specific fixtures and shared fixture constructors here.

### Notes
- Use `/scripts/fixtures/AGENTS.md` for separate producers.
