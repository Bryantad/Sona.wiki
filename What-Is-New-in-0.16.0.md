# What changed in 0.16.0?

**Current GitHub source, checked October 1, 2026:** the default `0.16.0` branch declares Sona 0.16.0 at `a3dae3e53dfb32c13e902ba929cca49429e2551d`. This page describes that version’s additions. The wiki itself covers the broader language and its history from 0.2 onward; see [Sona History](Sona-History).

For installation, use [Installation](Installation), which distinguishes current source, release tags, packages, and Native artifacts. The [published release notes](https://github.com/Bryantad/Sona/releases/tag/v0.16.0) still describe a candidate with incomplete certification.

## For newcomers

- Built-in `sona learn` explanations and explicit practice, with Guided, Balanced, and Expert detail.
- A packaged catalog of 15 checked examples; installed users do not need to find a repository examples folder.
- Deterministic `sona why`, fix previews, focused diagnostics, and explicit local familiarity preferences. See [Sona Guide](Sona-Guide).

## For local AI and automation

| Addition | What it gives you | Boundary |
| --- | --- | --- |
| GGUF registry/direct inference | Register, inspect, verify hashes, explicitly load and infer | No bundled model; preflight is not load success |
| Durable workflows | Lifecycle facts, bounded retries, explicit recovery, time controls | Restore is inert; no exactly-once guarantee or background scheduler |
| Services | Supervision and bounded restart contracts | Process-local visibility |
| Typed events/messages/channels | Shape contracts and bounded communication | Synchronous handlers run on publisher thread |
| Task groups | Worker/task bounds and cooperative cancellation | No forced preemption or OS resource isolation |
| Effects/capabilities/proposals | Separate decisions/outcomes and explicit approval | In-process contracts, not universal Guardian enforcement |
| VS Code Guide proposals | Local proposal, syntax validation, diff, approval, buffer apply | Does not save/run; syntax is not correctness |
| Runtime status | Inspect persisted/runtime facts | Does not start/resume work |

No new Sona syntax is introduced. Many new facilities are **Python APIs**, not `.sona` keywords. Proof schema-1 remains compatible. Native Proof stays Native-only and rejects fallback; Python remains the broader compatibility runtime.

## Evidence and limits

Published notes report Windows-local Python, Native, package, example, direct-GGUF, and offline acceptance lanes. Integrated acceptance and hosted cross-platform certification remain open in those notes. These are historical source/release-note claims, not tests rerun by this wiki update. They do not establish Linux/macOS/mobile certification, signed artifacts, authenticated receipts, universal effect enforcement, or model quality.

Read the pinned [release notes](https://github.com/Bryantad/Sona/blob/a3dae3e53dfb32c13e902ba929cca49429e2551d/RELEASE_NOTES_v0.16.0.md) and [implementation report](https://github.com/Bryantad/Sona/blob/a3dae3e53dfb32c13e902ba929cca49429e2551d/docs/release/0.16.0-implementation-report.md). Check versions independently for GitHub source, PyPI, Native binaries, and the Marketplace extension.
