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
path: "/src/domain/managed/"
children: []
---

# /src/domain/managed/AGENTS.md

## Node Orientation

### Overview
- Managed metadata, member identity, comparison, application graph and reconstruction semantics.

### Frame
- Distinguish admitted metadata and partial parse issues from derived comparisons and graphs; preserve unresolved definitions and source Evidence.

### Inclusion
- Start with `/src/domain/managed/managedMetadataInventory.ts`, `/src/domain/managed/managedMemberComparison.ts`, `/src/domain/managed/managedApplicationGraph.ts` or `/src/domain/managed/managedReconstruction.ts`.

### Notes
- Static assembly inspection is in `/src/dotnet/AGENTS.md`; shared managed workflow orchestration is under `/src/application/managed/AGENTS.md`.
