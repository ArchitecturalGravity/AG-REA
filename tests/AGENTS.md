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
path: "/tests/"
children: [
    "/tests/acceptance/AGENTS.md",
    "/tests/boundary/AGENTS.md",
    "/tests/composition/AGENTS.md",
    "/tests/conformance/AGENTS.md",
    "/tests/evaluation/AGENTS.md",
    "/tests/fixtures/AGENTS.md",
    "/tests/process-global/AGENTS.md",
    "/tests/support/AGENTS.md",
  ]
---

# /tests/AGENTS.md

## Node Orientation

### Overview
- Integration, conformance, acceptance, boundary and support tests.

### Frame
- Choose the narrowest test lane that proves the changed contract; source unit tests also live beside implementation.

### Inclusion
- Locate compiled workflow tests, boundary regressions, composition tests, fixtures and evaluation support in their scopes.

### Notes
- Use `/docs/development/testing.md` for test selection, `/scripts/lib/test-projects.mjs` for unique project ownership, and `/vitest.config.ts` for runner policy.
