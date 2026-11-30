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
parent: "/src/javascript/AGENTS.md"
path: "/src/javascript/sourceMaps/"
children: []
---

# /src/javascript/sourceMaps/AGENTS.md

## Node Orientation

### Overview
- Explicit local source-map decoding, generated-position tracing and codec lifecycle.

### Frame
- Distinguish a validated mapping observation from browser collection; preserve equal-position candidates and the selected map identity.

### Inclusion
- Use `SourceMapDecoder.ts` for queued decoding and cleanup; `SourceMapCommand.ts` and `SourceMapCodecProcess.ts` own the bounded codec execution boundary.
- Use `TraceSourceMap.ts` for point mapping and equal-position candidates; format admission and shared decoding are in `/src/domain/sourceMapFormat.ts` and `/src/domain/decodedSourceMap.ts`.

### Notes
- The shared trace workflow is `/src/application/WebSourceLocationService.ts`; use the adjacent decoder, admission and command tests for provider regressions.
