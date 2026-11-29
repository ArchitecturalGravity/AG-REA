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
path: "/src/kuna/"
children: []
---

# /src/kuna/AGENTS.md

## Node Orientation

### Overview
- Kuna deep-analysis candidate, project cache and query/session integration.

### Frame
- Distinguish installation discovery, target admission and cached project identity from query results.

### Inclusion
- Locate `KunaProvider.ts`, `KunaProjectCache.ts` and `KunaSessionClient.ts` for construction, cache and session ownership.

### Notes
- Use `/docs/kuna-provider.md` for supported provider behavior and the matching verification lane.
