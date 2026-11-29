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
path: "/src/application/apiContract/"
children: []
---

# /src/application/apiContract/AGENTS.md

## Node Orientation

### Overview
- Offline OpenAPI JSON and GraphQL SDL import, admission and Evidence construction.

### Frame
- Distinguish verified local source snapshots, parser admission and retained facts from declared API behavior; GraphQL schema and operations are independently read.

### Inclusion
- Start with `ApiContractService.ts`, `ApiContractRead.ts`, `ApiContractTraversal.ts` or `GraphqlContractImport.ts` for the affected import stage.

### Notes
- Resolve interpretation in `/src/domain/apiContract/AGENTS.md`; retained projections do not reopen the source.
