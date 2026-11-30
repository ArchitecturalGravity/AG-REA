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
path: "/src/artifacts/"
children: [
    "/src/artifacts/apple/AGENTS.md",
    "/src/artifacts/deno/AGENTS.md",
    "/src/artifacts/extraction/AGENTS.md",
    "/src/artifacts/inventory/AGENTS.md",
    "/src/artifacts/macosPkg/AGENTS.md",
    "/src/artifacts/nodeSea/AGENTS.md",
    "/src/artifacts/pyinstaller/AGENTS.md",
    "/src/artifacts/releaseExposure/AGENTS.md",
  ]
---

# /src/artifacts/AGENTS.md

## Node Orientation

### Overview
- Artifact provider, format readers, inventory and extraction.

### Frame
- Distinguish container-format interpretation, member selection and resource-owned extraction.

### Inclusion
- Find artifact format readers, canonical inventory and desktop/release-exposure readers here.

### Notes
- Use `/src/resources/AGENTS.md` for stable source ownership; application orchestration is in `/src/application/AGENTS.md`.
