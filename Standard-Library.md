# Sona Standard Library

This page documents the stable user-facing stdlib surface for Sona `0.14.0`.
The package may contain more modules, but this page is the usability contract
for new developers.

Documentation truth rule: if this reference and runtime behavior disagree,
runtime behavior wins and this page must be corrected.

## Quick Start

```sona
import math;
import string;
import json;
```

Use `math` for numeric helpers, `string` for text helpers, and `json` for
JSON-compatible data.

## Module Index

| Module | Purpose |
| --- | --- |
| `csv` | Parse, validate, and write comma-separated value data. |
| `date` | Work with ISO dates, calendar boundaries, and date differences. |
| `env` | Read and write process environment values. |
| `fs` | Inspect and manipulate filesystem paths. |
| `hashing` | Create deterministic digests for strings and byte-like data. |
| `io` | Read from and write to text files. |
| `json` | Parse, validate, and serialize JSON-compatible data. |
| `math` | Use numeric helpers and common math operations. |
| `memory` | Store and query lightweight runtime memory values. |
| `path` | Normalize, join, and inspect path strings. |
| `string` | Transform and inspect text. |
| `time` | Read clocks, timestamps, and durations. |

## Common Examples

### Math

```sona
import math;

print(math.add(2, 3));
print(math.sqrt(16));
```

### String

```sona
import string;

print(string.upper("sona"));
print(string.trim("  hello  "));
```

### JSON

```sona
import json;

let data = json.parse("{\"name\":\"Sona\"}");
print(json.stringify(data));
```

### Date

```sona
import date;

print(date.today());
```

### Filesystem

```sona
import fs;

print(fs.exists("hello.sona"));
```

## Notes

- Date and time results can vary by current day and timezone.
- Environment changes are process-local for the current run.
- Examples should avoid depending on files created by previous runs.
- Prefer `sha256` or stronger algorithms for new hashing examples.
