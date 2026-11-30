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
path: "/src/domain/android/"
children: []
---

# /src/domain/android/AGENTS.md

## Node Orientation

### Overview
- Android package, manifest, DEX identity, mapping and JNI binding facts.

### Frame
- Distinguish static declarations and inferred bindings from runtime behavior; preserve raw DEX identity rather than JADX display aliases.

### Inclusion
- Use `decodedAndroidManifest.ts` for decoded root/package admission and `androidManifestComponents.ts` for declaration schemas and source locations.
- Use `dexTypes.ts`, `androidMapping.ts` and `proguardMapping.ts` for raw identity and caller-selected mapping interpretation.
- Use `androidNativeDeclarations.ts`, `androidJniLibraryFacts.ts` and `androidJniBindings.ts` for declarations, library observations and their derived joins.

### Notes
- Manifest/provider decoding is in `/src/android/AGENTS.md`; retained package views are in `/src/domain/analysisView/androidPackageView.ts`.
- Mapping selection does not establish that the mapping belongs to the APK build.
