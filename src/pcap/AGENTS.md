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
path: "/src/pcap/"
children: []
---

# /src/pcap/AGENTS.md

## Node Orientation

### Overview
- Offline Wireshark capture inspection, selected-tool admission, private capture snapshots and packet aggregation.

### Frame
- Treat recorded packets as historical observations; distinguish selected tool identity and capture identity from bounded decoded output and retained summary delivery.

### Inclusion
- Use `PcapConfiguration.ts` for executable selection and identity, `PcapSnapshot.ts` for the owned capture copy, and `PcapProvider.ts` for orchestration.
- Use `PcapCommand.ts` and `PcapNativeBound.ts` for supervised command execution and producer limits; `PcapDiagnosticOutput.ts` owns diagnostic projection.
- Use `PcapOutput.ts` for capinfos/tshark aggregation and `PcapDnsWire.ts` and `PcapHttpUri.ts` for DNS and URI interpretation.

### Notes
- The application factory is `createPcapAnalysisService` in `/src/application/ProviderOperationServices.ts`; domain parsing and Evidence live under `/src/domain/pcap/`.
- Use `/tests/boundary/pcap/` for tool, snapshot, cancellation and retained-view regressions.
