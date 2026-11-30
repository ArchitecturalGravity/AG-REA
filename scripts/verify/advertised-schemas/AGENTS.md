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
parent: "/scripts/verify/AGENTS.md"
path: "/scripts/verify/advertised-schemas/"
children: []
---

# /scripts/verify/advertised-schemas/AGENTS.md

## Node Orientation

### Overview
- Client/gateway schema and regular-expression compatibility checks and recorded per-tool summaries.

### Frame
- Verify actual advertised listings, not just source schemas; an unavailable engine is not a passing check.

### Inclusion
- Run the entry point `/scripts/verify-advertised-schemas.mjs`; listing and summary owners are `/scripts/lib/advertised-catalog.mjs` and `/scripts/lib/advertised-catalog-summary.mjs`. `engines.py` and `regexp.go` check external engines.

### Notes
- The JSON records under `tools/` are generated per tool; use the verifier's `--update-summary` option when an intentional change requires regeneration.
