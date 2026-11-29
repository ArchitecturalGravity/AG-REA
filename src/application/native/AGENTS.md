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
path: "/src/application/native/"
children: []
---

# /src/application/native/AGENTS.md

## Node Orientation

### Overview
- Native API inspection, call routes, function matching and value/UI trace workflows.

### Frame
- Separate input Evidence resolution and admission from the domain's matching and trace semantics.

### Inclusion
- Start with `NativeFunctionMatchingService.ts`, `NativeApiInspection.ts` or `NativeValueTrace.ts` for the requested operation.

### Notes
- Resolve matching and address semantics in `/src/domain/native/AGENTS.md`; consult `/docs/native-function-matching.md` for the matching workflow.
