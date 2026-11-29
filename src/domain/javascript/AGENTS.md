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
path: "/src/domain/javascript/"
children: []
---

# /src/domain/javascript/AGENTS.md

## Node Orientation

### Overview
- JavaScript and Electron source-derived facts, application graphs, semantic graphs and comparison models.

### Frame
- Distinguish graph identity and recorded observations from derived relationships and source/runtime reconciliation.

### Inclusion
- Start with `javascriptApplicationAnalysis.ts`, `javascriptApplicationGraph.ts` or the corresponding semantic or comparison schema.

### Notes
- Locate operation orchestration in `/src/application/javascript/AGENTS.md` and source processing in `/src/javascript/AGENTS.md`.
