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
parent: "/tests/boundary/AGENTS.md"
path: "/tests/boundary/providers/"
children: []
---

# /tests/boundary/providers/AGENTS.md

## Node Orientation

### Overview
- Provider adapter, bridge protocol, session and command lifecycle regressions.

### Frame
- Distinguish provider results and failure attribution from actual engine capability; fixtures and injected faults have bounded verification scope.

### Inclusion
- Use `artifactReadCleanupRetry.test.ts` for provider-owned descriptor retry and `apktoolDecodeDeadline.test.ts` for command deadline and process-family settlement; select the relevant provider suite by operation.

### Notes
- Trace the concrete adapter through `/src/AGENTS.md` and construction through `/src/composition/AGENTS.md`; use the real-provider lane when making capability claims.
