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
parent: "/src/javascript/AGENTS.md"
path: "/src/javascript/analysis/"
children: []
---

# /src/javascript/analysis/AGENTS.md

## Node Orientation

### Overview
- Static JavaScript analysis and worker boundary.

### Frame
- Keep source analysis and its transferable result distinct from worker process management.

### Inclusion
- Find `JavaScriptSourceAnalysis.ts`, worker server and transfer representation here.

### Notes
- Worker construction is in `/src/composition/javascriptAnalysisWorkerProcess.ts`.
