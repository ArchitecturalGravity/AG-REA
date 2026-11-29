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
parent: "/src/domain/AGENTS.md"
path: "/src/domain/firmware/"
children: []
---

# /src/domain/firmware/AGENTS.md

## Node Orientation

### Overview
- Firmware region and image facts, format-specific parsers, and inspection/extraction contracts.

### Frame
- Distinguish decoded ranges and coverage from external extractor reports, staging and publication.

### Inclusion
- Use `/src/domain/firmware/firmwareAnalysis.ts` for region/extraction schemas and `/src/domain/firmware/devicetreeParser.ts` or the format-specific reader for byte interpretation.

### Notes
- Engine reports and extraction lifecycle are in `/src/firmware/AGENTS.md`; artifact readers are under `/src/artifacts/AGENTS.md`.
