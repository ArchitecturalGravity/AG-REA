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
path: "/src/sqlite/"
children: []
---

# /src/sqlite/AGENTS.md

## Node Orientation

### Overview
- SQLite database and WAL acquisition, worker inspection and provider lifetime.

### Frame
- Completed individual source reads do not establish a consistent database/WAL pair; distinguish acquisition limits from worker inspection and delivery bounds.

### Inclusion
- Use `SqliteDatabaseSnapshot.ts` for paired source identity and private snapshot acquisition.
- Use `SqliteDatabaseInspection.ts` and `SqliteDatabaseLimits.ts` for schema/row inspection and native SQLite limits; `SqliteDatabaseWorkerExecution.ts` owns worker replies and command finalization.
- Use `SqliteDatabaseProvider.ts` for provider orchestration, cleanup and result evidence.

### Notes
- Resolve caller admission and result validation in `/src/application/sqlite/AGENTS.md`; use `SqliteDatabaseSnapshotLimits.test.ts` and the existing failure tests for local regressions.
