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
path: "/tests/boundary/cli/"
children: []
---

# /tests/boundary/cli/AGENTS.md

## Node Orientation

### Overview
- Compiled CLI boundary tests: argument admission, command routing, output, and error delivery.

### Frame
- Distinguish shell argument/path normalization from operation facts and transport-independent behavior.

### Inclusion
- Use `/tests/support/cli/cliFixture.ts` for test-owned CLI invocations and parsed results; select the operation's existing regression by name.

### Notes
- The `cli-boundary` project reuses its immutable module graph; use the process-global lane for module mocks or process-wide mutation.
