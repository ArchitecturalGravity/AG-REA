---
route_created: "2026-11-29"
route_replay_count: 0
route_steps:
  1:
    read: "/AGENTS.md"
    expected_context: "Repository documentation policy, implemented-behavior authority and development checks."
    step_reason: "Load repository-wide documentation and verification policy first."
    task: "Distinguish a product guide/reference change from a proposal or local draft."

  2:
    read: "/docs/AGENTS.md"
    expected_context: "Physical documentation layout and public-route ownership."
    step_reason: "Enter the documentation scope before choosing the canonical page."
    task: "Locate the documentation directory and the relevant physical scope."

  3:
    read: "/docs/development/documentation.md"
    expected_context: "Canonical ownership, destinations, link conventions, generated files and required checks."
    step_reason: "Apply authoring constraints before selecting a page or changing a route."
    task: "Identify the appropriate page type, route ownership and verification requirements."

  4:
    read: "/docs/README.md"
    expected_context: "Current categorized product documentation index."
    step_reason: "Find the existing canonical page rather than inventing a duplicate guide."
    task: "Select the owning guide/reference and follow it to supporting implementation."
---

# AGENTS.route.documentation-change.md

This route rebuilds context state in numeric sequence for changing a product documentation claim or guide.
