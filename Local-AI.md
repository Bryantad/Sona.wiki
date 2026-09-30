# Local AI, explained

A model is a large data file used by an inference runtime to generate responses. GGUF is a model-file format supported by the direct llama.cpp adapter. No model is required for ordinary Sona programs.

## Requirements

Use a 0.16.0 CLI, a compatible GGUF you are authorized to use, sufficient host resources, and the optional `llama-cpp-python` dependency. Models are not bundled. Review license, size, memory needs, and intended use before downloading.

From the exact source folder, using the environment's Python:

```bash
python -m pip install ".[llama-cpp]"
```

Substitute the explicit environment Python path from Installation if needed. The binding may need host build tools or a compatible wheel. Installation does not prove model compatibility.

## Register and inspect

Replace this example path with your real GGUF path:

```powershell
sona model add D:\Models\qwen.gguf --id my-local-model --context 4096 --device auto --set-default
sona model list
sona model inspect my-local-model --verify-hash --format text
```

Registration validates structure/metadata and records a SHA-256 fingerprint. It does not load or execute weights. Hash verification detects file changes. Context must fit the model's metadata. `auto` currently resolves to CPU; do not assume GPU use.

`sona model remove my-local-model` removes registration, not the model file. The registry is under `SONA_HOME` when set, otherwise your home directory's `.sona/models.json`.

## Load explicitly, review the result

[Local AI Reference](Local-AI-Reference) explains the experimental Python service and request/result contracts. The direct local service does not redirect failure to a remote provider. [VS Code](VS-Code) explains the editor proposal path.

Valid JSON or Sona syntax describes shape, not correctness. Read the proposed code and test behavior before saving or executing it. Registration, preflight, successful load, and useful inference are separate checkpoints.
