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
path: "/src/application/ntfs/"
children: []
---

# /src/application/ntfs/AGENTS.md

## Node Orientation

### Overview
- Offline paired MFT/USN journal acquisition, Evidence and digest-bound paging.

### Frame
- A cached acquisition is scoped to its resource owner and completed source identity; matching path or restored timestamps alone do not prove unchanged input.

### Inclusion
- Use `NtfsJournalService.ts` for admission, acquisition and timeline Evidence; `NtfsJournalCache.ts` owns the retained pair and scope-close eviction.
- Use `NtfsJournalPaging.test.ts` for source-order paging, replacement, cancellation, concurrent admission and cache lifetime regressions.

### Notes
- Interpret record identity and journal correlation through `/src/domain/windows/AGENTS.md`; paired journal inspection is distinct from the MFT artifact inventory reader.
