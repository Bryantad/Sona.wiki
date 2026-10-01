# Sona history: from 0.2 onward

Sona’s wiki covers the language as a continuing project, beginning with its early **0.2 era** and extending through current releases. You do not need to work through old versions to learn Sona. Start with the current [Quick Start](Quick-Start); use this page to understand how the project developed or to orient yourself when reading older code.

## Current guidance and historical material

The tutorials and reference pages explain the current language and tools. Historical release notes describe what their authors announced at that time. An older feature name, command, API, or trust claim is not automatically a current supported contract. Check [Language Reference](Language-Reference), [Standard Library](Standard-Library), and the relevant runtime page before adapting old examples.

## Early foundations: 0.2–0.4

This is the early part of Sona’s history included in the wiki’s scope. The public release listing inspected for this update begins at 0.5.0; it does not provide separate 0.2, 0.3, or 0.4 release notes. We therefore do not assign unsupported feature lists or dates to those versions. Earlier source and preserved project records can extend this section when available.

For a learner, the important distinction is that today’s fundamentals are explained directly in [Language Tutorial](Language-Tutorial): named values, decisions, repetition, functions, collections, and modules. You do not need a historical installation to study them.

## Published milestones

The descriptions below summarize the linked release announcements. They are a historical map, not a guarantee that every old API still exists.

| Era | Focus in its published notes | Read the original |
| --- | --- | --- |
| 0.5 | Import aliasing, multiline strings, and scope/import usability fixes | [0.5.0](https://github.com/Bryantad/Sona/releases/tag/v0.5.0) |
| 0.6 | Interpreter error handling and scope improvements; expanded standard-library helpers | [0.6.0](https://github.com/Bryantad/Sona/releases/tag/v0.6.0) |
| 0.7 | Object-style access, dotted notation, dictionary literals, and chaining | [0.7.0](https://github.com/Bryantad/Sona/releases/tag/0.7.0) |
| 0.8 | CLI development tooling, VS Code integration, and cognitive accessibility | [0.8.0](https://github.com/Bryantad/Sona/releases/tag/v0.8.0) |
| 0.9 | AI integration and human/AI collaboration workflows | [0.9.0](https://github.com/Bryantad/Sona/releases/tag/v0.9.0) |
| 0.10 | Cognitive preview work, core syntax hardening, diagnostics, and AI wiring | [0.10](https://github.com/Bryantad/Sona/releases/tag/v0.10) |
| 0.11 | Runtime-backed `.smod` architecture and historical receipt trust-layer work | [0.11](https://github.com/Bryantad/Sona/releases/tag/v0.11) |
| 0.12 | Language-first architectural stabilization and clearer runtime boundaries | [0.12](https://github.com/Bryantad/Sona/releases/tag/v0.12) |
| 0.13 | Editor tooling, deterministic library contracts, governance visibility, and packaging/security work | [0.13](https://github.com/Bryantad/Sona/releases/tag/v0.13) |
| 0.14 | First-run usability, diagnostics, examples, documentation, and packaging polish | [0.14.0](https://github.com/Bryantad/Sona/releases/tag/v0.14.0) |
| 0.15 | Accessibility runtime and Guardian resilience, followed by library/adoption and Native Proof tooling work | [0.15.0](https://github.com/Bryantad/Sona/releases/tag/v0.15.0), [current changelog](https://github.com/Bryantad/Sona/blob/0.16.0/CHANGELOG.md) |
| 0.16 | Local models, durable workflows, supervised services, typed communication, controlled proposals, and built-in learning | [What's New](What-Is-New-in-0.16.0) |

## Reading an older example

1. Identify its version from its release, README, or source metadata.
2. Find the corresponding historical release notes.
3. Compare syntax and library calls with the current references.
4. Test a small copy in a practice folder before using real files or services.
5. Treat old receipts and current Native Proof as distinct formats unless the documented verifier supports them. Historical signing claims do not change schema-1 Native Proof’s current limits.

You can also browse [all releases](https://github.com/Bryantad/Sona/releases) and [source history](https://github.com/Bryantad/Sona/commits/0.16.0). For a first-time programmer, [Learning Path](Learning-Path) is the more useful next step.
