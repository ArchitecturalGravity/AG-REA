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
path: "/src/application/analysisView/"
children: []
---

# /src/application/analysisView/AGENTS.md

## Node Orientation

### Overview
- Application-level views over resolved Evidence and retained projections.

### Frame
- Distinguish source Evidence, projected views and retention; a projection does not replace the original record.

### Inclusion
- Use `AnalysisViewService.ts`, `evidenceFileSource.ts` and `AnalysisViewRetention.ts`; domain projection semantics live under `/src/domain/analysisView/AGENTS.md`.

### Notes
- For record ownership use `/src/application/investigation/AGENTS.md`; trace delivery through the relevant adapter.
