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
path: "/src/signals/"
children: []
---

# /src/signals/AGENTS.md

## Node Orientation

### Overview
- Installed sigrok decoder discovery and offline recording decoding.

### Frame
- Host capability and selected installation admission are distinct from caller selector rejection; decoder annotations are literal producer observations, not lossless protocol records.

### Inclusion
- Use `SigrokHostAdmission.ts` for the Linux native-memory-bound requirement and `SigrokRecordingProvider.ts` for the owned producer, private recording copy and cleanup.
- Use `parseDecoderDiscovery.ts` for catalog grammar and literal help paging; `sigrokSelectorRejection.ts` attributes refusals to exact selected fields.

### Notes
- Selector and annotation-window semantics live under `/src/domain/signals/`; shared Evidence admission is `/src/application/signals/SignalRecordingService.ts`.
- Use `/tests/boundary/signals/` and `/scripts/verify-signal-recording.mjs` for boundary and real-producer verification.
