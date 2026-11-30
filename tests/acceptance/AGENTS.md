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
parent: "/tests/AGENTS.md"
path: "/tests/acceptance/"
children: [
    "/tests/acceptance/setup/AGENTS.md",
  ]
---

# /tests/acceptance/AGENTS.md

## Node Orientation

### Overview
- Public compiled CLI/MCP workflow acceptance tests.

### Frame
- Exercise complete caller-facing operations rather than private implementation structure.

### Inclusion
- Find application, browser, process, provider, setup and tool workflows here.

### Notes
- Use focused compiled tests for the affected workflow.
