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
path: "/src/application/artifacts/"
children: []
---

# /src/application/artifacts/AGENTS.md

## Node Orientation

### Overview
- Path-selected artifact inspection, comparison Evidence resolution, extraction destination selection and static desktop application inspection.

### Frame
- Distinguish path inventory from authenticated Evidence and resolve summaries to their exact parent inventory before comparison.

### Inclusion
- Start with `/src/application/artifacts/ArtifactPathInspection.ts` for file/directory admission and retained session cleanup.
- Use `/src/application/artifacts/ArtifactComparisonEvidence.ts` for comparison source resolution and derived Evidence.
- Use `/src/application/artifacts/ArtifactExtractionDestination.ts` for destination selection or `/src/application/artifacts/DesktopApplicationService.ts` for static desktop application inspection.

### Notes
- Canonical inventory and materialization are in `/src/artifacts/inventory/AGENTS.md` and `/src/artifacts/extraction/AGENTS.md`.
- For caller-facing MCP semantics, resolve the relevant operation in `/docs/reference/mcp-contracts.md`.
