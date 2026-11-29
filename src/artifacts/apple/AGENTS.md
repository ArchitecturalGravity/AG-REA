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
path: "/src/artifacts/apple/"
children: []
---

# /src/artifacts/apple/AGENTS.md

## Node Orientation

### Overview
- Apple package-associated asset, keyed-archive, nib and property-list readers.

### Frame
- Separate format interpretation and decode budgets from admitted source identity and resource ownership.

### Inclusion
- Locate `KeyedArchiveReader.ts`, `InterfaceBuilderAnalysis.ts` and `AppleAssetCatalogAnalysis.ts` for resource decoding.
- Use `DylibResolutionReader.ts` for file-backed static load resolution; shared Apple format semantics live in `/src/domain/apple/AGENTS.md`.

### Notes
- Consult `/docs/guides/apple/apple-application-analysis.md` for public workflow scope.
