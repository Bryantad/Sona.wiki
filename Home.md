# Sona Wiki

Sona is an AI-native programming language and developer toolchain focused on
clear execution, readable diagnostics, deterministic examples, and cognitive
accessibility.

[![Source Version](https://img.shields.io/github/v/tag/Bryantad/Sona?label=source&sort=semver)](https://github.com/Bryantad/Sona/tags)
[![CI](https://github.com/Bryantad/Sona/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Bryantad/Sona/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/github/license/Bryantad/Sona)](https://github.com/Bryantad/Sona/blob/main/LICENSE)

Current release: `0.15.3`

## Start Here

- [Quick Start](Quick-Start)
- [Language Reference](Language-Reference)
- [Standard Library](Standard-Library)
- [Diagnostics](Diagnostics)
- [Package and Examples](Package-and-Examples)
- [VS Code](VS-Code)
- [Receipt Explorer](Receipt-Explorer)

## Install

Sona requires Python 3.11 or newer.

```bash
python -m pip install sona-lang
sona --version
```

Expected output shape:

```text
Sona 0.14.0
```

## First Run

Create a local file first. The first-run path does not require a source
checkout.

Bash or macOS/Linux shell:

```bash
echo 'print("Hello, Sona!")' > hello.sona
sona hello.sona
```

Windows PowerShell:

```powershell
'print("Hello, Sona!")' | Out-File -Encoding utf8 hello.sona
sona hello.sona
```

Expected output:

```text
Hello, Sona!
```

## What Sona Provides

- A Python-hosted runtime and CLI for `.sona` programs.
- A stable first-run path for new developers.
- Clear user-facing diagnostics with actionable hints.
- A source-validated official example suite.
- Standard library documentation for stable user-facing modules.
- VS Code support for `.sona` and `.smod` files.
- Receipt Explorer support for Sona execution audit trails.

## Repository

The source repository is
[Bryantad/Sona](https://github.com/Bryantad/Sona).

The Python package is intentionally lean. Docs, examples, tests, extension
sources, local reports, and build artifacts are source-repository materials and
are excluded from release wheels and sdists.
