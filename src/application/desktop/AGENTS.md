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
path: "/src/application/desktop/"
children: []
---

# /src/application/desktop/AGENTS.md

## Node Orientation

### Overview
- Desktop capture, state, export and build-computer workflows.

### Frame
- Separate workflow coordination from platform capture and computer ownership.

### Inclusion
- For ordinary capture, state and export use `DesktopApplicationCapture.ts`, `DesktopApplicationState.ts` and `DesktopApplicationExport.ts`.
- For build-computer changes start with `DesktopBuildComputers.ts`, `DesktopBuildCapture.ts`, `DesktopBuildWitness.ts` or `DesktopBuildSolves.ts` by operation; host operations live in `/src/desktop/AGENTS.md`.

### Notes
- Use the desktop documentation through `/docs/README.md` to resolve the operation contract.
