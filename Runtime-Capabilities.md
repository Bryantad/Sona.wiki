# Runtime Capabilities

Check which permissions an effect requires and which runtime enforces them.

[Home](Home) · [Learning Path](Learning-Path) · [Release Status](What-Is-New-in-0.16.0)

Source: [docs/reference/stdlib/runtime-capabilities.md](https://github.com/Bryantad/Sona/blob/a3dae3e53dfb32c13e902ba929cca49429e2551d/docs/reference/stdlib/runtime-capabilities.md). Pinned to the actual 0.16.0 candidate source.

# Runtime capabilities

Python-compatible runs retain the 0.15.3 process-access behavior. With
`sona run --safe`, reads are confined to the project root and secret reads,
writes, and network access are denied.

Native Core defaults to console access only. These examples use the installed
name `sona-native`; substitute the path to the standalone `sona` binary when
running a release archive or local build. Grant effects separately:

```text
sona-native run app.sona --engine native --allow-fs-read
sona-native run app.sona --engine native --allow-fs-write
sona-native run app.sona --engine native --allow-fs-read --allow-fs-write
```

`--allow-network` grants the network policy bit, but native HTTP remains
unavailable in 0.16.0. Process execution and environment access cannot be
granted through these flags.

Workspace `.smod` modules retain precedence over built-in Native Core host
modules. The host registry is a fallback, not an override.

Native Proof Mode uses the same Native Core grants while writing an explicit
runner-owned evidence receipt:

```text
sona-native proof app.sona --receipt proof.json --engine native --allow-fs-read
```

It does not grant any capability beyond the listed flags. See [Native Proof
Mode](https://github.com/Bryantad/Sona/blob/a3dae3e53dfb32c13e902ba929cca49429e2551d/docs/reference/native-proof-mode.md) for receipt redaction and diagnostic ownership.
