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
parent: "/src/AGENTS.md"
path: "/src/gpu/"
children: []
---

# /src/gpu/AGENTS.md

## Node Orientation

### Overview
- Static CUDA/HIP code-object inventory, selected payload decoding and kernel declarations.

### Frame
- Keep object locations in their containing coordinate space; a decoded child location is not a file offset, and static declarations do not establish GPU execution.

### Inclusion
- Use `GpuCodeObjectsProvider.ts` and `GpuSource.ts` for admitted input, read and report ownership; `GpuInventory.ts` owns object discovery and selected-object traversal.
- Use `GpuPayloadCodec.ts` for bounded decompression and consumed extent; target and kernel interpretation live in the CUDA, AMD and PTX readers.

### Notes
- Shared input/result admission and retained delivery are in `/src/application/gpu/GpuCodeObjectsService.ts`; budget definitions are in `/src/domain/gpu/gpuCodeObjectsBudgets.ts`.
- Use `GpuInventory.test.ts` and `GpuPayloadCodec.test.ts` for local inventory and decode regressions.
