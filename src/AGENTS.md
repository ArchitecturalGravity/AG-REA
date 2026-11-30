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
parent: "/AGENTS.md"
path: "/src/"
children: [
    "/src/adb/AGENTS.md",
    "/src/android/AGENTS.md",
    "/src/apkSignature/AGENTS.md",
    "/src/application/AGENTS.md",
    "/src/artifacts/AGENTS.md",
    "/src/browser/AGENTS.md",
    "/src/cli/AGENTS.md",
    "/src/composition/AGENTS.md",
    "/src/config/AGENTS.md",
    "/src/contracts/AGENTS.md",
    "/src/desktop/AGENTS.md",
    "/src/domain/AGENTS.md",
    "/src/dotnet/AGENTS.md",
    "/src/filesystem/AGENTS.md",
    "/src/firmware/AGENTS.md",
    "/src/ghidra/AGENTS.md",
    "/src/gpu/AGENTS.md",
    "/src/hopper/AGENTS.md",
    "/src/ida/AGENTS.md",
    "/src/il2cpp/AGENTS.md",
    "/src/inspector/AGENTS.md",
    "/src/javascript/AGENTS.md",
    "/src/kernel/AGENTS.md",
    "/src/kuna/AGENTS.md",
    "/src/main/AGENTS.md",
    "/src/model/AGENTS.md",
    "/src/native/AGENTS.md",
    "/src/pcap/AGENTS.md",
    "/src/ports/AGENTS.md",
    "/src/process/AGENTS.md",
    "/src/providers/AGENTS.md",
    "/src/reference/AGENTS.md",
    "/src/resources/AGENTS.md",
    "/src/server/AGENTS.md",
    "/src/signals/AGENTS.md",
    "/src/sqlite/AGENTS.md",
    "/src/uefi/AGENTS.md",
    "/src/windows/AGENTS.md",
  ]
---

# /src/AGENTS.md

## Node Orientation

### Overview
- TypeScript product implementation organized by declared source units.

### Frame
- The authoritative layer order, entry files and cross-provider exceptions are `/scripts/lib/module-layers.mjs`.

### Inclusion
- Resolve domain, contracts, ports, providers, application, composition and delivery adapters by that table; unpartitioned units are covered here, including the foundation and provider units in the layer table.

### Notes
- For new units or import changes, consult `/CONTRIBUTING.md` and run `npm run verify:module-boundaries`.
