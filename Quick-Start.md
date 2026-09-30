# Your first Sona program

**Goal:** write a text file, run it, and understand the output. Complete [Installation](Installation) first and use that environment's CLI.

## 1. Create a practice file

Open a new practice folder in your editor and terminal. Save plain text as `hello.sona`:

```sona
print("Hello, Sona!");
```

`print` displays a value. Parentheses contain the value passed to it. Quotes mark text, called a string. The semicolon ends the statement. The `.sona` extension identifies Sona source. Make sure the editor did not save `hello.sona.txt`.

You can also create the file in PowerShell:

```powershell
'print("Hello, Sona!");' | Set-Content -Encoding ascii hello.sona
```

macOS/Linux:

```bash
printf '%s\n' 'print("Hello, Sona!");' > hello.sona
```

## 2. Check and run

```bash
sona check hello.sona
sona run hello.sona
```

`check` checks syntax; it does not establish that your result is correct. `run` executes. Expected program output:

```text
Hello, Sona!
```

If the file is not found, move the terminal to its folder or supply its path. If `sona` is not found, use the explicit environment launcher from Installation.

## 3. Change one thing

Change the quoted message, save, and run again. The editor buffer is the text being edited; the CLI reads the saved file. You have now edited and executed your own program.

## 4. Store and calculate

Replace the file contents:

```sona
let apples = 4;
let oranges = 3;
let total = apples + oranges;
print("Total fruit: " + total);
```

Expected: `Total fruit: 7`. `let` names a value. The first `+` adds numbers; the second joins text with the total for display. Statements run in order. Change `apples` to `10`, predict the answer, then run again: `Total fruit: 13`.

## 5. Built-in practice

```bash
sona examples
sona examples run variables
sona learn variables
sona learn run variables --no-profile
```

The commands list examples, run checked practice, explain a concept, and explicitly run its lesson. `--no-profile` avoids learning-profile reads/writes. No model or Native Core is required. Ordinary execution is not Proof Mode evidence.

**Next:** [Language Tutorial](Language-Tutorial), or [Learning Path](Learning-Path) for a slower route.
