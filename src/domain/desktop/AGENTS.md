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
path: "/src/domain/desktop/"
children: []
---

# /src/domain/desktop/AGENTS.md

## Node Orientation

### Overview
- Desktop state, task, export and build-package models.

### Frame
- Distinguish captured state and task validation from generated build/export representations.

### Inclusion
- Locate `appTask.ts`, `appStateViews.ts`, `appBuild.ts` and `appExport.ts` by the changed representation.

### Notes
- Host execution and workflow ownership are in `/src/desktop/AGENTS.md` and `/src/application/desktop/AGENTS.md`.
