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
parent: "/src/domain/AGENTS.md"
path: "/src/domain/process/"
children: []
---

# /src/domain/process/AGENTS.md

## Node Orientation

### Overview
- Process capture, scenario, comparison and trace specification models.

### Frame
- Distinguish captured observations from declared trace constraints and derived verdicts; unknown coverage does not establish equivalence.

### Inclusion
- Use `/src/domain/process/processCaptureParsing.ts`, `/src/domain/process/processTraceSpecification.ts` and `/src/domain/process/processTraceComparison.ts`; comparison Evidence resolution is in `/src/application/process/ProcessComparisonService.ts`.

### Notes
- Live process capture and resource ownership are in `/src/process/capture/AGENTS.md`; the public workflow is `/docs/guides/runtime/process-capture.md`.
