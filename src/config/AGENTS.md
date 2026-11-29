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
path: "/src/config/"
children: []
---

# /src/config/AGENTS.md

## Node Orientation

### Overview
- Runtime settings, limits and configuration admission.

### Frame
- Separate runtime settings, per-call controls and launch-only admission; do not turn delivery limits into refusals.

### Inclusion
- Use `analysisSettings.ts` for launch seed admission and `runtimeAnalysisSettings.ts` for accepted setting reads.
- The registered setting definitions are in `/src/domain/analysisSettingDefinitions.ts`.

### Notes
- Consult `/docs/reference/limits-and-recovery.md` before changing an effective limit.
