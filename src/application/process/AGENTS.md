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
parent: "/src/application/AGENTS.md"
path: "/src/application/process/"
children: []
---

# /src/application/process/AGENTS.md

## Node Orientation

### Overview
- Shared process scenario preparation, session capture, Evidence construction and comparison.

### Frame
- A dry run resolves and admits inputs without launch; distinguish capture Evidence from comparison of authenticated records.

### Inclusion
- Use `ProcessScenarioPreparation.ts`, `ProcessSessionCapture.ts`, `ProcessEvidence.ts` and `ProcessComparisonService.ts` for the relevant operation.

### Notes
- Trace live capture ownership in `/src/process/capture/AGENTS.md` and trace semantics in `/src/domain/process/AGENTS.md`; see `/docs/guides/runtime/process-capture.md`.
