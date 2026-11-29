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
parent: "/src/process/AGENTS.md"
path: "/src/process/capture/"
children: []
---

# /src/process/capture/AGENTS.md

## Node Orientation

### Overview
- Process capture harness, sampling, terminal observations, filesystem effects and capture finalization.

### Frame
- Distinguish recorded observations from the ownership and cleanup of the executed process and capture resources.

### Inclusion
- Use `ProcessHarness.ts`, `ProcessCaptureLifecycle.ts` and `ProcessCaptureRead.ts` to trace capture execution, completion and reads.

### Notes
- Capture schema and comparison semantics are in `/src/domain/process/AGENTS.md`; consult `/docs/guides/runtime/process-capture.md` and the applicable lifecycle tests.
