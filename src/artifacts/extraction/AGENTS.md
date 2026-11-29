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
parent: "/src/artifacts/AGENTS.md"
path: "/src/artifacts/extraction/"
children: []
---

# /src/artifacts/extraction/AGENTS.md

## Node Orientation

### Overview
- Materialization of regular inventory occurrences into an exclusively owned, initially absent output root.

### Frame
- Establish active-reader occurrence ownership before applying caller selection; nested container members require their own reader.

### Inclusion
- Use `/src/artifacts/extraction/ArtifactExtraction.ts` for admitted-source handoff, extraction, publication and cleanup.
- Use `/src/artifacts/extraction/ArtifactExtractionSelection.ts` for occurrence eligibility and requested-ID validation.

### Notes
- Reuse the retained inventory source from `/src/artifacts/inventory/AGENTS.md`; destination ownership and cleanup are in `/src/resources/SafeOutputTree.ts`.
- For CLI/MCP selection parity use `/tests/acceptance/artifactExtractionSelection.test.ts`.
