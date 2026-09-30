# Filesystem

File operations read or change state. Practice in a disposable directory and check engine-specific permission contracts.

[Home](Home) · [Learning Path](Learning-Path) · [Release Status](What-Is-New-in-0.16.0)

Source: [docs/reference/stdlib/fs.md](https://github.com/Bryantad/Sona/blob/a3dae3e53dfb32c13e902ba929cca49429e2551d/docs/reference/stdlib/fs.md). Pinned to the actual 0.16.0 candidate source.

# Filesystem (`fs`)

Canonical text operations use UTF-8. `write_text` and `append_text` return the
number of Unicode scalar values written. `list_dir` is sorted; recursive
compatibility listings use forward-slash relative paths. Removing a missing
path returns `false`; other failures produce `SONA-FS-*` diagnostics.

```sona
import fs;

fs.write_text("notes.txt", "Hello");
fs.append_text("notes.txt", " Sona");
let contents = fs.read_text("notes.txt");
let entries = fs.list_dir(".");
```

Canonical exports are `read_text`, `write_text`, `append_text`, `exists`,
`is_file`, `is_dir`, `list_dir`, `create_dir`, `remove`, `rename`, and `copy`.
The old `read`, `write`, `append`, and `mkdir` spellings remain aliases.

Python-compatible runs retain normal process access. `sona run --safe`
confines reads to the project, blocks recognized secret files, and denies
writes. Native Core starts with filesystem access denied; see
[runtime capabilities](https://github.com/Bryantad/Sona/blob/a3dae3e53dfb32c13e902ba929cca49429e2551d/docs/reference/stdlib/runtime-capabilities.md).
