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
path: "/src/application/javascript/"
children: []
---

# /src/application/javascript/AGENTS.md

## Node Orientation

### Overview
- JavaScript application workflows across sources, artifacts and observations.

### Frame
- Separate application-level orchestration from source decoding and runtime capture.

### Inclusion
- Start with `JavaScriptApplicationService.ts` for static graph construction, `JavaScriptRuntimeReconciliationService.ts` for static/runtime Evidence reconciliation, or `JavaScriptApplicationWorkflowService.ts` for graph-derived traces and comparisons.
- Provider work is in `/src/javascript/AGENTS.md` and `/src/browser/AGENTS.md`; graph interpretation is in `/src/domain/javascript/AGENTS.md`.

### Notes
- Use `/docs/guides/javascript/javascript-application-workflows.md` for the public workflow.
