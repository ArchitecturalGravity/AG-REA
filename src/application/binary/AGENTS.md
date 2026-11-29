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
path: "/src/application/binary/"
children: []
---

# /src/application/binary/AGENTS.md

## Node Orientation

### Overview
- Binary application workflows and their domain/port handoffs.

### Frame
- Distinguish binary operation orchestration from provider selection and concrete engine requests.

### Inclusion
- Locate binary-specific application files here; composition is `/src/composition/binary.ts`.
- `BundleResourceSession.ts` combines resource-operation clients; bundle root and executable selection are resolved in `/src/application/AppBundleExecutable.ts`.

### Notes
- Use the binary and native guides for the requested workflow's verified scope.
