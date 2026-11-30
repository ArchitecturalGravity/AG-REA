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
parent: "/src/contracts/AGENTS.md"
path: "/src/contracts/catalog/"
children: []
---

# /src/contracts/catalog/AGENTS.md

## Node Orientation

### Overview
- Public tool/prompt catalog identity, profile-specific digests, and hot/cold discovery.

### Frame
- Distinguish inventory identity from per-connection tool activation and the selected input/output schema presentations.

### Inclusion
- Use `catalogIdentity.ts` for canonical catalog projection and digests, `catalogDiscovery.ts` for bounded tool discovery, and `defaultCatalogIdentity.ts` for recorded-build versus live-source identity.

### Notes
- The public profile and discovery contract is in `/docs/reference/mcp-contracts.md`; verify the advertised listings through `/scripts/verify/advertised-schemas/AGENTS.md`.
