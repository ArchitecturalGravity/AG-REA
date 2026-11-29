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
path: "/src/firmware/"
children: []
---

# /src/firmware/AGENTS.md

## Node Orientation

### Overview
- Firmware command/report integration and devicetree provider.

### Frame
- Distinguish external extractor reports from local parsed format facts.

### Inclusion
- Find command, provider, release identity and report handling here; byte-format semantics are in `/src/domain/firmware/AGENTS.md` and artifact readers in `/src/artifacts/AGENTS.md`.

### Notes
- Use `/docs/guides/firmware/firmware-analysis.md` for engine prerequisites and coverage.
