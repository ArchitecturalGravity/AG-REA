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
path: "/src/native/"
children: [
    "/src/native/apple/AGENTS.md",
    "/src/native/elf/AGENTS.md",
    "/src/native/hardening/AGENTS.md",
    "/src/native/pe/AGENTS.md",
    "/src/native/pwntools/AGENTS.md",
  ]
---

# /src/native/AGENTS.md

## Node Orientation

### Overview
- Native binary analysis providers and format-specific metadata readers.

### Frame
- Separate format facts, provider observation and application-level binary workflow.

### Inclusion
- Find format, architecture, metadata and specialized reader families in their subdirectories.

### Notes
- Use `/docs/guides/native/native-investigation.md` and the more specific format guides as needed.
