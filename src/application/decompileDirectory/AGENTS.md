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
path: "/src/application/decompileDirectory/"
children: []
---

# /src/application/decompileDirectory/AGENTS.md

## Node Orientation

### Overview
- Directory decompilation export, procedure selection, and resumable output publication.

### Frame
- Separate provider body availability from committed function files and the derived index; published output may survive a staging-cleanup failure.

### Inclusion
- Start with `decompileAll.ts` and `selection.ts` for execution and procedure selection; use `exportTree.ts` for output placement and journal identity, and `exportResources.ts` for staged-file publication and cleanup.

### Notes
- Use `/src/contracts/decompileDirectory.ts` for the journal/index contracts and inline failure bounds; caller-path mapping is in `/src/cli/decompileDirectoryCommand.ts`.
