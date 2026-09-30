# Proof Mode and Guardian: two different jobs

Proof Mode records what Sona observed during a supported Native execution. Guardian checks local project policy and a reviewed baseline. Learn with ordinary execution; add these tools when you need their evidence or controls.

A receipt is a structured record. A hash fingerprints data. A baseline is tracked project state. A capability is scoped permission. An effect is an interaction such as a file write.

## Produce and verify

Prerequisites: a trusted Native executable matching `Sona 0.16.0`, selected through [Native Command Selection](Native-Command-Selection), and a supported `hello.sona`. Choose a new receipt path:

```bash
sona proof hello.sona --receipt hello.sproof --engine native
sona proof verify hello.sproof
sona proof inspect hello.sproof
```

Reading valid historical schema-1 receipts does not need Native Core. Producing a new receipt requires Native execution with no silent Python fallback.

## What it establishes

Verification checks deterministic integrity and consistency. It does not establish who ran the program, authenticate the producer, prove the host was honest, or establish intended correctness. A self-hash is not a signature. Sensitive raw source/output bodies and values are omitted by default.

A valid receipt may record denied or failed execution. Verification success and execution success are separate facts.

## Practice Guardian safely

Use [Proof Walkthrough](Proof-Walkthrough) in a disposable folder once Native is available. It creates tutorial sources before baselining, verifies evidence, and demonstrates intentional write denial. [Guardian](Guardian) explains policy, drift, recovery, and audit operations.

Guardian is project-local. Advisory AI stays outside Proof verification. Native HTTP is unavailable. New runtime capability APIs are not universally connected to Guardian policy.
