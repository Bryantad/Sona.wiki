# Install the version you intend to learn

A terminal is an application where you type commands. Blocks labeled `powershell` or `bash` contain terminal commands. Blocks labeled `sona` contain text to save in a program file. Do not type the surrounding backticks.

## Requirements

Use **Python 3.11 or 3.12**. The candidate declares `>=3.11,<3.13`; “3.11 or newer” is insufficient. Check `python --version` on Windows or `python3 --version` on macOS/Linux. Git is needed for the source method below.

## Current 0.16.0 source installation

The current GitHub `0.16.0` branch declares version 0.16.0. These commands select its exact source commit for reproducible installation. A virtual environment is a private folder for this project's Python packages, helping avoid mixed versions.

Windows PowerShell:

```powershell
git clone --branch 0.16.0 https://github.com/Bryantad/Sona.git sona-0160
Set-Location sona-0160
git checkout --detach a3dae3e53dfb32c13e902ba929cca49429e2551d
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install .
.\.venv\Scripts\sona.exe --version
```

macOS/Linux, with Python 3.12 installed:

```bash
git clone --branch 0.16.0 https://github.com/Bryantad/Sona.git sona-0160
cd sona-0160
git checkout --detach a3dae3e53dfb32c13e902ba929cca49429e2551d
python3.12 -m venv .venv
.venv/bin/python -m pip install .
.venv/bin/sona --version
```

Expected: `Sona 0.16.0`. Detached checkout deliberately keeps source fixed while the branch changes. This is a source-install route, not cross-platform certification.

In this wiki, `sona` means this installed CLI. If it is not on PATH, substitute the explicit environment launcher above. PATH is the folder list your terminal searches for commands. Explicit paths avoid PowerShell activation-policy changes. Keep this checkout while using the environment.

Create your practice folder **outside the source checkout**, then invoke the environment launcher by its absolute path. At this candidate commit, a local file/folder named `examples` can interfere with `sona examples` command selection. The beginner practice instructions assume a separate folder.

## Release tags and package versions

The current branch and package metadata match 0.16.0. The `v0.16.0` tag still resolves to older source declaring 0.15.5 when checked on October 1, 2026; use the exact current-source commands above for 0.16.0. Check `sona --version` after installation rather than relying on a tag or download label.

## Published-package alternative

```bash
python -m pip install --upgrade sona-lang
sona --version
```

This installs the version available on your package index. It does not establish that PyPI contains 0.16.0. Check the version before using new commands. For an older package, use matching documentation or the source method above. Verify the editor extension's installed version separately.

## Native Core is separate

Ordinary lessons do not need it. Proof execution requires a trusted matching Native executable for your OS/CPU. Keep it separate from the Python `sona` launcher. Set its absolute path through `SONA_NATIVE_BINARY`, or install it as `sona-native` on PATH. See [Native Command Selection](Native-Command-Selection).

As checked on October 1, 2026, the GitHub v0.16.0 release has no attached archives. Archive names in source documentation describe the intended matrix, not available downloads. Only follow extraction commands when you actually have a matching trusted artifact. Source builders can consult the [native source](https://github.com/Bryantad/Sona/blob/a3dae3e53dfb32c13e902ba929cca49429e2551d/native); Rust and host-specific validation are additional requirements.

**Next:** [Quick Start](Quick-Start). If installation fails, use [Troubleshooting](Troubleshooting).
