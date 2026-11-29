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
path: "/.github/"
children: [
    "/.github/workflows/AGENTS.md",
  ]
---

# /.github/AGENTS.md

## Node Orientation

### Overview
- GitHub Actions, composite actions, issue forms and review ownership.

### Frame
- Treat workflow definitions and reusable actions as executable build and release authority.

### Inclusion
- Resolve review ownership in `/.github/CODEOWNERS`.

### Notes
- For release gates and verification scope consult `/docs/development/releasing.md` and `/docs/development/testing.md`.
