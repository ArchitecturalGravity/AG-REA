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
parent: "/src/domain/AGENTS.md"
path: "/src/domain/windows/"
children: []
---

# /src/domain/windows/AGENTS.md

## Node Orientation

### Overview
- Offline NTFS record and journal semantics, plus Windows Shell Link header identity.

### Frame
- Treat acquired streams as observations; a matching record number alone does not establish file identity or a complete history.

### Inclusion
- Use `ntfsMft.ts` and `ntfsMftAttributes.ts` for record and extension-attribute facts; `ntfsUsnJournal.ts` for journal decoding.
- Correlation and source-order coverage belong to `ntfsJournalCorrelation.ts` and `ntfsJournalTimeline.ts`; shortcut header admission is in `windowsShortcutHeader.ts`.

### Notes
- MFT artifact projection and paired-journal admission are separate consumers: `/src/artifacts/NtfsMftArtifactReader.ts` and `/src/application/ntfs/NtfsJournalService.ts`.
