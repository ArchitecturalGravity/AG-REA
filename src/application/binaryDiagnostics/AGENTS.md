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
path: "/src/application/binaryDiagnostics/"
children: []
---

# /src/application/binaryDiagnostics/AGENTS.md

## Node Orientation

### Overview
- Shared artifact-backed binary and format diagnostic services.

### Frame
- Keep operation validation, target identity and Evidence construction distinct from format readers.

### Inclusion
- Locate the operation-specific service here; `BinaryHardeningService.ts` uses the common `/src/application/ArtifactInspectionExecution.ts` boundary.

### Notes
- Use `/docs/guides/native/binary-diagnostics.md` to identify the caller-facing diagnostic and its scope.
