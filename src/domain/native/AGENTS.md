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
path: "/src/domain/native/"
children: []
---

# /src/domain/native/AGENTS.md

## Node Orientation

### Overview
- Native address, instruction, function, comparison and format-evidence semantics.

### Frame
- Preserve address-space identity, observation spelling and the evidence basis of a match.

### Inclusion
- Use `nativeAddress.ts`, `functionInventory.ts`, `functionMatching.ts` and the relevant format or operation model.

### Notes
- Native workflow ownership is in `/src/application/native/AGENTS.md`; concrete readers and providers are in `/src/native/AGENTS.md`.
