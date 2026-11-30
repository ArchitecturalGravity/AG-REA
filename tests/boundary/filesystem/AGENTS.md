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
path: "/tests/boundary/filesystem/"
children: []
---

# /tests/boundary/filesystem/AGENTS.md

## Node Orientation

### Overview
- File-backed input, format-reader and output ownership regressions.

### Frame
- Distinguish a selected path from the admitted object and its completed observation; verify retained ownership when finalization fails.

### Inclusion
- Use `artifactAdmittedIdentity.test.ts` for changed traversal identity and `artifactInventoryDescriptorCleanup.test.ts` for read/close/cancellation outcomes; select the existing format-specific regression for other cases.

### Notes
- Trace production ownership through `/src/filesystem/AGENTS.md` and `/src/resources/AGENTS.md`; this scope remains in the common `boundary` project.
