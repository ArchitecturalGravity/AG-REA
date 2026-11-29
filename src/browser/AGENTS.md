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
node: branch
parent: "/src/AGENTS.md"
path: "/src/browser/"
children: [
    "/src/browser/execution/AGENTS.md",
    "/src/browser/history/AGENTS.md",
  ]
---

# /src/browser/AGENTS.md

## Node Orientation

### Overview
- CDP and Playwright provider implementation for web/Electron observation.

### Frame
- Distinguish live endpoint/session operations from historical capture decoding and static module/source artifacts.

### Inclusion
- Locate scenario providers, CDP connections, source assets, runtime execution and history subtrees here.
- For controlled scenarios, start with `PlaywrightBrowserScenarioProvider.ts` and `PlaywrightScenarioSession.ts`; shared Evidence validation and promotion are in `/src/application/BrowserScenarioCaptureService.ts`.

### Notes
- Use the declared entry files and `/docs/guides/web/browser-scenario-contract.md` for the public scenario boundary.
