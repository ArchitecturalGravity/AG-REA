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
path: "/scripts/"
children: [
    "/scripts/ci/AGENTS.md",
    "/scripts/fixtures/AGENTS.md",
    "/scripts/lib/AGENTS.md",
    "/scripts/lint/AGENTS.md",
    "/scripts/verify/AGENTS.md",
  ]
---

# /scripts/AGENTS.md

## Node Orientation

### Overview
- Build, package, generation, verification and maintenance entry points.

### Frame
- Resolve runnable commands in `/package.json`; shared script owners live in `lib/`.

### Inclusion
- Keep orchestration, fixtures, lint rules and verification logic at their respective owners.

### Notes
- Use the development testing and release guides for the applicable checks.
