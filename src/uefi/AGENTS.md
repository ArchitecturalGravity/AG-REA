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
path: "/src/uefi/"
children: []
---

# /src/uefi/AGENTS.md

## Node Orientation

### Overview
- UEFI firmware volume, FFS, section and firmware-variable readers and provider.

### Frame
- Separate format admission and artifact traversal from decoded firmware observations.

### Inclusion
- Use `UefiFormatProbe.ts`, `UefiArtifactReader.ts` and `UefiAnalysisProvider.ts`; artifact inventory consumes the declared reader boundary.

### Notes
- Resolve canonical request and result semantics in `/src/domain/uefi/uefiFirmwareAnalysis.ts` and public delivery in `/src/contracts/uefi/uefiToolContracts.ts`.
- Consult `/docs/guides/firmware/firmware-analysis.md` for the public workflow; preserve examined coverage and limitations.
