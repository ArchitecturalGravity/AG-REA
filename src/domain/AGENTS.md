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
path: "/src/domain/"
children: [
    "/src/domain/analysisView/AGENTS.md",
    "/src/domain/android/AGENTS.md",
    "/src/domain/apiContract/AGENTS.md",
    "/src/domain/apkSignature/AGENTS.md",
    "/src/domain/apple/AGENTS.md",
    "/src/domain/desktop/AGENTS.md",
    "/src/domain/firmware/AGENTS.md",
    "/src/domain/javascript/AGENTS.md",
    "/src/domain/managed/AGENTS.md",
    "/src/domain/model/AGENTS.md",
    "/src/domain/native/AGENTS.md",
    "/src/domain/process/AGENTS.md",
    "/src/domain/windows/AGENTS.md",
  ]
---

# /src/domain/AGENTS.md

## Node Orientation

### Overview
- Domain semantics, evidence models, typed failures and analysis facts.

### Frame
- Keep interpretations independent of transport and engine implementation; locate the owning format/domain module.

### Inclusion
- Use `evidence.ts`, `result.ts` and the analysis-error family for shared result and evidence representation.

### Notes
- Read named contracts and consumers when changing a represented fact.
