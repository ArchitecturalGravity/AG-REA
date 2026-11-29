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
parent: "/bridge/AGENTS.md"
path: "/bridge/agentenv/"
children: []
---

# /bridge/agentenv/AGENTS.md

## Node Orientation

### Overview
- Python helpers for desktop build computers, guest capture and solver runs.

### Frame
- Distinguish host-side helper handshakes and solve reports from guest capture commands and their acknowledgements.

### Inclusion
- Use `computer.py` for kept computers, `capture.py` for guest capture/export, and `solve.py` with `solve_cleanup.py` for fresh runs and cleanup.

### Notes
- Trace the host protocol and lifetime through `/src/desktop/AGENTS.md`; Python tests beside the helpers exercise their local behavior.
