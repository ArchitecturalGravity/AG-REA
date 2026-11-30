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
parent: "/src/native/AGENTS.md"
path: "/src/native/hardening/"
children: []
---

# /src/native/hardening/AGENTS.md

## Node Orientation

### Overview
- Portable static ELF, PE and Mach-O hardening inspection over an admitted file.

### Frame
- Build-time declarations are not runtime enforcement or exploitability; preserve unknown and not-applicable states and per-image identity.

### Inclusion
- Use `BinaryHardeningProvider.ts` for stable-file identity, read allowance and format dispatch.
- Use `ElfHardening.ts`, `PeHardening.ts` and `MachoHardening.ts` for the respective format observations and derived rows; universal Mach-O slices retain separate image results.

### Notes
- Canonical states, properties and bounds are in `/src/domain/native/binaryHardening.ts`; shared operation admission is `/src/application/binaryDiagnostics/BinaryHardeningService.ts`.
- Use `BinaryHardeningParsers.test.ts` and `/scripts/verify-binary-hardening.mjs` for parser and public-operation verification.
