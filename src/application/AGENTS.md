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
path: "/src/application/"
children: [
    "/src/application/analysisView/AGENTS.md",
    "/src/application/apiContract/AGENTS.md",
    "/src/application/artifacts/AGENTS.md",
    "/src/application/binary/AGENTS.md",
    "/src/application/binaryDiagnostics/AGENTS.md",
    "/src/application/decompileDirectory/AGENTS.md",
    "/src/application/desktop/AGENTS.md",
    "/src/application/environment/AGENTS.md",
    "/src/application/investigation/AGENTS.md",
    "/src/application/javascript/AGENTS.md",
    "/src/application/managed/AGENTS.md",
    "/src/application/native/AGENTS.md",
    "/src/application/ntfs/AGENTS.md",
    "/src/application/process/AGENTS.md",
    "/src/application/reverse/AGENTS.md",
    "/src/application/sqlite/AGENTS.md",
  ]
---

# /src/application/AGENTS.md

## Node Orientation

### Overview
- Shared operation workflows used by CLI and MCP.

### Frame
- Compose domain facts and port results; distinguish workflow admission from provider format admission.

### Inclusion
- Find operation-family directories, evidence input resolution, setup/registration and shared tool executions here.

### Notes
- Trace both `/src/cli/AGENTS.md` and `/src/server/AGENTS.md` when a shared behavior changes.
