# Topology lineage and adoption

Source review: `Majordean0303/Network-Health-Reporter` commit
`8ee7280b373653fc1eb94c5ead03f4bd2d7e1d99` on
`fix/assessment-integrity-ui-review`.
Destination baseline: Visio-Creator `4b176b9cfcf87fff1b229d724987465db6905507`.

The projects already share GraphEngine, HostKey, PortKey and DiagramLayoutEngine lineage. This migration adopts the Reporter's graph and layout improvements while retaining destination-specific imports, reconciliation, role profiles, port-channel membership, stencil mapping and OpenXML export.

- Graph: invalid/blank/self endpoint rejection, unambiguous abbreviated hostname resolution, phone/AP role aliases. HostKey is already identical. No synthetic management addresses.
- Layout: case-insensitive identity, empty graph handling, campus AP/phone/WLC aliases, bounded row wrapping, routing around intervening nodes, independent export snapshots and expanding bounds after drag.
- Destination fixes: expose omitted-link warnings; hostname/IP companion shapes now have explicit geometry; OpenXML remains the portable backend and missing/invalid custom stencils produce errors; atomic project and diagram exports.
- Existing Visio cached geometry, master dimensions, explicit text alignment and StyleSheet 3 invariants remain required. New synthetic XML tests inspect generated shapes/masters without starting Visio.

`TopologyBridge` was reviewed and is deliberately not transferred. It depends on Reporter telemetry and infers parents/ports and device labels when evidence is missing. Reporter's main branch is not the adoption source. Handover consumes this validated local graph/layout/export subset, pinned to this migration commit in its own provenance document, with no package-feed or sibling-directory dependency.

Both applications retain independent branches, builds and changelogs. Follow-up topology fixes should carry a regression case into each destination. Native Visio rendering remains a Windows morning check; package/XML tests do not establish pixel parity.
