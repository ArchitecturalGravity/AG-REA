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
parent: "/tests/acceptance/AGENTS.md"
path: "/tests/acceptance/setup/"
children: []
---

# /tests/acceptance/setup/AGENTS.md

## Node Orientation

### Overview
- Compiled CLI acceptance coverage for client setup, registration, launch diagnostics and skill recovery.

### Frame
- Separate reviewed planning from applied changes; assert selected client paths, ownership and preservation of unrelated configuration.

### Inclusion
- Use `repeatedClientSetup.test.ts` for client selection/deduplication and preview versus apply behavior.
- Use `registrationOwnershipSetup.test.ts` for ownership and backup preservation, `selectedSkillSetup.test.ts` for selected skill preflight, and the relevant client-specific suite for configuration dialects.

### Notes
- Use `/tests/support/cli/cliFixture.ts` for test-owned invocations; this scope remains in the `acceptance` project.
