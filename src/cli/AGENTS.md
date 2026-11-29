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
parent: "/src/AGENTS.md"
path: "/src/cli/"
children: []
---

# /src/cli/AGENTS.md

## Node Orientation

### Overview
- Command registration, argument parsing and CLI delivery.

### Frame
- Keep shell-facing representation separate from canonical operation contracts and shared execution.

### Inclusion
- Find command handlers and Evidence output options in this unit and root CLI entry files.

### Notes
- Check the matching server operation for parity of facts, failures and caller choices.
