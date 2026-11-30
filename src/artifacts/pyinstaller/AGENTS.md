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
parent: "/src/artifacts/AGENTS.md"
path: "/src/artifacts/pyinstaller/"
children: []
---

# /src/artifacts/pyinstaller/AGENTS.md

## Node Orientation

### Overview
- PyInstaller CArchive and nested PYZ layout, member projection and private-image storage.

### Frame
- A validated cookie belongs to the admitted descriptor; distinguish declared members from readable payloads and reconstructed bytecode headers from stored bytes.

### Inclusion
- Use `CArchiveLayout.ts` for cookie and table facts and `CArchiveMembers.ts` for member roles, paths and read plans.
- Use `PyzArchive.ts` and `MarshalSubset.ts` for nested table interpretation; `PyInstallerPyzStore.ts` and `PyInstallerMemberStream.ts` own bounded private-image and member reads.
- The consuming inventory reader is `/src/artifacts/PyInstallerArtifactReader.ts`.

### Notes
- Use `PyInstallerAdmissionBoundaries.test.ts`, `PyInstallerFormatBoundaries.test.ts` and `PyInstallerPrivateImageBaseline.test.ts` for format admission and image identity regressions.
- Use `/tests/acceptance/pyinstallerArchive.test.ts` for public artifact workflow coverage.
