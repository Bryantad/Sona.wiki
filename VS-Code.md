# Use Sona in VS Code

VS Code is optional. The CLI executes programs; the extension adds editor tools.

1. Install and version-check the CLI using [Installation](Installation).
2. Install [Sona from the Marketplace](https://marketplace.visualstudio.com/items?itemName=Waycoreinc.sona-ai-native-programming), or a trusted versioned VSIX if you have one. Check its version separately; this wiki does not establish Marketplace 0.16.0 availability.
3. Open your practice folder and save `hello.sona`.
4. Use the Command Palette's **Sona: Run Sona File**. If unavailable, check CLI configuration and installed extension version.

## Views have different jobs

The language server supplies diagnostics, completion, hover, local definition lookup, and symbols. Proof Mode Explorer invokes the CLI verifier; it does not verify independently in TypeScript. Sona Runtime refreshes facts; it does not start, approve, cancel, or resume work. Model registration does not mean readiness.

## Local Guide proposal flow

Deterministic explanations need no model. Optional local proposals require a trusted workspace, registered intact compatible GGUF, optional llama.cpp dependency, and selected Sona code.

Select code → request proposal → validate complete candidate syntax → review diff → explicitly approve → apply to buffer.

The one-shot expiring `EDITOR.BUFFER_REPLACE` capability binds document/selection/version and source/candidate/replacement hashes. Changed state, expiry, reuse, or configured Guardian drift can reject application. Uninitialized Guardian is optional; configured Guardian must remain trusted at preparation and consumption.

Apply changes the **unsaved editor buffer only**. It does not save, execute, or produce Native Proof. Read the diff after validation: syntax is not semantic correctness. Restricted Mode blocks proposals; trust only reviewed folders.

See [Sona Guide](Sona-Guide), [Local AI](Local-AI), and [Runtime Status](Runtime-Status).
