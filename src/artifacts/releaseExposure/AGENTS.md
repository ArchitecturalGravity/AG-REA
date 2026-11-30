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
path: "/src/artifacts/releaseExposure/"
children: []
---

# /src/artifacts/releaseExposure/AGENTS.md

## Node Orientation

### Overview
- Release-artifact member classification, bounded reads, occurrence attribution and text/source-map observations.

### Frame
- An unread, over-allowance or partially decoded member cannot establish absence of an exposure; distinguish stored member identity from decoded content and check status.

### Inclusion
- Use `memberIo.ts` for bounded reads and expected digest checks; `occurrencePaths.ts` resolves disk paths and extractable package ancestry.
- Use `memberClassification.ts`, `memberTextDecoding.ts` and `sourceMapDetection.ts` for classification and bounded text/map interpretation; `releaseExposureFailures.ts` projects read and admission failures.
- Scan orchestration and reader lifetime belong to `/src/artifacts/ReleaseExposureReader.ts`; report and check semantics are in `/src/domain/releaseExposure.ts`.

### Notes
- Use `/docs/release-exposure.md` for public scope and coverage.
- Use `/src/artifacts/ReleaseExposureReader.test.ts`, `/src/artifacts/ReleaseExposureReader.probeCleanup.test.ts` and `/tests/boundary/filesystem/releaseExposure.test.ts` for scan and cleanup regressions.
