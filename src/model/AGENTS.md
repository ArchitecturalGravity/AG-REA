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
path: "/src/model/"
children: []
---

# /src/model/AGENTS.md

## Node Orientation

### Overview
- Offline GGUF and safetensors metadata and tensor-directory inspection.

### Frame
- Header identity is not full-file identity; declared tensor types and extents do not establish ambiguous storage layouts or inference behavior.

### Inclusion
- Use `ModelArtifactProvider.ts` for admitted-file lifetime, header/full hashing and partial Evidence; `ModelHeaderReader.ts` owns proven header extents and bounded reads.
- Use `GgufHeader.ts` and `SafetensorsHeader.ts` for format interpretation; `ModelTensorTypes.ts` owns type/layout ambiguity and `ModelFormat.ts` format bounds.

### Notes
- Canonical Evidence is `/src/domain/model/modelArtifactEvidence.ts`; shared input/result admission is `/src/application/model/ModelArtifactService.ts`.
- Use `/tests/boundary/model/` for format, partial-read and retained identity regressions.
