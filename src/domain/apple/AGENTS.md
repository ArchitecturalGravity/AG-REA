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
path: "/src/domain/apple/"
children: []
---

# /src/domain/apple/AGENTS.md

## Node Orientation

### Overview
- Mach-O container and image selection, bundle/resource identity, property-list and archive semantics, and derived Apple graphs.

### Frame
- Distinguish caller-selected images or resources from malformed, truncated or changed input; retain the source basis of decoded facts.

### Inclusion
- Start with `appleApplication.ts` for authenticated inventory projection; runtime-family hints and bridge candidates do not establish runtime calls.
- Use `machoImageSelection.ts` for image selection, `dylibResolution.ts` for static load resolution, or `interfaceBuilderGraph.ts` for resource graph projection.

### Notes
- Resource-backed decoding is in `/src/artifacts/apple/AGENTS.md`; native investigation readers are under `/src/native/AGENTS.md`.
