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
path: "/src/application/investigation/"
children: []
---

# /src/application/investigation/AGENTS.md

## Node Orientation

### Overview
- Investigation records, evidence ledger, workflow execution and residual unknowns.

### Frame
- Separate authenticated evidence identity, local display metadata and unresolved questions.

### Inclusion
- Locate `EvidenceLedger.ts`, `InvestigationRecords.ts` and `InvestigationRetention.ts` for record/import and retention ownership.

### Notes
- Trace Evidence and residual-unknown semantics to `/src/domain/AGENTS.md`; analysis projections have a separate owner.
