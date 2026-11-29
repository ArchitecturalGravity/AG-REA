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
path: "/src/domain/analysisView/"
children: []
---

# /src/domain/analysisView/AGENTS.md

## Node Orientation

### Overview
- Domain projections over recorded Evidence and their result schemas.

### Frame
- Views retain parent identity, coverage, limitations and unknowns; projection is distinct from Evidence retention.

### Inclusion
- Start with `analysisView.ts`, `analysisViewBase.ts` and the relevant projector or `summarySchemas/` entry.
- For capture-derived environment projections, start with `environmentManifestView.ts` and `environmentCoverageView.ts`; state modeling lives in the `environmentState*` files.

### Notes
- Resolve admission and retained-view lifecycle in `/src/application/analysisView/AGENTS.md`.
