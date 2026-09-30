# Get unstuck, one issue at a time

Start with the command, version, first diagnostic identifier, and file/line. Make one correction and retry. Review private source and credentials before posting logs.

| Symptom | Check | Next action |
| --- | --- | --- |
| `sona` not recognized | Environment/PATH | Use explicit environment launcher from Installation |
| Older version | Source/package/editor are separate installs | Use pinned source; check each version |
| Python rejected | Requires 3.11/3.12 | Recreate environment with supported interpreter |
| File not found | Terminal folder/filename | Check `.sona.txt`; use actual path |
| Undefined name | Spelling/declaration order | Declare before use; `sona why SONA-RUNTIME-003` |
| Parse error | Quotes/delimiters/statement form | Fix first issue; `sona focus app.sona` |
| Native launch mismatch | Selection/exact version | Read Native Command Selection; no Python Proof substitute |
| Model registered but unavailable | Registration is not loading | Check dependency, hash, metadata, resources and explicit load |
| Files example passed but no project file | Runner uses temporary folder | Expected; ordinary execution retains your file |
| Guardian lesson passed with failed execution | Deliberate denied-write exercise | Read checks, denied effect, and execution separately |
| Guide cannot apply | Trust/stale source/expiry/Guardian | Refresh current proposal and diff, then review |
| Other process missing from service status | Process-local registry | Inspect in owning application |
| Workflow restored but idle | Restore is inert | Owner explicitly directs recovery |
| `sona examples run ...` reports a direct-file usage error inside the source checkout | The candidate can mistake the local `examples` directory for a direct file argument | Run the installed CLI from a separate practice folder without a file/folder named `examples` |

## Useful inspection commands

```bash
sona --version
sona --help
sona doctor --format json
sona why SONA-RUNTIME-003 --mode guided
sona focus app.sona --density complete --json
sona runtime status --format text
```

Use the identifier actually emitted by your command. A catalog explanation does not establish the cause of an individual run.

## Report a reproducible issue

At [GitHub Issues](https://github.com/Bryantad/Sona/issues), include OS/CPU, relevant CLI/Python/Native/extension versions, exact command, minimal nonprivate input, expected/actual results, and diagnostic ID. Include candidate commit when using source. This distinguishes installation, syntax, runtime, and certification problems.
