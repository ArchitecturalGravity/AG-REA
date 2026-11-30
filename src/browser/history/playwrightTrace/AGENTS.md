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
parent: "/src/browser/history/AGENTS.md"
path: "/src/browser/history/playwrightTrace/"
children: []
---

# /src/browser/history/playwrightTrace/AGENTS.md

## Node Orientation

### Overview
- Offline Playwright trace ZIP decoding, selected-member inventory and stream observations.

### Frame
- Pair network and trace streams by recorded profile context; preserve member and line provenance without treating recorded URLs as live requests.

### Inclusion
- Start with `PlaywrightTraceDecoder.ts` for archive admission, stream pairing and reader lifetime.
- Use `TraceInventory.ts`, `TraceStream.ts`, `TraceLines.ts` and `TraceEventProjection.ts` for member identity, bounded stream decoding and event attribution.

### Notes
- Use `PlaywrightTraceDecoder.test.ts` and `PlaywrightTraceLifecycle.test.ts` for decoder and cleanup regressions; shared Evidence construction is `/src/application/playwrightTrace/PlaywrightTraceService.ts`.
