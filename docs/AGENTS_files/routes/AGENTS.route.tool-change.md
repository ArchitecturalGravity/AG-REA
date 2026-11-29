---
route_created: "2026-11-29"
route_replay_count: 0
route_steps:
  1:
    read: "/AGENTS.md"
    expected_context: "Product authority, inward dependencies, evidence and verification constraints."
    step_reason: "Load repository-wide rules before choosing the owning operation."
    task: "Identify the global constraints and scope decision needed for the change."

  2:
    read: "/docs/development/tool-design.md"
    expected_context: "Analyst question, reusable primitive or workflow, canonical boundary and result-delivery design."
    step_reason: "Establish the public behavior before choosing its implementation layer."
    task: "State the intended caller result, authority, uncertainty and appropriate existing contract."

  3:
    read: "/src/AGENTS.md"
    expected_context: "Source-unit layering and the authoritative import boundary table."
    step_reason: "Select the appropriate unit before entering operation-specific context."
    task: "Locate the owning operation, layer and relevant provider entry points."

  4:
    read: "/src/contracts/AGENTS.md"
    expected_context: "Named canonical contracts and the advertised-schema boundary."
    step_reason: "Identify the contract before reviewing consumers."
    task: "Locate the exact input/result contract and decide whether advertisement changes are needed."

  5:
    read: "/src/application/AGENTS.md"
    expected_context: "Shared workflow orchestration and CLI/MCP handoffs."
    step_reason: "Resolve the behavior owner before delivery-specific changes."
    task: "Find the shared operation and identify affected adapters."

  6:
    read: "/src/cli/AGENTS.md"
    expected_context: "CLI argument and result delivery boundaries."
    step_reason: "Resolve shell-facing registration and delivery after identifying shared behavior."
    task: "Identify CLI registration, input parsing and Evidence delivery affected by the contract change."

  7:
    read: "/src/server/AGENTS.md"
    expected_context: "MCP handler binding, schema advertisement and transport result projection."
    step_reason: "Resolve the other public adapter before selecting parity and schema checks."
    task: "Identify MCP handler, advertised schema and result delivery changes; compare them with the CLI contract."

  8:
    read: "/docs/development/testing.md"
    expected_context: "Focused, boundary and acceptance test selection; real-provider and schema verification scope."
    step_reason: "Choose verification after the affected operation and boundary are known."
    task: "Select the smallest relevant tests and record unverified coverage."
---

# AGENTS.route.tool-change.md

This route rebuilds context state in numeric sequence for a recurring shared tool contract change.
