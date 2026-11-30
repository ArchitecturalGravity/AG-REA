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
path: "/src/artifacts/nodeSea/"
children: []
---

# /src/artifacts/nodeSea/AGENTS.md

## Node Orientation

### Overview
- Static Node.js SEA carrier discovery, blob decoding and runtime-role declarations.

### Frame
- Keep native carrier offsets distinct from blob-relative offsets and exact declared asset keys distinct from normalized inventory paths; fuse observations do not establish runtime activation.

### Inclusion
- Use `NodeSeaLocation.ts` for carrier range selection and fuse scanning, and `NodeSeaBlob.ts` for flags, code path, asset and opaque snapshot/cache ranges.
- Admission and inventory projection are in `NodeSeaAdmission.ts` and `/src/artifacts/NodeSeaArtifactReader.ts`; the reader reuses an admitted decode only under matching limits.

### Notes
- Use `/docs/node-sea.md` for supported layouts and extraction semantics.
- Use `NodeSeaBlob.test.ts`, `NodeSeaHashWork.test.ts` and `/tests/acceptance/artifactComparisonNodeSea.test.ts` for decoding, bounded hash work and runtime-key comparison.
