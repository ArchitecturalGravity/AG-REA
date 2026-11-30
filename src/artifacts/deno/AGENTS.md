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
path: "/src/artifacts/deno/"
children: []
---

# /src/artifacts/deno/AGENTS.md

## Node Orientation

### Overview
- Static Deno compile carrier location, section framing and virtual-file occurrence facts.

### Frame
- Separate confirmed carrier identity from section decode success; unsupported member listings leave coverage unknown.

### Inclusion
- Use `DenoStandaloneLocation.ts` for Mach-O, ELF and PE carrier discovery and range identity.
- Use `DenoSectionLayout.ts` for bounded section tables, metadata and remote module ranges; `DenoVirtualFs.ts` owns virtual names, path fallbacks and stored regions.
- Inventory and extraction projection belong to `/src/artifacts/DenoStandaloneArtifactReader.ts`; symlink targets remain observations, not traversal instructions.

### Notes
- Use `/docs/deno-standalone.md` for supported layouts and admission allowances.
- Use `DenoSectionLayout.test.ts`, `DenoVirtualFs.test.ts` and `/tests/boundary/filesystem/denoStandaloneIntegration.test.ts` for layout and inventory regressions.
