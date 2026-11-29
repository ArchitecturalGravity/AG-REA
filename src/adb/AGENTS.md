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
path: "/src/adb/"
children: []
---

# /src/adb/AGENTS.md

## Node Orientation

### Overview
- ADB device and application operations, shell output and host-file staging.

### Frame
- Distinguish device selection and observed device state from local file admission and cleanup.

### Inclusion
- Use `AdbProvider.ts`, `AdbDeviceOperations.ts` and `AdbFileStaging.ts` to locate provider ownership.

### Notes
- Consult `/docs/guides/android/adb-device-analysis.md` and the shared application/contract owners.
