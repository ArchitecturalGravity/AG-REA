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
path: "/src/il2cpp/"
children: []
---

# /src/il2cpp/AGENTS.md

## Node Orientation

### Overview
- Static Unity IL2CPP metadata decoding, optional native linking and Ghidra seed publication.

### Frame
- Distinguish decoded metadata from native-link observations and inferred registration candidates; an unresolved method pointer is not proof of an absent body.

### Inclusion
- Use `Il2cppMetadataProvider.ts` and `Il2cppMetadataAdmission.ts` for snapshot and report admission; `Il2cppMetadataFile.ts`, `Il2cppMetadataSectionTable.ts` and `Il2cppMetadataV108.ts` own metadata layout interpretation.
- Use `Il2cppBinaryFile.ts` and its image, registration, type and generic helpers for optional native linkage.
- Use `Il2cppGhidraSeeds.ts` for seed derivation and `Il2cppGhidraSeedWriter.ts` for explicit create-only output.

### Notes
- Shared request validation and retained delivery are in `/src/application/il2cpp/Il2cppMetadataService.ts`.
- Use `/tests/boundary/il2cpp/` for metadata extent, binary linkage and seed regressions.
