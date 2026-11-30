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
parent: "/scripts/AGENTS.md"
path: "/scripts/verify/"
children: [
    "/scripts/verify/advertised-schemas/AGENTS.md",
  ]
---

# /scripts/verify/AGENTS.md

## Node Orientation

### Overview
- Reusable verification implementations and their format/client-specific lanes.

### Frame
- Distinguish source-level architecture checks, real-provider exercises and advertised-schema checks.

### Inclusion
- Resolve the runnable verifier from `/package.json`; follow its entry script under `/scripts/` to the implementation here.

### Notes
- Use `/docs/development/testing.md` to establish what each lane proves.
