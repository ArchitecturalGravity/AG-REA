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
path: "/src/domain/apiContract/"
children: []
---

# /src/domain/apiContract/AGENTS.md

## Node Orientation

### Overview
- Offline API declaration inventories and GraphQL field and fragment binding facts.

### Frame
- Distinguish source-scoped declaration identity, exact join keys, unknown bindings and examined coverage from runtime behavior or equivalence.

### Inclusion
- Use `apiContract.ts` and `parseApiContract.ts` for OpenAPI, or `graphqlContract.ts`, `parseGraphqlContract.ts` and `GraphqlInventory.ts` for SDL and operation documents.

### Notes
- Use `/src/domain/analysisView/apiContractView.ts` and `/src/domain/analysisView/graphqlContractView.ts` for retained projections; page exhaustion does not establish source completeness.
