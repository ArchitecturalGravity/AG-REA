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
path: "/src/application/sqlite/"
children: []
---

# /src/application/sqlite/AGENTS.md

## Node Orientation

### Overview
- Shared SQLite inspection request, runtime capability and Evidence validation.

### Frame
- Capability discovery does not open a database; validate returned observations against the selected source, schema scope and inspection parameters.

### Inclusion
- Use `SqliteDatabaseCapability.ts` for runtime availability and `SqliteDatabaseService.ts` for input and returned Evidence validation.
- Canonical request/result semantics are in `/src/domain/sqlite/sqliteDatabase.ts`.

### Notes
- Source acquisition and worker execution belong to `/src/sqlite/AGENTS.md`; use the adjacent capability and service tests for application-level regressions.
