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
path: "/src/native/pwntools/"
children: []
---

# /src/native/pwntools/AGENTS.md

## Node Orientation

### Overview
- Owned pwntools decoding for ELF layout and recorded Linux core observations.

### Frame
- Distinguish immutable snapshot facts, decoder claims and optional debugger enrichment; validate reported ranges and note bytes against the selected snapshot.

### Inclusion
- Use `PwntoolsDecoder.ts` for admitted snapshots, owned decoder execution, bounded replies and cleanup; `PwntoolsResourceLimits.ts` and `PwntoolsFailures.ts` own relevant bounds and failure projection.
- Use `PwntoolsLayoutProvider.ts` for ELF layout; `PwntoolsRecordedCrashProvider.ts`, `RecordedCrashSourceBindings.ts` and `RecordedCrashStructureBindings.ts` for core report and source binding.
- Optional debugger enrichment crosses `/src/native/pwndbg/PwndbgCoreContext.ts`; layout's producer is `/bridge/pwntools/layout.py`.

### Notes
- Use `/docs/guides/native/recorded-crashes.md` for public core scope and `/tests/boundary/binaryDiagnostics/recordedCrashProvider.test.ts` for provider regressions.
