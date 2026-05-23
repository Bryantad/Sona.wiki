# Sona Diagnostics

This page is the canonical user-facing diagnostics contract for Sona `0.14.0`.

Documentation truth rule: if this page and runtime behavior disagree, runtime
behavior wins and this page must be corrected.

## Output Contract

Sona command-line diagnostics use this compact shape:

```text
SonaXError: short summary
  at path/to/file.sona:line:column: source line
  hint: one actionable next step
```

Rules:

- Errors print to stderr.
- Error exits are nonzero.
- Stack traces are hidden by default.
- Hints are one line, actionable, and specific.
- Normal runs must not print parser, interpreter, or debug setup noise.

## Error Modes

`sona run` supports three error output modes:

| Mode | Command | Behavior |
| --- | --- | --- |
| Explain | `sona run file.sona --errors=explain` | Default compact diagnostic only. |
| Trace | `sona run file.sona --errors=trace` | Python traceback for runtime debugging. |
| Both | `sona run file.sona --errors=both` | Compact diagnostic first, traceback second. |

Use `explain` for normal development and teaching. Use `trace` or `both` when
debugging Sona internals or filing a runtime bug.

## Common Diagnostics

### Missing File

Command:

```bash
sona run missing.sona
```

Shape:

```text
SonaFileError: file not found: missing.sona
  hint: check the path and run the command again.
```

### Syntax Error

Broken code:

```sona
print("missing close);
```

Shape:

```text
SonaSyntaxError: ...
  at syntax.sona:1: print("missing close);
  hint: check punctuation, quotes, and balanced brackets.
```

### Undefined Name

Broken code:

```sona
print(total);
```

Shape:

```text
SonaNameError: ...
  hint: declare it with let before using it.
```

### Import Typo

Broken code:

```sona
import mathh;
```

Shape:

```text
SonaImportError: module 'mathh' not found
  hint: did you mean 'math'?
```

If no close match exists, Sona prints:

```text
hint: check the module name and that it is available.
```

### Type Error

Broken code:

```sona
let total = 1 + [2];
```

Shape:

```text
SonaTypeError: ...
  hint: check the value and arguments used in this call.
```

### Runtime Error

Runtime errors that do not fit a narrower category use:

```text
SonaRuntimeError: short summary
```

Use `--errors=both` when the compact message is not enough to identify the
underlying runtime path.

## Usage Errors

Invalid CLI usage uses `SonaUsageError`.

Examples:

```bash
sona
sona run
sona --unknown
```

Shape:

```text
SonaUsageError: ...
  hint: run sona --help for usage.
```
