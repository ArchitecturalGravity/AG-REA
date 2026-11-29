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
path: "/src/reference/"
children: []
---

# /src/reference/AGENTS.md

## Node Orientation

### Overview
- Reference source-tree admission, traversal and stable file observations.

### Frame
- Keep observed directory/file identity, exclusions and symlink handling distinct from downstream analysis of the selected sources.

### Inclusion
- Start with `ReferenceSourceReader.ts`, then its validation, entries, traversal and file helpers.

### Notes
- Trace owned resource admission through `/src/resources/AGENTS.md`; path revalidation is not portable descriptor-relative traversal.
