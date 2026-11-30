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
path: "/src/artifacts/macosPkg/"
children: []
---

# /src/artifacts/macosPkg/AGENTS.md

## Node Orientation

### Overview
- Flat macOS installer XAR structure, nested cpio payloads and installer metadata.

### Frame
- Distinguish recorded checksums and signature declarations from verified identity; installer scripts are static observations and unsupported payloads retain explicit limitations.

### Inclusion
- Use `XarHeader.ts` and `XarToc.ts` for header, TOC XML and heap ranges; `XarInflate.ts` owns bounded member decoding.
- Use `InstallerXml.ts` for Distribution and PackageInfo facts and `CpioOdc.ts` for nested member inventory and compression classification.
- Reader orchestration, retained refusals and extraction are in `/src/artifacts/MacosPkgArtifactReader.ts`; shared limits are in `/src/domain/macosPkgFormat.ts`.

### Notes
- Use `/docs/macos-pkg.md` for supported payloads and budget semantics.
- Use `XarToc.test.ts`, `InstallerXml.test.ts`, `/src/artifacts/MacosPkgArtifactReader.boundaries.test.ts` and `/tests/acceptance/macosPkgCli.test.ts` for format and public-operation regressions.
