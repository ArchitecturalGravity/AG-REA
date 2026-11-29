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
path: "/bridge/"
children: [
    "/bridge/agentenv/AGENTS.md",
    "/bridge/ghidra/AGENTS.md",
  ]
---

# /bridge/AGENTS.md

## Node Orientation

### Overview
- Language-native integration sources used by provider adapters.

### Frame
- Bridge behavior and its consuming TypeScript transport form a producer/consumer boundary.

### Inclusion
- Locate engine-specific Java, Python and Swift sources here; use the corresponding `/src/AGENTS.md` unit and tests for adapter behavior.

### Notes
- Check package inclusion in `/package.json` when adding or renaming a bridge file.
