# Sona in VS Code

The main Sona VS Code extension provides editor support for `.sona` and `.smod`
files.

Marketplace item:
[Waycoreinc.sona-ai-native-programming](https://marketplace.visualstudio.com/items?itemName=Waycoreinc.sona-ai-native-programming)

## What It Provides

- Syntax highlighting for `.sona` and `.smod`.
- Command Palette actions for common Sona workflows.
- A **Sona: Run Sona File** command for the active file.
- Setup and environment information commands.

## How to Use

1. Install Python 3.11 or newer.
2. Install the Sona CLI:

   ```bash
   python -m pip install sona-lang
   ```

3. Open a folder in VS Code.
4. Create `hello.sona`:

   ```sona
   print("Hello, Sona!");
   ```

5. Open the Command Palette and run **Sona: Run Sona File**.

## Useful Commands

| Command | Description |
| --- | --- |
| **Sona: Welcome & Setup** | Opens extension onboarding. |
| **Sona: Run Sona File** | Runs the active Sona file. |
| **Sona: Check Syntax** | Checks syntax for the active Sona file. |
| **Sona: Format Code** | Formats Sona code. |
| **Sona: Start REPL** | Starts an interactive Sona shell. |
| **Sona: Show System Info** | Shows runtime and extension environment details. |

## Configuration

```json
{
  "sona.cli.pythonPath": "python",
  "sona.cli.timeout": 30000,
  "sona.userProfile": "neurotypical",
  "sona.ai.autoSetup": true,
  "sona.onboarding.showWelcome": true
}
```

## Source

The extension source lives in
[`vscode-extension/`](https://github.com/Bryantad/Sona/tree/main/vscode-extension).
