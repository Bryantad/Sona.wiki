# Input

Console input/output contracts. The example runner closes stdin; interactive programs need ordinary execution.

[Home](Home) · [Learning Path](Learning-Path) · [Release Status](What-Is-New-in-0.16.0)

Source: [docs/reference/stdlib/io-stdin.md](https://github.com/Bryantad/Sona/blob/a3dae3e53dfb32c13e902ba929cca49429e2551d/docs/reference/stdlib/io-stdin.md). Pinned to the actual 0.16.0 candidate source.

# Console input and output

`stdin` owns console input. `io` owns console output and flushing. Filesystem
operations live in `fs`; the old `io.input`, `io.read_file`, and
`io.write_file` exports remain compatibility paths with manifest replacements.

```sona
import stdin;
import io;

let name = stdin.read("Name: ");
io.write_stdout("Hello, ");
io.write_stdout(name);
io.flush();
```

Input, output, and console-capability failures use `SONA-IO-001` through
`SONA-IO-003`.
