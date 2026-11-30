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
path: "/src/apkSignature/"
children: []
---

# /src/apkSignature/AGENTS.md

## Node Orientation

### Overview
- In-process static APK signing inspection, file admission and certificate decoding.

### Frame
- Bind report observations to the selected stable artifact; certificate declarations and DER fingerprints do not establish authenticity.

### Inclusion
- Use `ApkSignatureProvider.ts` for the stable-file scan and Evidence production; `ApkSignatureAdmission.ts` owns the process-wide scan queue and `ApkSignatureRelease.ts` its limits.
- Use `apkV1Signers.ts` for paired signature-block signer decoding and `apkCertificateFacts.ts` for platform X.509 facts and raw certificate identity.

### Notes
- Format semantics and signing posture are in `/src/domain/apkSignature/AGENTS.md`; shared operation admission is `/src/application/apkSignature/ApkSignatureService.ts`.
- Use `ApkSignatureAdmission.test.ts` and `/tests/process-global/apkSignatureLifecycle.test.ts` for scan ownership; `/tests/acceptance/apkSignatureViewsCliMcp.test.ts` covers retained delivery.
