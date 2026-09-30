# Understand receipt viewers

Sona has multiple receipt types. Their names alone do not establish the same evidence.

| Record/tool | Purpose |
| --- | --- |
| Main extension's Proof Mode Explorer | Displays Native `.sproof` facts and invokes CLI verification |
| Separate Receipt Explorer extension | Browses task and Guardian audit receipts |
| Workflow journal/snapshot | Persists lifecycle facts for explicit recovery |

For Native evidence use [Proof Mode](Proof-Mode), verify with `sona proof verify`, and read execution status separately from verification. Task JSON, Guardian audit entries, and workflow snapshots are not automatically Native Proof evidence.

The separate Receipt Explorer has its own version and schema compatibility. This pinned candidate source does not contain its source; this wiki does not claim a new 0.16.0 Receipt Explorer release. Start with the main extension's Proof Mode Explorer and [Proof Walkthrough](Proof-Walkthrough) once Native is available.
