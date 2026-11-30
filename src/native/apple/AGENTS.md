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
parent: "/src/native/AGENTS.md"
path: "/src/native/apple/"
children: []
---

# /src/native/apple/AGENTS.md

## Node Orientation

### Overview
- Offline Apple IPS crash-report parsing, classification and optional Mach-O/dSYM identity joins.

### Frame
- Recorded strings, integers and frame/image relations are observations; a matched slice does not verify recorded symbol names or current process state.

### Inclusion
- Use `AppleIpsProvider.ts` for report snapshot admission and optional join lifetime.
- Use `losslessJson.ts`, `AppleIpsJsonShape.ts`, `AppleIpsFieldReader.ts` and `AppleIpsParser.ts` for bounded JSON, exact integer and recorded-field semantics; classification is in `AppleIpsClassification.ts`.
- Use `AppleIpsMachOJoin.ts` for the selected image's UUID, architecture and static-address join.

### Notes
- The canonical result is `/src/domain/native/appleIps.ts`; public scope is `/docs/apple-ips.md`.
- Use `AppleIpsParser.test.ts`, `AppleIpsFieldReader.test.ts` and `/tests/boundary/filesystem/appleIpsJoin.test.ts` for parse and join regressions.
