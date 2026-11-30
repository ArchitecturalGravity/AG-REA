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
path: "/src/domain/apkSignature/"
children: []
---

# /src/domain/apkSignature/AGENTS.md

## Node Orientation

### Overview
- APK signing-block layout, declared signers, content digest derivation and signing posture.

### Frame
- Distinguish absent, malformed and unexamined signing data; a matching recomputed digest is not signature verification or platform trust.

### Inclusion
- Use `apkSigningBlock.ts` for ZIP tail and signing-block framing; `apkSignatureSchemes.ts` for scheme, signer and declared lineage decoding.
- Use `apkContentDigest.ts` for the covered-byte digest and `apkV1Signature.ts` for central-directory signature pairing.
- Use `apkSignatureReport.ts` for canonical report and posture semantics.

### Notes
- Certificate parsing, source admission and scan ownership belong to `/src/apkSignature/AGENTS.md`; retained projection is `/src/domain/analysisView/apkSignatureView.ts`.
