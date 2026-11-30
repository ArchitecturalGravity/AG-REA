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
parent: "/src/browser/AGENTS.md"
path: "/src/browser/history/"
children: []
---

# /src/browser/history/AGENTS.md

## Node Orientation

### Overview
- Historical capture producers and offline decoding.

### Frame
- Recorded HTTP exchanges and transport events are historical observations, not live browser state.

### Inclusion
- Start with `HistoricalCaptureDecoder.ts` and mitmproxy/Node format adapters for capture snapshot and decoder lifecycle.
- Use `QlogCapture.ts` for qlog event decoding.
- For offline Playwright trace ZIP inspection, start with `playwrightTrace/PlaywrightTraceDecoder.ts` for stream profile pairing and follow its stream and inventory helpers for member/line attribution.

### Notes
- Verify attribution and sensitive transport-field redaction against the captured-source contract.
