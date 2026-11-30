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
node: branch
parent: "/src/AGENTS.md"
path: "/src/contracts/"
children: [
    "/src/contracts/catalog/AGENTS.md",
  ]
---

# /src/contracts/AGENTS.md

## Node Orientation

### Overview
- Canonical tool inputs, results and advertised schemas.

### Frame
- Differentiate canonical validation from client-facing advertisement and catalog metadata.

### Inclusion
- Locate named operation contracts and domain-specific schemas; catalog identity/discovery is under `catalog/`.

### Notes
- Check `/docs/reference/mcp-contracts.md` and advertised-schema verification when changing the public surface.
