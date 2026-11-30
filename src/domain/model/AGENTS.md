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
path: "/src/domain/model/"
children: []
---

# /src/domain/model/AGENTS.md

## Node Orientation

### Overview
- Canonical model metadata, tensor declarations, Evidence identity and retained-query semantics.

### Frame
- Distinguish declared, derived and unknown storage facts; a bounded metadata preview does not establish complete array contents.
- Header-only and interrupted reads do not establish full-file identity.

### Inclusion
- Use `modelArtifact.ts` for source scope, typed metadata, tensor rows and coverage.
- Use `modelArtifactEvidence.ts` for canonical Evidence, scoped header identity and partial observations; `modelArtifactQuery.ts` defines selection and delivery without reducing retained observations.

### Notes
- Header decoding and resource lifetime belong to `/src/model/AGENTS.md`; shared admission is `/src/application/model/ModelArtifactService.ts` and retained projection is `/src/domain/analysisView/modelArtifactView.ts`.
