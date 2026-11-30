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
parent: "/AGENTS.md"
path: "/docs/"
children: [
    "/docs/development/AGENTS.md",
    "/docs/getting-started/AGENTS.md",
    "/docs/guides/AGENTS.md",
    "/docs/providers/AGENTS.md",
    "/docs/reference/AGENTS.md",
    "/docs/verification/AGENTS.md",
  ]
---

# /docs/AGENTS.md

## Node Orientation

### Overview
- Contributor documentation, analyst guides, reference contracts and verification records.

### Frame
- Use `/docs/README.md` as the product-documentation directory; distinguish canonical guides from dated evidence.

### Inclusion
- Physical documentation paths and public routes are separate; `/docs/.vitepress/documentation.ts` owns the categorized routes.

### Notes
- Agent context files under `/docs/AGENTS_files/` and `/docs/AGENTS.md` are not product guides.
